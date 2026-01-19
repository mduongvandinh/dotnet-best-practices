# Performance Guidelines

> **Impact Level: HIGH**
>
> Performance issues lead to poor user experience, increased costs, and scalability problems.

## Table of Contents
- [Async/Await Best Practices](#asyncawait-best-practices)
- [Memory Management](#memory-management)
- [Caching Strategies](#caching-strategies)
- [Response Optimization](#response-optimization)
- [Database Performance](#database-performance)
- [Benchmarking](#benchmarking)

---

## Async/Await Best Practices

### PERF-01: Always Use Async for I/O Operations

```csharp
// GOOD: Async for I/O-bound operations
public async Task<Order?> GetOrderAsync(Guid orderId, CancellationToken ct)
{
    return await _context.Orders
        .Include(o => o.Items)
        .FirstOrDefaultAsync(o => o.Id == new OrderId(orderId), ct);
}

public async Task<string> GetExternalDataAsync(string url, CancellationToken ct)
{
    using var response = await _httpClient.GetAsync(url, ct);
    response.EnsureSuccessStatusCode();
    return await response.Content.ReadAsStringAsync(ct);
}

// BAD: Blocking async code
public Order? GetOrder(Guid orderId)
{
    // This blocks the thread!
    return _context.Orders
        .FirstOrDefaultAsync(o => o.Id == new OrderId(orderId))
        .Result;  // NEVER use .Result or .Wait()
}
```

### PERF-02: Avoid Async Over Sync

```csharp
// BAD: Wrapping synchronous code in Task.Run
public async Task<int> CalculateTotalAsync(Order order)
{
    // This wastes a thread pool thread
    return await Task.Run(() => order.Items.Sum(i => i.Quantity * i.UnitPrice));
}

// GOOD: Keep synchronous code synchronous
public int CalculateTotal(Order order)
{
    return order.Items.Sum(i => i.Quantity * i.UnitPrice);
}

// GOOD: If you need async interface, return completed task
public Task<int> CalculateTotalAsync(Order order)
{
    var total = order.Items.Sum(i => i.Quantity * i.UnitPrice);
    return Task.FromResult(total);
}

// Better: Use ValueTask for hot paths
public ValueTask<int> CalculateTotalAsync(Order order)
{
    var total = order.Items.Sum(i => i.Quantity * i.UnitPrice);
    return ValueTask.FromResult(total);
}
```

### PERF-03: Use ValueTask for Hot Paths

```csharp
// GOOD: ValueTask for frequently synchronous operations
public ValueTask<Order?> GetCachedOrderAsync(Guid orderId, CancellationToken ct)
{
    if (_cache.TryGetValue(orderId, out Order? order))
    {
        return ValueTask.FromResult(order);  // No allocation
    }

    return new ValueTask<Order?>(GetOrderFromDatabaseAsync(orderId, ct));
}

// GOOD: IAsyncEnumerable for streaming
public async IAsyncEnumerable<Order> GetOrdersStreamAsync(
    [EnumeratorCancellation] CancellationToken ct = default)
{
    await foreach (var order in _context.Orders.AsAsyncEnumerable().WithCancellation(ct))
    {
        yield return order;
    }
}

// Usage
await foreach (var order in GetOrdersStreamAsync(ct))
{
    await ProcessOrderAsync(order, ct);
}
```

### PERF-04: Run Independent Tasks in Parallel

```csharp
// GOOD: Parallel independent operations
public async Task<DashboardData> GetDashboardAsync(Guid userId, CancellationToken ct)
{
    // Start all tasks concurrently
    var ordersTask = _orderService.GetRecentOrdersAsync(userId, ct);
    var statsTask = _statsService.GetUserStatsAsync(userId, ct);
    var notificationsTask = _notificationService.GetUnreadAsync(userId, ct);

    // Wait for all to complete
    await Task.WhenAll(ordersTask, statsTask, notificationsTask);

    return new DashboardData
    {
        RecentOrders = await ordersTask,
        Stats = await statsTask,
        Notifications = await notificationsTask
    };
}

// GOOD: With timeout and cancellation
public async Task<DashboardData> GetDashboardWithTimeoutAsync(
    Guid userId,
    CancellationToken ct)
{
    using var cts = CancellationTokenSource.CreateLinkedTokenSource(ct);
    cts.CancelAfter(TimeSpan.FromSeconds(10));

    try
    {
        var tasks = new Task[]
        {
            _orderService.GetRecentOrdersAsync(userId, cts.Token),
            _statsService.GetUserStatsAsync(userId, cts.Token)
        };

        await Task.WhenAll(tasks);
        // Build result...
    }
    catch (OperationCanceledException) when (!ct.IsCancellationRequested)
    {
        // Timeout occurred, return partial data or cached data
        return await GetCachedDashboardAsync(userId, ct);
    }
}
```

### PERF-05: Avoid Async Void

```csharp
// BAD: async void (exceptions are unobservable)
public async void ProcessOrder(Order order)
{
    await _emailService.SendConfirmationAsync(order);  // Exception lost!
}

// GOOD: Return Task
public async Task ProcessOrderAsync(Order order, CancellationToken ct)
{
    await _emailService.SendConfirmationAsync(order, ct);
}

// GOOD: Fire-and-forget with proper error handling
public void EnqueueOrderProcessing(Order order)
{
    _ = ProcessOrderWithErrorHandlingAsync(order);
}

private async Task ProcessOrderWithErrorHandlingAsync(Order order)
{
    try
    {
        await _emailService.SendConfirmationAsync(order);
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "Failed to process order {OrderId}", order.Id);
        // Potentially queue for retry
    }
}
```

---

## Memory Management

### PERF-06: Avoid Large Object Heap Allocations

```csharp
// BAD: Creates large array on LOH (>= 85,000 bytes)
var largeArray = new byte[100_000];

// GOOD: Use ArrayPool for temporary large arrays
public async Task ProcessLargeFileAsync(Stream stream, CancellationToken ct)
{
    var buffer = ArrayPool<byte>.Shared.Rent(81920);  // ~80KB, under LOH threshold
    try
    {
        int bytesRead;
        while ((bytesRead = await stream.ReadAsync(buffer, ct)) > 0)
        {
            await ProcessChunkAsync(buffer.AsMemory(0, bytesRead), ct);
        }
    }
    finally
    {
        ArrayPool<byte>.Shared.Return(buffer);
    }
}

// GOOD: Use RecyclableMemoryStream for large memory streams
using Microsoft.IO;

public class LargeDataProcessor(RecyclableMemoryStreamManager streamManager)
{
    public async Task<byte[]> ProcessAsync(Stream input, CancellationToken ct)
    {
        using var ms = streamManager.GetStream();
        await input.CopyToAsync(ms, ct);
        return ms.ToArray();
    }
}

// Register in DI
builder.Services.AddSingleton<RecyclableMemoryStreamManager>();
```

### PERF-07: Use Span<T> and Memory<T> for Buffer Operations

```csharp
// GOOD: Use Span<T> for stack-based operations
public int ParseNumbers(ReadOnlySpan<char> input)
{
    var sum = 0;
    foreach (var range in input.Split(','))
    {
        if (int.TryParse(input[range], out var number))
        {
            sum += number;
        }
    }
    return sum;
}

// GOOD: Use stackalloc for small temporary buffers
public string FormatGuid(Guid guid)
{
    Span<char> buffer = stackalloc char[36];
    guid.TryFormat(buffer, out _);
    return new string(buffer);
}

// GOOD: Memory<T> for async operations
public async Task ProcessDataAsync(Memory<byte> data, CancellationToken ct)
{
    await _stream.WriteAsync(data, ct);
}
```

### PERF-08: Minimize String Allocations

```csharp
// BAD: String concatenation in loop
public string BuildReport(IEnumerable<Order> orders)
{
    var result = "";
    foreach (var order in orders)
    {
        result += $"Order {order.Id}: {order.TotalAmount}\n";  // Many allocations!
    }
    return result;
}

// GOOD: Use StringBuilder
public string BuildReport(IEnumerable<Order> orders)
{
    var sb = new StringBuilder();
    foreach (var order in orders)
    {
        sb.AppendLine($"Order {order.Id}: {order.TotalAmount}");
    }
    return sb.ToString();
}

// GOOD: Use string interpolation with handler (C# 10+)
public string FormatOrder(Order order)
{
    // Compiler optimizes this
    return $"Order {order.Id}: {order.TotalAmount:C2}";
}

// GOOD: Use string.Create for complex scenarios
public string CreateFormattedId(Guid id)
{
    return string.Create(38, id, (span, guid) =>
    {
        span[0] = '[';
        guid.TryFormat(span[1..], out _);
        span[37] = ']';
    });
}

// GOOD: Use CompositeFormat for repeated formatting (NET 8+)
private static readonly CompositeFormat OrderFormat =
    CompositeFormat.Parse("Order {0}: {1:C2}");

public string FormatOrder(Order order)
{
    return string.Format(null, OrderFormat, order.Id, order.TotalAmount);
}
```

### PERF-09: Object Pooling for Expensive Objects

```csharp
// GOOD: Pool expensive objects
public class ExpensiveObjectPool
{
    private readonly ObjectPool<ExpensiveObject> _pool;

    public ExpensiveObjectPool(ObjectPoolProvider provider)
    {
        _pool = provider.Create(new ExpensiveObjectPolicy());
    }

    public async Task ProcessAsync(Data data, CancellationToken ct)
    {
        var obj = _pool.Get();
        try
        {
            await obj.ProcessAsync(data, ct);
        }
        finally
        {
            _pool.Return(obj);
        }
    }
}

public class ExpensiveObjectPolicy : PooledObjectPolicy<ExpensiveObject>
{
    public override ExpensiveObject Create() => new ExpensiveObject();

    public override bool Return(ExpensiveObject obj)
    {
        obj.Reset();
        return true;
    }
}

// Register
builder.Services.AddSingleton<ObjectPoolProvider, DefaultObjectPoolProvider>();
builder.Services.AddSingleton<ExpensiveObjectPool>();
```

---

## Caching Strategies

### PERF-10: In-Memory Caching

```csharp
// Configure memory cache
builder.Services.AddMemoryCache(options =>
{
    options.SizeLimit = 1024;  // Limit cache size
});

// Caching service
public class ProductCacheService(
    IMemoryCache cache,
    IProductRepository repository,
    ILogger<ProductCacheService> logger)
{
    private static readonly TimeSpan DefaultExpiration = TimeSpan.FromMinutes(5);

    public async Task<Product?> GetProductAsync(Guid productId, CancellationToken ct)
    {
        var cacheKey = $"product:{productId}";

        if (cache.TryGetValue(cacheKey, out Product? product))
        {
            logger.LogDebug("Cache hit for product {ProductId}", productId);
            return product;
        }

        product = await repository.GetByIdAsync(productId, ct);

        if (product is not null)
        {
            var options = new MemoryCacheEntryOptions()
                .SetSlidingExpiration(DefaultExpiration)
                .SetAbsoluteExpiration(TimeSpan.FromHours(1))
                .SetSize(1)
                .RegisterPostEvictionCallback((key, value, reason, state) =>
                {
                    logger.LogDebug("Cache entry {Key} evicted: {Reason}", key, reason);
                });

            cache.Set(cacheKey, product, options);
        }

        return product;
    }

    public void InvalidateProduct(Guid productId)
    {
        cache.Remove($"product:{productId}");
    }
}
```

### PERF-11: Distributed Caching with Redis

```csharp
// Configure Redis
builder.Services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = builder.Configuration.GetConnectionString("Redis");
    options.InstanceName = "MyApp:";
});

// Distributed cache service
public class DistributedCacheService(
    IDistributedCache cache,
    ILogger<DistributedCacheService> logger)
{
    private static readonly DistributedCacheEntryOptions DefaultOptions = new()
    {
        SlidingExpiration = TimeSpan.FromMinutes(5),
        AbsoluteExpirationRelativeToNow = TimeSpan.FromHours(1)
    };

    public async Task<T?> GetOrCreateAsync<T>(
        string key,
        Func<CancellationToken, Task<T?>> factory,
        DistributedCacheEntryOptions? options = null,
        CancellationToken ct = default)
    {
        var cached = await cache.GetAsync(key, ct);

        if (cached is not null)
        {
            logger.LogDebug("Distributed cache hit for {Key}", key);
            return JsonSerializer.Deserialize<T>(cached);
        }

        var value = await factory(ct);

        if (value is not null)
        {
            var serialized = JsonSerializer.SerializeToUtf8Bytes(value);
            await cache.SetAsync(key, serialized, options ?? DefaultOptions, ct);
        }

        return value;
    }

    public async Task RemoveAsync(string key, CancellationToken ct = default)
    {
        await cache.RemoveAsync(key, ct);
    }
}
```

### PERF-12: Output Caching (ASP.NET Core 7+)

```csharp
// Configure output caching
builder.Services.AddOutputCache(options =>
{
    options.AddBasePolicy(builder => builder.Expire(TimeSpan.FromMinutes(5)));

    options.AddPolicy("Products", builder => builder
        .Expire(TimeSpan.FromMinutes(10))
        .Tag("products"));

    options.AddPolicy("UserSpecific", builder => builder
        .SetVaryByHeader("Authorization")
        .Expire(TimeSpan.FromMinutes(1)));
});

app.UseOutputCache();

// Apply to endpoints
[HttpGet]
[OutputCache(PolicyName = "Products")]
public async Task<IActionResult> GetProducts(CancellationToken ct)
{
    return Ok(await _productService.GetAllAsync(ct));
}

[HttpGet("{id:guid}")]
[OutputCache(Duration = 60, VaryByRouteValueNames = ["id"])]
public async Task<IActionResult> GetProduct(Guid id, CancellationToken ct)
{
    return Ok(await _productService.GetByIdAsync(id, ct));
}

// Invalidate cache
public class ProductService(IOutputCacheStore cacheStore)
{
    public async Task UpdateProductAsync(Product product, CancellationToken ct)
    {
        // Update product...

        // Invalidate cache by tag
        await cacheStore.EvictByTagAsync("products", ct);
    }
}
```

### PERF-13: Response Caching

```csharp
// Configure response caching
builder.Services.AddResponseCaching();

app.UseResponseCaching();

// Apply cache headers
[HttpGet]
[ResponseCache(Duration = 300, Location = ResponseCacheLocation.Any)]
public async Task<IActionResult> GetPublicData(CancellationToken ct)
{
    return Ok(await _service.GetPublicDataAsync(ct));
}

// No caching for sensitive data
[HttpGet("profile")]
[ResponseCache(Duration = 0, Location = ResponseCacheLocation.None, NoStore = true)]
public async Task<IActionResult> GetProfile(CancellationToken ct)
{
    return Ok(await _service.GetUserProfileAsync(ct));
}

// Custom cache profiles
builder.Services.AddControllers(options =>
{
    options.CacheProfiles.Add("Default", new CacheProfile
    {
        Duration = 60,
        Location = ResponseCacheLocation.Any
    });

    options.CacheProfiles.Add("NoCache", new CacheProfile
    {
        Duration = 0,
        Location = ResponseCacheLocation.None,
        NoStore = true
    });
});
```

---

## Response Optimization

### PERF-14: Response Compression

```csharp
// Configure compression
builder.Services.AddResponseCompression(options =>
{
    options.EnableForHttps = true;
    options.Providers.Add<BrotliCompressionProvider>();
    options.Providers.Add<GzipCompressionProvider>();
    options.MimeTypes = ResponseCompressionDefaults.MimeTypes.Concat(
        ["application/json", "application/xml"]);
});

builder.Services.Configure<BrotliCompressionProviderOptions>(options =>
{
    options.Level = CompressionLevel.Optimal;
});

builder.Services.Configure<GzipCompressionProviderOptions>(options =>
{
    options.Level = CompressionLevel.Optimal;
});

// Use compression (before other middleware that might write to response)
app.UseResponseCompression();
```

### PERF-15: Pagination to Limit Response Size

```csharp
// Always paginate large collections
public async Task<PagedResult<OrderDto>> GetOrdersAsync(
    GetOrdersQuery query,
    CancellationToken ct)
{
    var queryable = _context.Orders.AsQueryable();

    // Apply filters...

    var totalCount = await queryable.CountAsync(ct);

    var items = await queryable
        .OrderByDescending(o => o.CreatedAt)
        .Skip((query.Page - 1) * query.PageSize)
        .Take(query.PageSize)
        .Select(o => new OrderDto(o.Id, o.TotalAmount, o.Status))
        .ToListAsync(ct);

    return new PagedResult<OrderDto>(
        items,
        query.Page,
        query.PageSize,
        totalCount);
}

// Use cursor-based pagination for large datasets
public async Task<CursorPagedResult<OrderDto>> GetOrdersCursorAsync(
    string? cursor,
    int pageSize,
    CancellationToken ct)
{
    var query = _context.Orders.OrderByDescending(o => o.CreatedAt).AsQueryable();

    if (cursor is not null)
    {
        var cursorDate = DecodeCursor(cursor);
        query = query.Where(o => o.CreatedAt < cursorDate);
    }

    var items = await query
        .Take(pageSize + 1)  // Fetch one extra to check for more
        .Select(o => new OrderDto(o.Id, o.TotalAmount, o.Status, o.CreatedAt))
        .ToListAsync(ct);

    var hasMore = items.Count > pageSize;
    if (hasMore)
        items.RemoveAt(items.Count - 1);

    var nextCursor = hasMore ? EncodeCursor(items.Last().CreatedAt) : null;

    return new CursorPagedResult<OrderDto>(items, nextCursor);
}
```

---

## Database Performance

### PERF-16: Optimize EF Core Queries

```csharp
// GOOD: Select only needed columns
var orderSummaries = await _context.Orders
    .Where(o => o.Status == OrderStatus.Pending)
    .Select(o => new OrderSummaryDto(o.Id, o.TotalAmount, o.CreatedAt))
    .ToListAsync(ct);

// GOOD: Use AsSplitQuery for complex includes
var orders = await _context.Orders
    .Include(o => o.Items)
    .Include(o => o.Customer)
    .AsSplitQuery()  // Prevents cartesian explosion
    .Where(o => o.Status == OrderStatus.Pending)
    .ToListAsync(ct);

// GOOD: Use AsNoTracking for read-only queries
var products = await _context.Products
    .AsNoTracking()
    .Where(p => p.IsActive)
    .ToListAsync(ct);

// GOOD: Compiled queries for frequently executed queries
private static readonly Func<ApplicationDbContext, Guid, Task<Order?>> GetOrderById =
    EF.CompileAsyncQuery((ApplicationDbContext context, Guid id) =>
        context.Orders.FirstOrDefault(o => o.Id == new OrderId(id)));

public async Task<Order?> GetOrderAsync(Guid id)
{
    return await GetOrderById(_context, id);
}
```

### PERF-17: Batch Operations

```csharp
// GOOD: Bulk insert
public async Task ImportProductsAsync(List<Product> products, CancellationToken ct)
{
    // Using EF Core bulk extensions
    await _context.BulkInsertAsync(products, ct);
}

// GOOD: ExecuteUpdate for bulk updates (EF Core 7+)
await _context.Products
    .Where(p => p.CategoryId == categoryId)
    .ExecuteUpdateAsync(s => s
        .SetProperty(p => p.IsActive, false)
        .SetProperty(p => p.UpdatedAt, DateTime.UtcNow),
        ct);

// GOOD: ExecuteDelete for bulk deletes (EF Core 7+)
await _context.Orders
    .Where(o => o.Status == OrderStatus.Cancelled && o.CreatedAt < cutoffDate)
    .ExecuteDeleteAsync(ct);
```

---

## Benchmarking

### PERF-18: Use BenchmarkDotNet

```csharp
using BenchmarkDotNet.Attributes;
using BenchmarkDotNet.Running;

[MemoryDiagnoser]
[RankColumn]
public class StringConcatBenchmarks
{
    private readonly string[] _items = Enumerable.Range(0, 100)
        .Select(i => $"Item{i}")
        .ToArray();

    [Benchmark(Baseline = true)]
    public string Concatenation()
    {
        var result = "";
        foreach (var item in _items)
            result += item;
        return result;
    }

    [Benchmark]
    public string StringBuilder()
    {
        var sb = new StringBuilder();
        foreach (var item in _items)
            sb.Append(item);
        return sb.ToString();
    }

    [Benchmark]
    public string StringJoin()
    {
        return string.Join("", _items);
    }

    [Benchmark]
    public string StringConcat()
    {
        return string.Concat(_items);
    }
}

// Run benchmarks
// BenchmarkRunner.Run<StringConcatBenchmarks>();
```

### PERF-19: Profile in Production

```csharp
// Add mini profiler for development/staging
builder.Services.AddMiniProfiler(options =>
{
    options.RouteBasePath = "/profiler";
    options.ColorScheme = StackExchange.Profiling.ColorScheme.Dark;
    options.SqlFormatter = new StackExchange.Profiling.SqlFormatters.InlineFormatter();
}).AddEntityFramework();

if (!app.Environment.IsProduction())
{
    app.UseMiniProfiler();
}

// Profile specific operations
using (MiniProfiler.Current.Step("Database Query"))
{
    var orders = await _context.Orders.ToListAsync(ct);
}

using (MiniProfiler.Current.CustomTiming("http", "External API call"))
{
    var response = await _httpClient.GetAsync(url, ct);
}
```
