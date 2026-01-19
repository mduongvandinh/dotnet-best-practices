# Observability Guidelines

> **Impact Level: MEDIUM**
>
> Observability enables understanding system behavior in production through logs, metrics, and traces.

## Table of Contents
- [Logging](#logging)
- [Structured Logging with Serilog](#structured-logging-with-serilog)
- [Distributed Tracing](#distributed-tracing)
- [Metrics](#metrics)
- [Health Checks](#health-checks)
- [OpenTelemetry](#opentelemetry)

---

## Logging

### OBS-01: Use Structured Logging

```csharp
// GOOD: Structured logging with named parameters
_logger.LogInformation(
    "Order {OrderId} created for customer {CustomerId} with {ItemCount} items",
    order.Id,
    order.CustomerId,
    order.Items.Count);

// GOOD: Log objects as structured data
_logger.LogInformation(
    "Processing order {@Order}",
    new { order.Id, order.Status, order.TotalAmount });

// BAD: String interpolation loses structure
_logger.LogInformation($"Order {order.Id} created");  // Not queryable

// BAD: Concatenation loses structure
_logger.LogInformation("Order " + order.Id + " created");
```

### OBS-02: Use Appropriate Log Levels

```csharp
public class OrderService(ILogger<OrderService> logger)
{
    public async Task<Order> ProcessOrderAsync(Order order, CancellationToken ct)
    {
        // Trace: Detailed diagnostic info (rarely enabled in production)
        logger.LogTrace("Entering ProcessOrderAsync for order {OrderId}", order.Id);

        // Debug: Diagnostic info for debugging
        logger.LogDebug("Order {OrderId} has {ItemCount} items", order.Id, order.Items.Count);

        // Information: Normal operation milestones
        logger.LogInformation("Processing order {OrderId} for customer {CustomerId}",
            order.Id, order.CustomerId);

        try
        {
            await ProcessPaymentAsync(order, ct);

            // Information: Successful operation completion
            logger.LogInformation("Order {OrderId} processed successfully", order.Id);
        }
        catch (PaymentDeclinedException ex)
        {
            // Warning: Handled exception, degraded behavior
            logger.LogWarning(ex, "Payment declined for order {OrderId}", order.Id);
            throw;
        }
        catch (Exception ex)
        {
            // Error: Unhandled exception, operation failed
            logger.LogError(ex, "Failed to process order {OrderId}", order.Id);
            throw;
        }

        // Critical: System-wide failure (use sparingly)
        // logger.LogCritical("Database connection lost");

        return order;
    }
}
```

### OBS-03: Include Correlation IDs

```csharp
// Middleware to add correlation ID
public class CorrelationIdMiddleware(RequestDelegate next)
{
    private const string CorrelationIdHeader = "X-Correlation-ID";

    public async Task InvokeAsync(HttpContext context)
    {
        var correlationId = GetOrCreateCorrelationId(context);

        // Add to response headers
        context.Response.OnStarting(() =>
        {
            context.Response.Headers[CorrelationIdHeader] = correlationId;
            return Task.CompletedTask;
        });

        // Add to logging scope
        using (context.RequestServices
            .GetRequiredService<ILogger<CorrelationIdMiddleware>>()
            .BeginScope(new Dictionary<string, object>
            {
                ["CorrelationId"] = correlationId
            }))
        {
            await next(context);
        }
    }

    private static string GetOrCreateCorrelationId(HttpContext context)
    {
        if (context.Request.Headers.TryGetValue(CorrelationIdHeader, out var correlationId)
            && !string.IsNullOrWhiteSpace(correlationId))
        {
            return correlationId!;
        }

        return Guid.NewGuid().ToString();
    }
}

// Add early in middleware pipeline
app.UseMiddleware<CorrelationIdMiddleware>();
```

---

## Structured Logging with Serilog

### OBS-04: Configure Serilog

```csharp
// Program.cs
Log.Logger = new LoggerConfiguration()
    .MinimumLevel.Information()
    .MinimumLevel.Override("Microsoft", LogEventLevel.Warning)
    .MinimumLevel.Override("Microsoft.Hosting.Lifetime", LogEventLevel.Information)
    .MinimumLevel.Override("Microsoft.EntityFrameworkCore", LogEventLevel.Warning)
    .Enrich.FromLogContext()
    .Enrich.WithMachineName()
    .Enrich.WithEnvironmentName()
    .Enrich.WithProperty("Application", "OrderApi")
    .WriteTo.Console(new JsonFormatter())
    .WriteTo.Seq(builder.Configuration["Seq:ServerUrl"]!)
    .CreateLogger();

builder.Host.UseSerilog();

// In appsettings.json
{
    "Serilog": {
        "MinimumLevel": {
            "Default": "Information",
            "Override": {
                "Microsoft": "Warning",
                "System": "Warning"
            }
        },
        "WriteTo": [
            { "Name": "Console" },
            {
                "Name": "Seq",
                "Args": { "serverUrl": "http://localhost:5341" }
            }
        ],
        "Enrich": ["FromLogContext", "WithMachineName", "WithThreadId"]
    }
}
```

### OBS-05: Request Logging Middleware

```csharp
// Detailed request logging
app.UseSerilogRequestLogging(options =>
{
    options.EnrichDiagnosticContext = (diagnosticContext, httpContext) =>
    {
        diagnosticContext.Set("RequestHost", httpContext.Request.Host.Value);
        diagnosticContext.Set("RequestScheme", httpContext.Request.Scheme);
        diagnosticContext.Set("UserAgent", httpContext.Request.Headers.UserAgent.ToString());
        diagnosticContext.Set("ClientIp", httpContext.Connection.RemoteIpAddress?.ToString());

        if (httpContext.User.Identity?.IsAuthenticated == true)
        {
            diagnosticContext.Set("UserId",
                httpContext.User.FindFirst(ClaimTypes.NameIdentifier)?.Value);
        }
    };

    options.MessageTemplate =
        "HTTP {RequestMethod} {RequestPath} responded {StatusCode} in {Elapsed:0.0000} ms";

    // Don't log health check endpoints
    options.GetLevel = (httpContext, elapsed, ex) =>
    {
        if (httpContext.Request.Path.StartsWithSegments("/health"))
            return LogEventLevel.Verbose;

        if (ex is not null || httpContext.Response.StatusCode >= 500)
            return LogEventLevel.Error;

        if (elapsed > 1000)
            return LogEventLevel.Warning;

        return LogEventLevel.Information;
    };
});
```

### OBS-06: Log Sensitive Data Safely

```csharp
// Create custom destructuring policy
public class SensitiveDataDestructuringPolicy : IDestructuringPolicy
{
    private static readonly HashSet<string> SensitiveProperties =
    [
        "password", "token", "secret", "apikey", "authorization",
        "creditcard", "ssn", "socialsecurity"
    ];

    public bool TryDestructure(
        object value,
        ILogEventPropertyValueFactory propertyValueFactory,
        out LogEventPropertyValue? result)
    {
        result = null;

        if (value is not object obj)
            return false;

        var properties = obj.GetType().GetProperties()
            .Select(p => new LogEventProperty(
                p.Name,
                IsSensitive(p.Name)
                    ? new ScalarValue("[REDACTED]")
                    : propertyValueFactory.CreatePropertyValue(p.GetValue(obj), true)));

        result = new StructureValue(properties);
        return true;
    }

    private static bool IsSensitive(string propertyName)
        => SensitiveProperties.Any(s =>
            propertyName.Contains(s, StringComparison.OrdinalIgnoreCase));
}

// Register
Log.Logger = new LoggerConfiguration()
    .Destructure.With<SensitiveDataDestructuringPolicy>()
    // ...
    .CreateLogger();
```

---

## Distributed Tracing

### OBS-07: Configure Activity Source

```csharp
// Define activity source for custom spans
public static class Telemetry
{
    public static readonly ActivitySource Source = new("OrderApi", "1.0.0");
}

// Usage in service
public class OrderService(ILogger<OrderService> logger)
{
    public async Task<Order> ProcessOrderAsync(Order order, CancellationToken ct)
    {
        using var activity = Telemetry.Source.StartActivity("ProcessOrder");
        activity?.SetTag("order.id", order.Id.Value.ToString());
        activity?.SetTag("order.customer_id", order.CustomerId.Value.ToString());
        activity?.SetTag("order.item_count", order.Items.Count);

        try
        {
            using (Telemetry.Source.StartActivity("ValidateOrder"))
            {
                await ValidateOrderAsync(order, ct);
            }

            using (Telemetry.Source.StartActivity("ProcessPayment"))
            {
                await ProcessPaymentAsync(order, ct);
            }

            activity?.SetStatus(ActivityStatusCode.Ok);
            return order;
        }
        catch (Exception ex)
        {
            activity?.SetStatus(ActivityStatusCode.Error, ex.Message);
            activity?.RecordException(ex);
            throw;
        }
    }
}
```

### OBS-08: Propagate Trace Context

```csharp
// HttpClient automatically propagates W3C trace context
// Configure named HttpClient with tracing
builder.Services.AddHttpClient("PaymentService", client =>
{
    client.BaseAddress = new Uri(builder.Configuration["Services:Payment:Url"]!);
})
.AddStandardResilienceHandler();

// For manual propagation
public class PaymentClient(HttpClient httpClient)
{
    public async Task<PaymentResult> ProcessAsync(PaymentRequest request, CancellationToken ct)
    {
        // Activity context is automatically propagated via headers
        // traceparent: 00-{trace-id}-{span-id}-{flags}
        // tracestate: optional vendor-specific data

        var response = await httpClient.PostAsJsonAsync("/payments", request, ct);
        return await response.Content.ReadFromJsonAsync<PaymentResult>(ct)
            ?? throw new PaymentException("Invalid response");
    }
}
```

---

## Metrics

### OBS-09: Define Custom Metrics

```csharp
// Define meters and instruments
public static class OrderMetrics
{
    private static readonly Meter Meter = new("OrderApi", "1.0.0");

    // Counter - monotonically increasing value
    public static readonly Counter<int> OrdersCreated =
        Meter.CreateCounter<int>(
            "orders.created",
            unit: "{order}",
            description: "Number of orders created");

    // Histogram - distribution of values
    public static readonly Histogram<double> OrderProcessingDuration =
        Meter.CreateHistogram<double>(
            "orders.processing.duration",
            unit: "ms",
            description: "Order processing duration");

    // UpDownCounter - value that can increase or decrease
    public static readonly UpDownCounter<int> PendingOrders =
        Meter.CreateUpDownCounter<int>(
            "orders.pending",
            unit: "{order}",
            description: "Number of pending orders");

    // ObservableGauge - current value at observation time
    public static readonly ObservableGauge<int> QueueLength =
        Meter.CreateObservableGauge(
            "orders.queue.length",
            () => GetQueueLength(),
            unit: "{order}",
            description: "Current order queue length");

    private static int GetQueueLength() => // Implementation
        0;
}

// Usage
public class OrderService
{
    public async Task<Order> CreateOrderAsync(CreateOrderRequest request, CancellationToken ct)
    {
        var stopwatch = Stopwatch.StartNew();

        var order = await ProcessAsync(request, ct);

        // Record metrics
        OrderMetrics.OrdersCreated.Add(1, new TagList
        {
            { "customer_tier", order.Customer.Tier.ToString() },
            { "region", order.ShippingAddress.Country }
        });

        OrderMetrics.OrderProcessingDuration.Record(
            stopwatch.ElapsedMilliseconds,
            new TagList { { "order_type", "standard" } });

        OrderMetrics.PendingOrders.Add(1);

        return order;
    }
}
```

### OBS-10: Expose Prometheus Metrics

```csharp
// Install: dotnet add package prometheus-net.AspNetCore

builder.Services.AddSingleton<CollectorRegistry>(Prometheus.Metrics.DefaultRegistry);

// Add metrics endpoint
app.UseMetricServer();  // Exposes /metrics

// Or use OpenTelemetry exporter
builder.Services.AddOpenTelemetry()
    .WithMetrics(metrics => metrics
        .AddMeter("OrderApi")
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddRuntimeInstrumentation()
        .AddPrometheusExporter());

app.UseOpenTelemetryPrometheusScrapingEndpoint();
```

---

## Health Checks

### OBS-11: Configure Health Checks

```csharp
builder.Services.AddHealthChecks()
    // Database health
    .AddNpgSql(
        builder.Configuration.GetConnectionString("Default")!,
        name: "postgresql",
        tags: ["db", "ready"])

    // Redis health
    .AddRedis(
        builder.Configuration.GetConnectionString("Redis")!,
        name: "redis",
        tags: ["cache", "ready"])

    // External service health
    .AddUrlGroup(
        new Uri(builder.Configuration["Services:Payment:HealthUrl"]!),
        name: "payment-service",
        tags: ["external", "ready"])

    // Custom health check
    .AddCheck<OrderProcessingHealthCheck>(
        "order-processing",
        tags: ["ready"]);

// Map health endpoints
app.MapHealthChecks("/health/live", new HealthCheckOptions
{
    Predicate = _ => false,  // Just check if app is running
    ResponseWriter = WriteHealthResponse
});

app.MapHealthChecks("/health/ready", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("ready"),
    ResponseWriter = WriteHealthResponse
});

app.MapHealthChecks("/health/startup", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("startup"),
    ResponseWriter = WriteHealthResponse
});

static Task WriteHealthResponse(HttpContext context, HealthReport report)
{
    context.Response.ContentType = "application/json";

    var response = new
    {
        status = report.Status.ToString(),
        checks = report.Entries.Select(e => new
        {
            name = e.Key,
            status = e.Value.Status.ToString(),
            description = e.Value.Description,
            duration = e.Value.Duration.TotalMilliseconds
        }),
        totalDuration = report.TotalDuration.TotalMilliseconds
    };

    return context.Response.WriteAsJsonAsync(response);
}
```

### OBS-12: Custom Health Check

```csharp
public class OrderProcessingHealthCheck(
    ApplicationDbContext context,
    ILogger<OrderProcessingHealthCheck> logger) : IHealthCheck
{
    public async Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context,
        CancellationToken ct = default)
    {
        try
        {
            // Check for stuck orders (older than 1 hour in pending state)
            var stuckOrderCount = await context.Orders
                .CountAsync(o =>
                    o.Status == OrderStatus.Processing &&
                    o.UpdatedAt < DateTime.UtcNow.AddHours(-1), ct);

            if (stuckOrderCount > 10)
            {
                return HealthCheckResult.Degraded(
                    $"Found {stuckOrderCount} potentially stuck orders",
                    data: new Dictionary<string, object>
                    {
                        ["stuck_orders"] = stuckOrderCount
                    });
            }

            if (stuckOrderCount > 0)
            {
                logger.LogWarning("Found {StuckOrderCount} potentially stuck orders", stuckOrderCount);
            }

            return HealthCheckResult.Healthy(
                "Order processing is healthy",
                data: new Dictionary<string, object>
                {
                    ["stuck_orders"] = stuckOrderCount
                });
        }
        catch (Exception ex)
        {
            logger.LogError(ex, "Health check failed");
            return HealthCheckResult.Unhealthy(
                "Failed to check order processing health",
                ex);
        }
    }
}
```

---

## OpenTelemetry

### OBS-13: Configure OpenTelemetry

```csharp
builder.Services.AddOpenTelemetry()
    .ConfigureResource(resource => resource
        .AddService(
            serviceName: "OrderApi",
            serviceVersion: typeof(Program).Assembly.GetName().Version?.ToString() ?? "1.0.0")
        .AddAttributes(new Dictionary<string, object>
        {
            ["deployment.environment"] = builder.Environment.EnvironmentName,
            ["host.name"] = Environment.MachineName
        }))
    .WithTracing(tracing => tracing
        .AddSource(Telemetry.Source.Name)
        .AddAspNetCoreInstrumentation(options =>
        {
            options.RecordException = true;
            options.Filter = context =>
                !context.Request.Path.StartsWithSegments("/health");
        })
        .AddHttpClientInstrumentation(options =>
        {
            options.RecordException = true;
        })
        .AddEntityFrameworkCoreInstrumentation(options =>
        {
            options.SetDbStatementForText = true;
        })
        .AddOtlpExporter(options =>
        {
            options.Endpoint = new Uri(builder.Configuration["Otlp:Endpoint"]!);
        }))
    .WithMetrics(metrics => metrics
        .AddMeter(Telemetry.Source.Name)
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddRuntimeInstrumentation()
        .AddProcessInstrumentation()
        .AddOtlpExporter(options =>
        {
            options.Endpoint = new Uri(builder.Configuration["Otlp:Endpoint"]!);
        }));

// Add logging export
builder.Logging.AddOpenTelemetry(logging =>
{
    logging.IncludeFormattedMessage = true;
    logging.IncludeScopes = true;
    logging.AddOtlpExporter(options =>
    {
        options.Endpoint = new Uri(builder.Configuration["Otlp:Endpoint"]!);
    });
});
```

### OBS-14: Baggage Propagation

```csharp
// Add business context that travels across service boundaries
public class TenantBaggageMiddleware(RequestDelegate next)
{
    public async Task InvokeAsync(HttpContext context)
    {
        var tenantId = context.User.FindFirst("tenant_id")?.Value;

        if (!string.IsNullOrEmpty(tenantId))
        {
            // Add to baggage - propagates to downstream services
            Baggage.SetBaggage("tenant.id", tenantId);

            // Also add to current activity
            Activity.Current?.SetBaggage("tenant.id", tenantId);
        }

        await next(context);
    }
}

// Read baggage in downstream service
public class DownstreamService
{
    public void ProcessRequest()
    {
        var tenantId = Baggage.GetBaggage("tenant.id");
        // Use tenant context
    }
}
```

### OBS-15: Exception Recording

```csharp
// Global exception handler with telemetry
public class GlobalExceptionHandler(ILogger<GlobalExceptionHandler> logger)
    : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(
        HttpContext httpContext,
        Exception exception,
        CancellationToken ct)
    {
        // Record exception in current activity
        var activity = Activity.Current;
        activity?.SetStatus(ActivityStatusCode.Error, exception.Message);
        activity?.RecordException(exception);

        // Add exception details as tags
        activity?.SetTag("exception.type", exception.GetType().Name);
        activity?.SetTag("exception.message", exception.Message);

        logger.LogError(exception,
            "Unhandled exception occurred. TraceId: {TraceId}",
            activity?.TraceId.ToString() ?? "N/A");

        var problemDetails = new ProblemDetails
        {
            Status = StatusCodes.Status500InternalServerError,
            Title = "An error occurred",
            Instance = httpContext.Request.Path,
            Extensions =
            {
                ["traceId"] = activity?.TraceId.ToString()
            }
        };

        httpContext.Response.StatusCode = StatusCodes.Status500InternalServerError;
        await httpContext.Response.WriteAsJsonAsync(problemDetails, ct);

        return true;
    }
}

// Register
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
app.UseExceptionHandler();
```

---

## Japanese Market: Documentation Standards

### OBS-16: Comprehensive Logging for Audit

```csharp
// Japanese market requires detailed audit logging for compliance
public class AuditLogger(ILogger<AuditLogger> logger)
{
    // 監査ログ - Audit log for all business operations
    public void LogBusinessOperation(
        string operationType,
        string entityType,
        string entityId,
        string userId,
        object? details = null)
    {
        logger.LogInformation(
            "AUDIT: {OperationType} on {EntityType} ({EntityId}) by {UserId}. Details: {@Details}",
            operationType,
            entityType,
            entityId,
            userId,
            details);
    }

    // 変更履歴 - Change history logging
    public void LogChange(
        string entityType,
        string entityId,
        string fieldName,
        object? oldValue,
        object? newValue,
        string userId)
    {
        logger.LogInformation(
            "CHANGE: {EntityType} ({EntityId}) field {FieldName} changed from {OldValue} to {NewValue} by {UserId}",
            entityType,
            entityId,
            fieldName,
            oldValue,
            newValue,
            userId);
    }
}
```

---

## European Market: GDPR Logging

### OBS-17: PII-Safe Logging

```csharp
// GDPR-compliant logging - never log PII directly
public class GdprSafeLogger(ILogger<GdprSafeLogger> logger)
{
    public void LogUserAction(Guid userId, string action, object? context = null)
    {
        // Log user ID (pseudonymous identifier), never email/name
        logger.LogInformation(
            "User {UserId} performed {Action}. Context: {@Context}",
            userId,
            action,
            context);
    }

    public void LogDataAccess(Guid userId, string dataType, string accessReason)
    {
        // Required for GDPR Article 30 - Records of Processing Activities
        logger.LogInformation(
            "DATA_ACCESS: User {UserId} accessed {DataType}. Reason: {AccessReason}. Timestamp: {Timestamp}",
            userId,
            dataType,
            accessReason,
            DateTime.UtcNow);
    }

    public void LogDataExport(Guid userId, string[] exportedDataTypes)
    {
        // GDPR Article 20 - Right to data portability
        logger.LogInformation(
            "DATA_EXPORT: User {UserId} exported data types: {DataTypes}",
            userId,
            string.Join(", ", exportedDataTypes));
    }

    public void LogDataDeletion(Guid userId, string deletionType)
    {
        // GDPR Article 17 - Right to erasure
        logger.LogInformation(
            "DATA_DELETION: User {UserId} data deletion ({DeletionType}) completed",
            userId,
            deletionType);
    }
}
```
