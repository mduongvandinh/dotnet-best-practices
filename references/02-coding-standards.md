# Coding Standards

> **Impact Level: HIGH**
>
> Consistent coding standards improve readability, reduce bugs, and make code reviews more efficient.

## Table of Contents
- [Naming Conventions](#naming-conventions)
- [C# 13 Features](#c-13-features)
- [Code Organization](#code-organization)
- [Async/Await Patterns](#asyncawait-patterns)
- [Null Handling](#null-handling)
- [Error Handling](#error-handling)
- [Comments and Documentation](#comments-and-documentation)

---

## Naming Conventions

### CODE-01: Follow .NET Naming Guidelines

| Element | Convention | Example |
|---------|-----------|---------|
| Namespace | PascalCase | `Company.Product.Feature` |
| Class/Record | PascalCase | `OrderService`, `CustomerDto` |
| Interface | IPascalCase | `IOrderRepository` |
| Method | PascalCase | `GetOrderAsync`, `CalculateTotal` |
| Property | PascalCase | `FirstName`, `IsActive` |
| Field (private) | _camelCase | `_orderRepository`, `_logger` |
| Field (const) | PascalCase | `MaxRetryCount`, `DefaultTimeout` |
| Parameter | camelCase | `orderId`, `cancellationToken` |
| Local variable | camelCase | `totalAmount`, `customerList` |
| Type parameter | TPascalCase | `TEntity`, `TResult` |

```csharp
// GOOD: Follows conventions
public class OrderService(
    IOrderRepository _orderRepository,
    ILogger<OrderService> _logger)
{
    private const int MaxRetryCount = 3;

    public async Task<Order?> GetOrderAsync(Guid orderId, CancellationToken ct = default)
    {
        var order = await _orderRepository.GetByIdAsync(orderId, ct);
        return order;
    }
}

// BAD: Inconsistent naming
public class orderService  // Should be PascalCase
{
    private IOrderRepository orderRepo;  // Should be _orderRepo
    private const int max_retry = 3;     // Should be MaxRetry

    public async Task<Order?> get_order(Guid OrderId)  // Multiple violations
    {
        var Order = await orderRepo.GetByIdAsync(OrderId);  // Should be 'order'
        return Order;
    }
}
```

### CODE-02: Use Meaningful Names

```csharp
// GOOD: Names reveal intent
public async Task<IReadOnlyList<Order>> GetPendingOrdersForCustomerAsync(
    CustomerId customerId,
    CancellationToken ct)
{
    var pendingOrders = await _context.Orders
        .Where(o => o.CustomerId == customerId && o.Status == OrderStatus.Pending)
        .ToListAsync(ct);

    return pendingOrders;
}

// BAD: Cryptic names
public async Task<IReadOnlyList<Order>> GetOrds(Guid cId, CancellationToken ct)
{
    var lst = await _context.Orders
        .Where(o => o.CustomerId == new CustomerId(cId) && o.Status == OrderStatus.Pending)
        .ToListAsync(ct);

    return lst;
}
```

### CODE-03: Avoid Hungarian Notation and Type Prefixes

```csharp
// GOOD
string customerName;
int orderCount;
List<Order> orders;
bool isActive;

// BAD
string strCustomerName;
int intOrderCount;
List<Order> lstOrders;
bool bIsActive;
```

---

## C# 13 Features

### CODE-04: Use Primary Constructors

```csharp
// GOOD: Primary constructor (C# 12+)
public class OrderService(
    IOrderRepository orderRepository,
    ICustomerRepository customerRepository,
    ILogger<OrderService> logger)
{
    public async Task<Order> CreateOrderAsync(CreateOrderRequest request, CancellationToken ct)
    {
        logger.LogInformation("Creating order for customer {CustomerId}", request.CustomerId);

        var customer = await customerRepository.GetByIdAsync(request.CustomerId, ct)
            ?? throw new CustomerNotFoundException(request.CustomerId);

        var order = Order.Create(customer.Id, request.Items);
        await orderRepository.AddAsync(order, ct);

        return order;
    }
}

// GOOD: Primary constructor with record
public record OrderDto(
    Guid Id,
    Guid CustomerId,
    OrderStatus Status,
    decimal TotalAmount,
    IReadOnlyList<OrderItemDto> Items);
```

### CODE-05: Use Collection Expressions

```csharp
// GOOD: Collection expressions (C# 12+)
List<int> numbers = [1, 2, 3, 4, 5];
int[] array = [1, 2, 3];
Span<int> span = [1, 2, 3];
HashSet<string> set = ["a", "b", "c"];

// Spread operator
int[] first = [1, 2, 3];
int[] second = [4, 5, 6];
int[] combined = [..first, ..second]; // [1, 2, 3, 4, 5, 6]

// Empty collection
List<Order> orders = [];

// BAD: Old syntax
List<int> numbers = new List<int> { 1, 2, 3, 4, 5 };
int[] array = new int[] { 1, 2, 3 };
List<Order> orders = new List<Order>();
```

### CODE-06: Use Pattern Matching

```csharp
// GOOD: Pattern matching
public decimal CalculateDiscount(Customer customer) => customer switch
{
    { Tier: CustomerTier.Platinum, YearsActive: > 5 } => 0.25m,
    { Tier: CustomerTier.Platinum } => 0.20m,
    { Tier: CustomerTier.Gold, YearsActive: > 3 } => 0.15m,
    { Tier: CustomerTier.Gold } => 0.10m,
    { Tier: CustomerTier.Silver } => 0.05m,
    _ => 0m
};

// List patterns (C# 11+)
public string DescribeList(int[] numbers) => numbers switch
{
    [] => "Empty",
    [var single] => $"Single: {single}",
    [var first, var second] => $"Pair: {first}, {second}",
    [var first, .., var last] => $"First: {first}, Last: {last}",
};

// Type patterns with when clause
public string ProcessPayment(Payment payment) => payment switch
{
    CreditCardPayment { Amount: > 1000 } cc => ProcessLargeCardPayment(cc),
    CreditCardPayment cc => ProcessCardPayment(cc),
    BankTransferPayment bt when bt.IsInternational => ProcessInternationalTransfer(bt),
    BankTransferPayment bt => ProcessDomesticTransfer(bt),
    CryptoPayment crypto => ProcessCryptoPayment(crypto),
    _ => throw new NotSupportedException($"Payment type {payment.GetType().Name} not supported")
};
```

### CODE-07: Use Raw String Literals for Multi-line Text

```csharp
// GOOD: Raw string literals (C# 11+)
var sql = """
    SELECT o.Id, o.CustomerId, o.TotalAmount
    FROM Orders o
    WHERE o.Status = @Status
      AND o.CreatedAt >= @StartDate
    ORDER BY o.CreatedAt DESC
    """;

var json = """
    {
        "name": "John Doe",
        "email": "john@example.com",
        "roles": ["admin", "user"]
    }
    """;

// With interpolation
var customerId = Guid.NewGuid();
var message = $"""
    Order confirmation for customer: {customerId}
    Thank you for your purchase!
    """;

// BAD: Escaped strings
var sql = "SELECT o.Id, o.CustomerId, o.TotalAmount\n" +
          "FROM Orders o\n" +
          "WHERE o.Status = @Status";
```

### CODE-08: Use Required Members

```csharp
// GOOD: Required members (C# 11+)
public class CreateOrderRequest
{
    public required Guid CustomerId { get; init; }
    public required List<OrderItemRequest> Items { get; init; }
    public string? Notes { get; init; }
}

// Compiler enforces initialization
var request = new CreateOrderRequest
{
    CustomerId = customerId,
    Items = items
    // Notes is optional
};

// This would cause compile error:
// var request = new CreateOrderRequest { Items = items }; // Missing CustomerId
```

### CODE-09: Use File-Scoped Types

```csharp
// GOOD: File-scoped type for internal helpers
file class OrderCalculator
{
    public static decimal CalculateSubtotal(IEnumerable<OrderItem> items)
        => items.Sum(i => i.Quantity * i.UnitPrice);
}

// Only accessible within this file
public class OrderService
{
    public decimal GetOrderSubtotal(Order order)
        => OrderCalculator.CalculateSubtotal(order.Items);
}
```

---

## Code Organization

### CODE-10: One Type Per File

```csharp
// GOOD: Order.cs
namespace Domain.Entities;

public class Order : AggregateRoot<OrderId>
{
    // ...
}

// GOOD: OrderItem.cs
namespace Domain.Entities;

public class OrderItem : Entity<OrderItemId>
{
    // ...
}

// EXCEPTION: Nested types that are tightly coupled
// Order.cs
public class Order
{
    public class OrderLine { }  // OK if only used within Order
}
```

### CODE-11: Use File-Scoped Namespaces

```csharp
// GOOD: File-scoped namespace (C# 10+)
namespace Application.Orders.Commands;

public record CreateOrderCommand(Guid CustomerId) : IRequest<Guid>;

// BAD: Block-scoped namespace (adds unnecessary indentation)
namespace Application.Orders.Commands
{
    public record CreateOrderCommand(Guid CustomerId) : IRequest<Guid>;
}
```

### CODE-12: Organize Members Consistently

```csharp
public class OrderService
{
    // 1. Constants
    private const int MaxRetryCount = 3;

    // 2. Static fields
    private static readonly TimeSpan DefaultTimeout = TimeSpan.FromSeconds(30);

    // 3. Instance fields (injected dependencies first)
    private readonly IOrderRepository _orderRepository;
    private readonly ILogger<OrderService> _logger;

    // 4. Constructors
    public OrderService(IOrderRepository orderRepository, ILogger<OrderService> logger)
    {
        _orderRepository = orderRepository;
        _logger = logger;
    }

    // 5. Properties
    public int ProcessedCount { get; private set; }

    // 6. Public methods
    public async Task<Order> CreateOrderAsync(CreateOrderRequest request, CancellationToken ct)
    {
        // ...
    }

    public async Task<Order?> GetOrderAsync(Guid orderId, CancellationToken ct)
    {
        // ...
    }

    // 7. Private methods
    private void ValidateRequest(CreateOrderRequest request)
    {
        // ...
    }
}
```

---

## Async/Await Patterns

### CODE-13: Always Use Async Suffix

```csharp
// GOOD
public async Task<Order> GetOrderAsync(Guid id, CancellationToken ct);
public async Task SaveOrderAsync(Order order, CancellationToken ct);
public async IAsyncEnumerable<Order> GetOrdersAsync(CancellationToken ct);

// BAD
public async Task<Order> GetOrder(Guid id, CancellationToken ct);  // Missing Async suffix
```

### CODE-14: Accept CancellationToken

```csharp
// GOOD: Accept and propagate CancellationToken
public async Task<Order?> GetOrderAsync(Guid orderId, CancellationToken ct = default)
{
    return await _context.Orders
        .Include(o => o.Items)
        .FirstOrDefaultAsync(o => o.Id == new OrderId(orderId), ct);
}

// GOOD: Use in streaming scenarios
public async IAsyncEnumerable<Order> GetOrdersAsync(
    [EnumeratorCancellation] CancellationToken ct = default)
{
    await foreach (var order in _context.Orders.AsAsyncEnumerable().WithCancellation(ct))
    {
        yield return order;
    }
}
```

### CODE-15: Avoid async void

```csharp
// GOOD: Return Task
public async Task HandleOrderCreatedAsync(OrderCreatedEvent e, CancellationToken ct)
{
    await _emailService.SendConfirmationAsync(e.OrderId, ct);
}

// BAD: async void (exceptions can't be caught)
public async void HandleOrderCreated(OrderCreatedEvent e)  // NEVER DO THIS
{
    await _emailService.SendConfirmationAsync(e.OrderId);
}

// EXCEPTION: Event handlers in UI frameworks
button.Click += async (sender, e) => await HandleClickAsync();
```

### CODE-16: Use ConfigureAwait Appropriately

```csharp
// Library code: Use ConfigureAwait(false) to avoid deadlocks
public async Task<Order?> GetOrderAsync(Guid orderId, CancellationToken ct)
{
    var order = await _httpClient
        .GetFromJsonAsync<Order>($"/orders/{orderId}", ct)
        .ConfigureAwait(false);

    return order;
}

// ASP.NET Core: ConfigureAwait(false) is optional (no sync context)
// But it's a good practice for library code that might be used elsewhere
```

---

## Null Handling

### CODE-17: Enable Nullable Reference Types

```xml
<!-- In .csproj -->
<PropertyGroup>
    <Nullable>enable</Nullable>
</PropertyGroup>
```

```csharp
// GOOD: Express nullability intent
public class CustomerService
{
    public async Task<Customer?> GetCustomerAsync(Guid id, CancellationToken ct)
    {
        return await _context.Customers.FindAsync([id], ct);
    }

    public async Task<Customer> GetCustomerRequiredAsync(Guid id, CancellationToken ct)
    {
        return await _context.Customers.FindAsync([id], ct)
            ?? throw new CustomerNotFoundException(id);
    }
}
```

### CODE-18: Use Null-Conditional and Null-Coalescing Operators

```csharp
// GOOD: Null-conditional operator
var customerName = order?.Customer?.Name;
var itemCount = order?.Items?.Count ?? 0;

// GOOD: Null-coalescing assignment
_cache ??= new Dictionary<string, object>();

// GOOD: Throw on null
var customer = await GetCustomerAsync(id, ct)
    ?? throw new CustomerNotFoundException(id);

// GOOD: Pattern matching for null checks
if (customer is { Email: not null } validCustomer)
{
    await SendEmailAsync(validCustomer.Email);
}
```

---

## Error Handling

### CODE-19: Use Result Pattern for Expected Failures

```csharp
// Result type for operations that can fail
public readonly record struct Result<T>
{
    public T? Value { get; }
    public Error? Error { get; }
    public bool IsSuccess => Error is null;
    public bool IsFailure => !IsSuccess;

    private Result(T? value, Error? error)
    {
        Value = value;
        Error = error;
    }

    public static Result<T> Success(T value) => new(value, null);
    public static Result<T> Failure(Error error) => new(default, error);

    public TResult Match<TResult>(
        Func<T, TResult> onSuccess,
        Func<Error, TResult> onFailure)
        => IsSuccess ? onSuccess(Value!) : onFailure(Error!);
}

// Usage
public Result<Order> CreateOrder(CreateOrderRequest request)
{
    if (request.Items.Count == 0)
        return Result<Order>.Failure(OrderErrors.NoItems);

    var order = new Order(request.CustomerId, request.Items);
    return Result<Order>.Success(order);
}

// In controller
var result = _orderService.CreateOrder(request);
return result.Match(
    order => Ok(order),
    error => BadRequest(error)
);
```

### CODE-20: Use Exceptions for Unexpected Failures

```csharp
// Custom exceptions for truly exceptional cases
public class OrderNotFoundException : Exception
{
    public Guid OrderId { get; }

    public OrderNotFoundException(Guid orderId)
        : base($"Order with ID {orderId} was not found")
    {
        OrderId = orderId;
    }
}

// Throw for programming errors or truly unexpected situations
public void ProcessOrder(Order order)
{
    ArgumentNullException.ThrowIfNull(order);

    if (order.Status == OrderStatus.Cancelled)
        throw new InvalidOperationException("Cannot process cancelled order");

    // Process...
}
```

---

## Comments and Documentation

### CODE-21: Write Self-Documenting Code

```csharp
// BAD: Comment explains what code does
// Loop through items and calculate total
decimal total = 0;
for (int i = 0; i < items.Count; i++)
{
    total += items[i].Price * items[i].Quantity;
}

// GOOD: Code is self-explanatory
var totalAmount = items.Sum(item => item.Price * item.Quantity);
```

### CODE-22: Use XML Documentation for Public APIs

```csharp
/// <summary>
/// Creates a new order for a customer.
/// </summary>
/// <param name="customerId">The unique identifier of the customer.</param>
/// <param name="items">The items to include in the order.</param>
/// <param name="ct">Cancellation token.</param>
/// <returns>The created order, or a failure result if validation fails.</returns>
/// <exception cref="CustomerNotFoundException">
/// Thrown when the customer does not exist.
/// </exception>
public async Task<Result<Order>> CreateOrderAsync(
    Guid customerId,
    IReadOnlyList<OrderItem> items,
    CancellationToken ct = default)
{
    // Implementation
}
```

### CODE-23: Comment the "Why", Not the "What"

```csharp
// GOOD: Explains WHY
// Using a 5-second delay to respect the API's rate limit of 12 requests/minute
await Task.Delay(TimeSpan.FromSeconds(5), ct);

// Japanese market requires all monetary calculations to round down
// per financial regulations (金融商品取引法)
var amount = Math.Floor(subtotal * taxRate);

// GDPR Article 17: Users must be able to request deletion within 30 days
// We soft-delete first, then hard-delete after the grace period
order.MarkForDeletion(gracePeriodDays: 30);

// BAD: Explains WHAT (code already shows this)
// Add 5 seconds delay
await Task.Delay(TimeSpan.FromSeconds(5), ct);
```

---

## Japanese Market Standards

### CODE-24: Documentation-First Development

```csharp
/// <summary>
/// 注文サービス - Order Service
///
/// Handles all order-related operations following the company's
/// order management workflow (注文管理フロー).
///
/// Business Rules (ビジネスルール):
/// - Orders cannot exceed ¥1,000,000 without manager approval
/// - International orders require additional verification
/// - All prices must be displayed with tax included (税込表示)
/// </summary>
public class OrderService : IOrderService
{
    // Implementation with thorough inline documentation
}
```

---

## European Market Standards

### CODE-25: GDPR-Aware Data Handling

```csharp
// Mark PII fields explicitly
public class Customer
{
    public Guid Id { get; set; }

    [PersonalData]  // GDPR: This is personal data
    public string FirstName { get; set; }

    [PersonalData]
    public string LastName { get; set; }

    [PersonalData]
    [ProtectedPersonalData]  // GDPR: Sensitive data requiring extra protection
    public string Email { get; set; }

    // Audit trail for GDPR compliance
    public DateTime? DataExportedAt { get; set; }
    public DateTime? DeletionRequestedAt { get; set; }
    public DateTime? DataDeletedAt { get; set; }
}
```
