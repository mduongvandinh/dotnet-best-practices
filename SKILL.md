---
name: dotnet-best-practices
description: Comprehensive performance, security, and architectural guidelines for .NET 9 and C# 13 applications. Includes enterprise patterns from European and Japanese markets.
version: 1.0.0
author: Claude Code
tags: [dotnet, csharp, aspnetcore, clean-architecture, ddd, security, performance]
---

# .NET 9 Best Practices

A comprehensive guide containing **85+ rules across 8 categories** for building production-ready .NET applications. Incorporates best practices from Microsoft, OWASP, and enterprise standards from European (GDPR-compliant) and Japanese (Monozukuri) markets.

## When to Apply

Reference these guidelines when:
- **Writing new code**: Creating ASP.NET Core applications, APIs, or services
- **Code review**: Evaluating pull requests for .NET projects
- **Refactoring**: Modernizing legacy .NET Framework or older .NET Core code
- **Architecture decisions**: Designing system structure and patterns
- **Security hardening**: Implementing authentication, authorization, and data protection
- **Performance optimization**: Improving response times and resource usage
- **Compliance work**: Meeting GDPR, HIPAA, or industry-specific requirements

## Priority-Ordered Guidelines

| Priority | Category | Impact | Description |
|----------|----------|--------|-------------|
| 1 | [Security](references/04-security.md) | CRITICAL | OWASP Top 10, authentication, authorization, GDPR compliance |
| 2 | [Architecture](references/01-architecture.md) | CRITICAL | Clean Architecture, DDD, CQRS, Event Sourcing |
| 3 | [API Design](references/03-api-design.md) | HIGH | RESTful principles, versioning, OpenAPI documentation |
| 4 | [Performance](references/05-performance.md) | HIGH | Async patterns, caching, memory management |
| 5 | [Coding Standards](references/02-coding-standards.md) | HIGH | C# 13 conventions, naming, formatting |
| 6 | [Testing](references/06-testing.md) | HIGH | xUnit, integration tests, TDD practices |
| 7 | [Database](references/07-database.md) | MEDIUM-HIGH | EF Core 9, migrations, query optimization |
| 8 | [Observability](references/08-observability.md) | MEDIUM | Logging, metrics, distributed tracing |

## Quick Reference

### CRITICAL: Security Patterns

```csharp
// SEC-01: Always use parameterized queries (EF Core handles this)
var user = await context.Users
    .Where(u => u.Email == email) // Safe - parameterized
    .FirstOrDefaultAsync();

// SEC-02: Use policy-based authorization
[Authorize(Policy = "RequireAdminRole")]
public async Task<IActionResult> DeleteUser(Guid id)

// SEC-03: Validate all input at system boundaries
public record CreateUserRequest(
    [Required, EmailAddress, MaxLength(256)] string Email,
    [Required, MinLength(8), MaxLength(100)] string Password
);

// SEC-04: Never expose internal errors to clients
app.UseExceptionHandler("/error");
```

### CRITICAL: Architecture Patterns

```csharp
// ARCH-01: Depend on abstractions, not concretions
public class OrderService(IOrderRepository repository, IEventPublisher events)

// ARCH-02: Keep domain logic in domain layer
public class Order : AggregateRoot
{
    public Result Cancel(string reason)
    {
        if (Status == OrderStatus.Shipped)
            return Result.Failure("Cannot cancel shipped orders");

        AddDomainEvent(new OrderCancelledEvent(Id, reason));
        Status = OrderStatus.Cancelled;
        return Result.Success();
    }
}

// ARCH-03: Use MediatR for CQRS
public record GetOrderQuery(Guid Id) : IRequest<OrderDto>;
public record CreateOrderCommand(CreateOrderDto Data) : IRequest<Guid>;
```

### HIGH: API Design Patterns

```csharp
// API-01: Use URI path versioning
[ApiController]
[Route("api/v{version:apiVersion}/[controller]")]
[ApiVersion("1.0")]
public class OrdersController : ControllerBase

// API-02: Return Problem Details for errors (RFC 7807)
return Problem(
    title: "Validation Failed",
    detail: "One or more validation errors occurred",
    statusCode: StatusCodes.Status400BadRequest
);

// API-03: Implement pagination by default
public record PagedRequest(int Page = 1, int PageSize = 20);
public record PagedResponse<T>(IEnumerable<T> Items, int Total, int Page, int PageSize);
```

