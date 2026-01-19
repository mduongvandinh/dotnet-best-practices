# Architecture Guidelines

> **Impact Level: CRITICAL**
>
> Architecture decisions have the highest long-term impact on maintainability, testability, and scalability.

## Table of Contents
- [Clean Architecture](#clean-architecture)
- [Domain-Driven Design (DDD)](#domain-driven-design-ddd)
- [CQRS Pattern](#cqrs-pattern)
- [Event Sourcing](#event-sourcing)
- [Vertical Slice Architecture](#vertical-slice-architecture)
- [Project Structure](#project-structure)

---

## Clean Architecture

### ARCH-01: Follow the Dependency Rule

Dependencies must point inward. Outer layers can depend on inner layers, never the reverse.

```
┌─────────────────────────────────────────────────────────────┐
│                    Infrastructure                            │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                   Application                        │    │
│  │  ┌─────────────────────────────────────────────┐    │    │
│  │  │                  Domain                      │    │    │
│  │  │  ┌─────────────────────────────────────┐    │    │    │
│  │  │  │            Entities                  │    │    │    │
│  │  │  └─────────────────────────────────────┘    │    │    │
│  │  └─────────────────────────────────────────────┘    │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

```csharp
// GOOD: Domain layer has no external dependencies
namespace Domain.Entities;

public class Order : AggregateRoot<Guid>
{
    public CustomerId CustomerId { get; private set; }
    public Money TotalAmount { get; private set; }
    public OrderStatus Status { get; private set; }

    // Domain logic lives here
    public Result Ship(ShippingInfo shipping)
    {
        if (Status != OrderStatus.Confirmed)
            return Result.Failure(OrderErrors.CannotShipUnconfirmedOrder);

        Status = OrderStatus.Shipped;
        AddDomainEvent(new OrderShippedEvent(Id, shipping));
        return Result.Success();
    }
}

// BAD: Domain depending on infrastructure
public class Order
{
    private readonly IEmailService _emailService; // VIOLATION!

    public void Ship()
    {
        _emailService.SendShippingNotification(); // Domain shouldn't know about email
    }
}
```

### ARCH-02: Define Clear Layer Responsibilities

| Layer | Responsibility | Contains |
|-------|---------------|----------|
| **Domain** | Business logic and rules | Entities, Value Objects, Domain Events, Aggregates |
| **Application** | Use case orchestration | Commands, Queries, Handlers, DTOs, Interfaces |
| **Infrastructure** | External concerns | Repositories, External APIs, Database, Email |
| **Presentation** | User interface | Controllers, ViewModels, Middleware |

```csharp
// Domain Layer - Pure business logic
namespace Domain.Entities;

public class Customer : AggregateRoot<CustomerId>
{
    private readonly List<Order> _orders = [];

    public Email Email { get; private set; }
    public CustomerTier Tier { get; private set; }

    public Result PlaceOrder(Order order)
    {
        if (_orders.Count(o => o.Status == OrderStatus.Pending) >= 5)
            return Result.Failure(CustomerErrors.TooManyPendingOrders);

        _orders.Add(order);
        RecalculateTier();
        return Result.Success();
    }

    private void RecalculateTier()
    {
        Tier = _orders.Sum(o => o.TotalAmount.Value) switch
        {
            >= 10000 => CustomerTier.Platinum,
            >= 5000 => CustomerTier.Gold,
            >= 1000 => CustomerTier.Silver,
            _ => CustomerTier.Bronze
        };
    }
}

// Application Layer - Use case orchestration
namespace Application.Orders.Commands;

public record CreateOrderCommand(Guid CustomerId, List<OrderItemDto> Items) : IRequest<Result<Guid>>;

public class CreateOrderCommandHandler(
    ICustomerRepository customers,
    IOrderRepository orders,
    IUnitOfWork unitOfWork) : IRequestHandler<CreateOrderCommand, Result<Guid>>
{
    public async Task<Result<Guid>> Handle(CreateOrderCommand request, CancellationToken ct)
    {
        var customer = await customers.GetByIdAsync(new CustomerId(request.CustomerId), ct);
        if (customer is null)
            return Result.Failure<Guid>(CustomerErrors.NotFound);

        var order = Order.Create(customer.Id, request.Items);
        var result = customer.PlaceOrder(order);

        if (result.IsFailure)
            return Result.Failure<Guid>(result.Error);

        await orders.AddAsync(order, ct);
        await unitOfWork.SaveChangesAsync(ct);

        return Result.Success(order.Id.Value);
    }
}
```

### ARCH-03: Use Dependency Injection Properly

```csharp
// Register services by layer in Program.cs
var builder = WebApplication.CreateBuilder(args);

// Domain services (if any stateless domain services exist)
builder.Services.AddScoped<IOrderDomainService, OrderDomainService>();

// Application services
builder.Services.AddMediatR(cfg => cfg.RegisterServicesFromAssembly(typeof(CreateOrderCommand).Assembly));
builder.Services.AddValidatorsFromAssembly(typeof(CreateOrderCommandValidator).Assembly);

// Infrastructure services
builder.Services.AddScoped<IOrderRepository, OrderRepository>();
builder.Services.AddScoped<IUnitOfWork, UnitOfWork>();
builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseNpgsql(builder.Configuration.GetConnectionString("Default")));

// Use extension methods for cleaner registration
public static class DependencyInjection
{
    public static IServiceCollection AddApplication(this IServiceCollection services)
    {
        services.AddMediatR(cfg => cfg.RegisterServicesFromAssembly(Assembly.GetExecutingAssembly()));
        services.AddValidatorsFromAssembly(Assembly.GetExecutingAssembly());
        return services;
    }

    public static IServiceCollection AddInfrastructure(this IServiceCollection services, IConfiguration config)
    {
        services.AddDbContext<ApplicationDbContext>(options =>
            options.UseNpgsql(config.GetConnectionString("Default")));

        services.AddScoped<IOrderRepository, OrderRepository>();
        services.AddScoped<IUnitOfWork, UnitOfWork>();
        return services;
    }
}
```

---

## Domain-Driven Design (DDD)

### ARCH-04: Use Value Objects for Domain Concepts

```csharp
// Value Object - Immutable, equality by value
public sealed record Money
{
    public decimal Amount { get; }
    public Currency Currency { get; }

    private Money(decimal amount, Currency currency)
    {
        Amount = amount;
        Currency = currency;
    }

    public static Result<Money> Create(decimal amount, Currency currency)
    {
        if (amount < 0)
            return Result.Failure<Money>(MoneyErrors.NegativeAmount);

        return Result.Success(new Money(amount, currency));
    }

    public Money Add(Money other)
    {
        if (Currency != other.Currency)
            throw new InvalidOperationException("Cannot add different currencies");

        return new Money(Amount + other.Amount, Currency);
    }

    public static Money operator +(Money left, Money right) => left.Add(right);
}

// Value Object for Email with validation
public sealed record Email
{
    public string Value { get; }

    private Email(string value) => Value = value;

    public static Result<Email> Create(string email)
    {
        if (string.IsNullOrWhiteSpace(email))
            return Result.Failure<Email>(EmailErrors.Empty);

        if (email.Length > 256)
            return Result.Failure<Email>(EmailErrors.TooLong);

        if (!EmailRegex().IsMatch(email))
            return Result.Failure<Email>(EmailErrors.InvalidFormat);

        return Result.Success(new Email(email.ToLowerInvariant()));
    }

    [GeneratedRegex(@"^[^@\s]+@[^@\s]+\.[^@\s]+$", RegexOptions.Compiled)]
    private static partial Regex EmailRegex();
}

// Strongly-typed ID
public readonly record struct OrderId(Guid Value)
{
    public static OrderId New() => new(Guid.NewGuid());
    public static OrderId Empty => new(Guid.Empty);
    public override string ToString() => Value.ToString();
}
```

### ARCH-05: Aggregate Root as Consistency Boundary

```csharp
public abstract class AggregateRoot<TId> : Entity<TId> where TId : notnull
{
    private readonly List<IDomainEvent> _domainEvents = [];

    public IReadOnlyCollection<IDomainEvent> DomainEvents => _domainEvents.AsReadOnly();

    protected void AddDomainEvent(IDomainEvent domainEvent)
        => _domainEvents.Add(domainEvent);

    public void ClearDomainEvents()
        => _domainEvents.Clear();
}

// Order as Aggregate Root - controls access to OrderItems
public class Order : AggregateRoot<OrderId>
{
    private readonly List<OrderItem> _items = [];

    public CustomerId CustomerId { get; private set; }
    public OrderStatus Status { get; private set; }
    public Money TotalAmount { get; private set; }
    public IReadOnlyCollection<OrderItem> Items => _items.AsReadOnly();

    private Order() { } // EF Core

    public static Order Create(CustomerId customerId, List<OrderItemDto> items)
    {
        var order = new Order
        {
            Id = OrderId.New(),
            CustomerId = customerId,
            Status = OrderStatus.Pending,
            TotalAmount = Money.Zero(Currency.USD)
        };

        foreach (var item in items)
        {
            order.AddItem(item.ProductId, item.Quantity, item.UnitPrice);
        }

        order.AddDomainEvent(new OrderCreatedEvent(order.Id));
        return order;
    }

    // All modifications go through the aggregate root
    public Result AddItem(ProductId productId, int quantity, Money unitPrice)
    {
        if (Status != OrderStatus.Pending)
            return Result.Failure(OrderErrors.CannotModifyNonPendingOrder);

        var existingItem = _items.FirstOrDefault(i => i.ProductId == productId);
        if (existingItem is not null)
        {
            existingItem.IncreaseQuantity(quantity);
        }
        else
        {
            _items.Add(new OrderItem(productId, quantity, unitPrice));
        }

        RecalculateTotal();
        return Result.Success();
    }

    public Result RemoveItem(ProductId productId)
    {
        if (Status != OrderStatus.Pending)
            return Result.Failure(OrderErrors.CannotModifyNonPendingOrder);

        var item = _items.FirstOrDefault(i => i.ProductId == productId);
        if (item is null)
            return Result.Failure(OrderErrors.ItemNotFound);

        _items.Remove(item);
        RecalculateTotal();
        return Result.Success();
    }

    private void RecalculateTotal()
    {
        TotalAmount = _items.Aggregate(
            Money.Zero(Currency.USD),
            (total, item) => total + item.Subtotal);
    }
}
```

### ARCH-06: Domain Events for Cross-Aggregate Communication

```csharp
// Domain Event definition
public interface IDomainEvent
{
    DateTime OccurredOn { get; }
}

public record OrderCreatedEvent(OrderId OrderId) : IDomainEvent
{
    public DateTime OccurredOn { get; } = DateTime.UtcNow;
}

public record OrderShippedEvent(OrderId OrderId, ShippingInfo Shipping) : IDomainEvent
{
    public DateTime OccurredOn { get; } = DateTime.UtcNow;
}

// Domain Event Handler (in Application layer)
public class OrderCreatedEventHandler(
    INotificationService notifications,
    IInventoryService inventory) : INotificationHandler<OrderCreatedEvent>
{
    public async Task Handle(OrderCreatedEvent notification, CancellationToken ct)
    {
        // Reserve inventory
        await inventory.ReserveItemsAsync(notification.OrderId, ct);

        // Send confirmation email
        await notifications.SendOrderConfirmationAsync(notification.OrderId, ct);
    }
}

// Dispatch domain events after SaveChanges
public class UnitOfWork(ApplicationDbContext context, IMediator mediator) : IUnitOfWork
{
    public async Task SaveChangesAsync(CancellationToken ct = default)
    {
        // Get all domain events before saving
        var domainEvents = context.ChangeTracker.Entries<AggregateRoot<object>>()
            .SelectMany(e => e.Entity.DomainEvents)
            .ToList();

        // Clear events from entities
        foreach (var entry in context.ChangeTracker.Entries<AggregateRoot<object>>())
        {
            entry.Entity.ClearDomainEvents();
        }

        await context.SaveChangesAsync(ct);

        // Dispatch events after successful save
        foreach (var domainEvent in domainEvents)
        {
            await mediator.Publish(domainEvent, ct);
        }
    }
}
```

---

## CQRS Pattern

### ARCH-07: Separate Commands from Queries

```csharp
// Command - Modifies state, returns minimal data
public record CreateOrderCommand(
    Guid CustomerId,
    List<OrderItemDto> Items) : IRequest<Result<Guid>>;

public record CancelOrderCommand(Guid OrderId, string Reason) : IRequest<Result>;

// Query - Read-only, returns data
public record GetOrderQuery(Guid OrderId) : IRequest<OrderDto?>;

public record GetOrdersQuery(
    Guid? CustomerId,
    OrderStatus? Status,
    int Page = 1,
    int PageSize = 20) : IRequest<PagedResult<OrderSummaryDto>>;

// Command Handler - Uses domain model
public class CreateOrderCommandHandler(
    ICustomerRepository customers,
    IOrderRepository orders,
    IUnitOfWork unitOfWork) : IRequestHandler<CreateOrderCommand, Result<Guid>>
{
    public async Task<Result<Guid>> Handle(CreateOrderCommand request, CancellationToken ct)
    {
        var customer = await customers.GetByIdAsync(new CustomerId(request.CustomerId), ct);
        if (customer is null)
            return Result.Failure<Guid>(CustomerErrors.NotFound);

        var order = Order.Create(customer.Id, request.Items);
        await orders.AddAsync(order, ct);
        await unitOfWork.SaveChangesAsync(ct);

        return Result.Success(order.Id.Value);
    }
}

// Query Handler - Can use optimized read path
public class GetOrderQueryHandler(
    ApplicationDbContext context) : IRequestHandler<GetOrderQuery, OrderDto?>
{
    public async Task<OrderDto?> Handle(GetOrderQuery request, CancellationToken ct)
    {
        return await context.Orders
            .Where(o => o.Id == new OrderId(request.OrderId))
            .Select(o => new OrderDto(
                o.Id.Value,
                o.CustomerId.Value,
                o.Status,
                o.TotalAmount.Amount,
                o.Items.Select(i => new OrderItemDto(
                    i.ProductId.Value,
                    i.Quantity,
                    i.UnitPrice.Amount)).ToList()))
            .FirstOrDefaultAsync(ct);
    }
}
```

### ARCH-08: Use Pipeline Behaviors for Cross-Cutting Concerns

```csharp
// Validation behavior
public class ValidationBehavior<TRequest, TResponse>(
    IEnumerable<IValidator<TRequest>> validators)
    : IPipelineBehavior<TRequest, TResponse>
    where TRequest : IRequest<TResponse>
{
    public async Task<TResponse> Handle(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken ct)
    {
        if (!validators.Any())
            return await next();

        var context = new ValidationContext<TRequest>(request);
        var failures = validators
            .Select(v => v.Validate(context))
            .SelectMany(r => r.Errors)
            .Where(f => f is not null)
            .ToList();

        if (failures.Count != 0)
            throw new ValidationException(failures);

        return await next();
    }
}

// Logging behavior
public class LoggingBehavior<TRequest, TResponse>(
    ILogger<LoggingBehavior<TRequest, TResponse>> logger)
    : IPipelineBehavior<TRequest, TResponse>
    where TRequest : IRequest<TResponse>
{
    public async Task<TResponse> Handle(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken ct)
    {
        var requestName = typeof(TRequest).Name;

        logger.LogInformation("Handling {RequestName}: {@Request}", requestName, request);

        var stopwatch = Stopwatch.StartNew();
        var response = await next();
        stopwatch.Stop();

        logger.LogInformation(
            "Handled {RequestName} in {ElapsedMs}ms",
            requestName,
            stopwatch.ElapsedMilliseconds);

        return response;
    }
}

// Registration
services.AddMediatR(cfg =>
{
    cfg.RegisterServicesFromAssembly(typeof(CreateOrderCommand).Assembly);
    cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(ValidationBehavior<,>));
    cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(LoggingBehavior<,>));
});
```

---

## Event Sourcing

### ARCH-09: Store Events Instead of State (When Appropriate)

```csharp
// Event-sourced aggregate
public class BankAccount : EventSourcedAggregate
{
    public AccountId Id { get; private set; }
    public Money Balance { get; private set; }
    public AccountStatus Status { get; private set; }

    // Rebuild state from events
    protected override void Apply(IDomainEvent @event)
    {
        switch (@event)
        {
            case AccountOpenedEvent e:
                Id = e.AccountId;
                Balance = Money.Zero(e.Currency);
                Status = AccountStatus.Active;
                break;

            case MoneyDepositedEvent e:
                Balance = Balance.Add(e.Amount);
                break;

            case MoneyWithdrawnEvent e:
                Balance = Balance.Subtract(e.Amount);
                break;

            case AccountClosedEvent:
                Status = AccountStatus.Closed;
                break;
        }
    }

    // Commands produce events
    public Result Deposit(Money amount)
    {
        if (Status != AccountStatus.Active)
            return Result.Failure(AccountErrors.AccountNotActive);

        if (amount.Amount <= 0)
            return Result.Failure(AccountErrors.InvalidAmount);

        RaiseEvent(new MoneyDepositedEvent(Id, amount, DateTime.UtcNow));
        return Result.Success();
    }

    public Result Withdraw(Money amount)
    {
        if (Status != AccountStatus.Active)
            return Result.Failure(AccountErrors.AccountNotActive);

        if (Balance.Amount < amount.Amount)
            return Result.Failure(AccountErrors.InsufficientFunds);

        RaiseEvent(new MoneyWithdrawnEvent(Id, amount, DateTime.UtcNow));
        return Result.Success();
    }
}

// Event store interface
public interface IEventStore
{
    Task<IReadOnlyList<IDomainEvent>> GetEventsAsync(string streamId, CancellationToken ct);
    Task AppendEventsAsync(string streamId, IEnumerable<IDomainEvent> events, long expectedVersion, CancellationToken ct);
}
```

### ARCH-10: When to Use Event Sourcing

| Use Event Sourcing When | Avoid Event Sourcing When |
|------------------------|---------------------------|
| Full audit trail required | Simple CRUD operations |
| Complex business workflows | High-frequency updates |
| Need to replay/debug history | Team unfamiliar with pattern |
| Regulatory compliance (finance, healthcare) | Tight deadlines |
| Event-driven architecture already in place | Small/simple domain |

---

## Vertical Slice Architecture

### ARCH-11: Organize by Feature, Not Layer (Alternative)

```
Features/
├── Orders/
│   ├── CreateOrder/
│   │   ├── CreateOrderCommand.cs
│   │   ├── CreateOrderHandler.cs
│   │   ├── CreateOrderValidator.cs
│   │   └── CreateOrderEndpoint.cs
│   ├── GetOrder/
│   │   ├── GetOrderQuery.cs
│   │   ├── GetOrderHandler.cs
│   │   └── GetOrderEndpoint.cs
│   └── CancelOrder/
│       ├── CancelOrderCommand.cs
│       ├── CancelOrderHandler.cs
│       └── CancelOrderEndpoint.cs
├── Customers/
│   └── ...
└── Products/
    └── ...
```

```csharp
// Everything for a feature in one file (for simple features)
namespace Features.Orders.CreateOrder;

public record CreateOrderCommand(Guid CustomerId, List<OrderItemDto> Items) : IRequest<Result<Guid>>;

public class CreateOrderValidator : AbstractValidator<CreateOrderCommand>
{
    public CreateOrderValidator()
    {
        RuleFor(x => x.CustomerId).NotEmpty();
        RuleFor(x => x.Items).NotEmpty();
        RuleForEach(x => x.Items).ChildRules(item =>
        {
            item.RuleFor(x => x.Quantity).GreaterThan(0);
            item.RuleFor(x => x.UnitPrice).GreaterThan(0);
        });
    }
}

public class CreateOrderHandler(ApplicationDbContext context)
    : IRequestHandler<CreateOrderCommand, Result<Guid>>
{
    public async Task<Result<Guid>> Handle(CreateOrderCommand request, CancellationToken ct)
    {
        // Implementation
    }
}

public static class CreateOrderEndpoint
{
    public static void Map(IEndpointRouteBuilder app)
    {
        app.MapPost("/api/orders", async (CreateOrderCommand command, IMediator mediator) =>
        {
            var result = await mediator.Send(command);
            return result.IsSuccess
                ? Results.Created($"/api/orders/{result.Value}", result.Value)
                : Results.BadRequest(result.Error);
        })
        .WithName("CreateOrder")
        .WithTags("Orders")
        .Produces<Guid>(StatusCodes.Status201Created)
        .ProducesProblem(StatusCodes.Status400BadRequest);
    }
}
```

---

## Project Structure

### ARCH-12: Recommended Solution Structure

```
src/
├── Domain/
│   ├── Common/
│   │   ├── Entity.cs
│   │   ├── AggregateRoot.cs
│   │   ├── ValueObject.cs
│   │   └── IDomainEvent.cs
│   ├── Entities/
│   │   ├── Order.cs
│   │   ├── Customer.cs
│   │   └── Product.cs
│   ├── ValueObjects/
│   │   ├── Money.cs
│   │   ├── Email.cs
│   │   └── Address.cs
│   ├── Events/
│   │   ├── OrderCreatedEvent.cs
│   │   └── OrderShippedEvent.cs
│   ├── Errors/
│   │   ├── OrderErrors.cs
│   │   └── CustomerErrors.cs
│   └── Domain.csproj
│
├── Application/
│   ├── Common/
│   │   ├── Interfaces/
│   │   │   ├── IOrderRepository.cs
│   │   │   └── IUnitOfWork.cs
│   │   ├── Behaviors/
│   │   │   ├── ValidationBehavior.cs
│   │   │   └── LoggingBehavior.cs
│   │   └── Models/
│   │       ├── Result.cs
│   │       └── PagedResult.cs
│   ├── Orders/
│   │   ├── Commands/
│   │   │   ├── CreateOrder/
│   │   │   └── CancelOrder/
│   │   ├── Queries/
│   │   │   ├── GetOrder/
│   │   │   └── GetOrders/
│   │   └── EventHandlers/
│   │       └── OrderCreatedEventHandler.cs
│   ├── DependencyInjection.cs
│   └── Application.csproj
│
├── Infrastructure/
│   ├── Persistence/
│   │   ├── ApplicationDbContext.cs
│   │   ├── Configurations/
│   │   │   ├── OrderConfiguration.cs
│   │   │   └── CustomerConfiguration.cs
│   │   ├── Repositories/
│   │   │   ├── OrderRepository.cs
│   │   │   └── CustomerRepository.cs
│   │   └── UnitOfWork.cs
│   ├── Services/
│   │   ├── EmailService.cs
│   │   └── PaymentService.cs
│   ├── DependencyInjection.cs
│   └── Infrastructure.csproj
│
├── WebApi/
│   ├── Controllers/
│   │   └── OrdersController.cs
│   ├── Middleware/
│   │   └── ExceptionHandlingMiddleware.cs
│   ├── Program.cs
│   └── WebApi.csproj
│
tests/
├── Domain.Tests/
├── Application.Tests/
├── Infrastructure.Tests/
└── WebApi.Tests/
```

---

## Decision Matrix

### ARCH-13: When to Use Which Architecture

| Scenario | Recommended Approach |
|----------|---------------------|
| Simple CRUD app | Minimal APIs + EF Core |
| Medium complexity | Clean Architecture (3-4 layers) |
| Complex domain logic | Clean Architecture + DDD |
| Multiple bounded contexts | Modular Monolith |
| High scalability needs | Microservices |
| Full audit requirements | Event Sourcing |
| Rapid feature development | Vertical Slice |

### Japanese Market Consideration

> **Monozukuri Principle**: Choose architecture based on long-term maintainability, not short-term velocity. A well-structured Clean Architecture project may take longer initially but pays dividends over 10+ years of maintenance.

### European Market Consideration

> **GDPR by Design**: Architecture must support data subject rights (erasure, portability, access) from day one. Consider how personal data flows through each layer and ensure audit capabilities.