### HIGH: Performance Patterns

```csharp
// PERF-01: Use async/await for I/O operations
public async Task<Order?> GetOrderAsync(Guid id, CancellationToken ct = default)
    => await _context.Orders.FindAsync([id], ct);

// PERF-02: Use IAsyncEnumerable for streaming
public async IAsyncEnumerable<Order> GetOrdersAsync([EnumeratorCancellation] CancellationToken ct)
{
    await foreach (var order in _context.Orders.AsAsyncEnumerable().WithCancellation(ct))
        yield return order;
}

// PERF-03: Avoid allocations in hot paths
// Bad: string.Format or string concatenation in loops
// Good: Use StringBuilder or ArrayPool<T>
```

### HIGH: Testing Patterns

```csharp
// TEST-01: Follow Arrange-Act-Assert pattern
[Fact]
public async Task CreateOrder_WithValidData_ReturnsCreatedOrder()
{
    // Arrange
    var command = new CreateOrderCommand(new CreateOrderDto("Product", 2));

    // Act
    var result = await _handler.Handle(command, CancellationToken.None);

    // Assert
    result.Should().NotBeEmpty();
    var order = await _context.Orders.FindAsync(result);
    order.Should().NotBeNull();
}

// TEST-02: Use WebApplicationFactory for integration tests
public class OrdersApiTests(WebApplicationFactory<Program> factory)
    : IClassFixture<WebApplicationFactory<Program>>
{
    [Fact]
    public async Task GetOrders_ReturnsOk()
    {
        var client = factory.CreateClient();
        var response = await client.GetAsync("/api/v1/orders");
        response.StatusCode.Should().Be(HttpStatusCode.OK);
    }
}
```

## Market-Specific Guidelines

### Japanese Market (Monozukuri Philosophy)

> "Code designed to last 20 years, not 2 years"

| Principle | Implementation |
|-----------|----------------|
| Documentation-first | Write specs before code, maintain ADRs |
| Zero-bug mindset | 4-stage testing: unit → integration → system → acceptance |
| Consistency over cleverness | Prefer readable code over smart code |
| Long-term maintainability | Avoid trendy libraries without proven track record |

### European Market (GDPR & Enterprise)

| Requirement | Implementation |
|-------------|----------------|
| Data minimization | Only collect necessary data |
| Right to erasure | Implement hard/soft delete with audit |
| Consent management | Track and respect user consent |
| Data portability | Export user data in standard formats |
| Audit logging | Log all PII access with correlation IDs |

## Rule Categories

Rules are prefixed by category for easy reference:

- `ARCH-##` - Architecture patterns
- `CODE-##` - Coding standards and conventions
- `API-##` - API design guidelines
- `SEC-##` - Security practices
- `PERF-##` - Performance optimization
- `TEST-##` - Testing patterns
- `DB-##` - Database and EF Core patterns
- `OBS-##` - Observability and monitoring

## References

- [01-architecture.md](references/01-architecture.md) - Clean Architecture, DDD, CQRS, Event Sourcing
- [02-coding-standards.md](references/02-coding-standards.md) - C# 13 conventions, naming, formatting
- [03-api-design.md](references/03-api-design.md) - RESTful API design, versioning, OpenAPI
- [04-security.md](references/04-security.md) - OWASP, authentication, authorization, GDPR
- [05-performance.md](references/05-performance.md) - Async patterns, caching, memory management
- [06-testing.md](references/06-testing.md) - xUnit, integration testing, TDD
- [07-database.md](references/07-database.md) - EF Core 9, migrations, query optimization
- [08-observability.md](references/08-observability.md) - Logging, metrics, distributed tracing

## External Resources

### Official Documentation
- [ASP.NET Core Best Practices](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/best-practices)
- [.NET API Design Guidelines](https://learn.microsoft.com/en-us/dotnet/standard/design-guidelines/)
- [C# Coding Conventions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions)

### GitHub Repositories
- [awesome-dotnet](https://github.com/quozd/awesome-dotnet) - Curated .NET libraries
- [clean-code-dotnet](https://github.com/thangchung/clean-code-dotnet) - Clean code for .NET
- [CleanArchitecture](https://github.com/ardalis/CleanArchitecture) - ASP.NET Core template
- [EquinoxProject](https://github.com/EduardoPires/EquinoxProject) - DDD + CQRS example

### Security
- [OWASP .NET Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DotNet_Security_Cheat_Sheet.html)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
