# Testing Guidelines

> **Impact Level: HIGH**
>
> Tests provide confidence in code changes, serve as documentation, and enable safe refactoring.

## Table of Contents
- [Testing Philosophy](#testing-philosophy)
- [Unit Testing](#unit-testing)
- [Integration Testing](#integration-testing)
- [Test Organization](#test-organization)
- [Mocking and Fakes](#mocking-and-fakes)
- [Test Data](#test-data)
- [Code Coverage](#code-coverage)

---

## Testing Philosophy

### TEST-01: Testing Pyramid

```
         /\
        /  \      E2E Tests (Few)
       /----\     - Full system tests
      /      \    - Slow, expensive
     /--------\   Integration Tests (Some)
    /          \  - API/Database tests
   /------------\ - Medium speed
  /              \Unit Tests (Many)
 /----------------\- Fast, isolated
                   - Bulk of tests
```

### TEST-02: What to Test

| Test Type | What to Test | What NOT to Test |
|-----------|-------------|------------------|
| **Unit** | Business logic, algorithms, domain rules | Framework code, getters/setters |
| **Integration** | API endpoints, database queries, external services | Every permutation of inputs |
| **E2E** | Critical user journeys, smoke tests | Edge cases (handle in unit tests) |

---

## Unit Testing

### TEST-03: Follow Arrange-Act-Assert Pattern

```csharp
public class OrderServiceTests
{
    [Fact]
    public async Task CreateOrder_WithValidRequest_ReturnsCreatedOrder()
    {
        // Arrange
        var mockRepository = new Mock<IOrderRepository>();
        var mockUnitOfWork = new Mock<IUnitOfWork>();
        var service = new OrderService(mockRepository.Object, mockUnitOfWork.Object);

        var request = new CreateOrderRequest(
            CustomerId: Guid.NewGuid(),
            Items: [new OrderItemRequest(Guid.NewGuid(), 2, 10.00m)]);

        // Act
        var result = await service.CreateOrderAsync(request, CancellationToken.None);

        // Assert
        result.Should().NotBeNull();
        result.IsSuccess.Should().BeTrue();
        mockRepository.Verify(r => r.AddAsync(It.IsAny<Order>(), It.IsAny<CancellationToken>()), Times.Once);
    }
}
```

### TEST-04: Use Descriptive Test Names

```csharp
// GOOD: Name describes scenario and expected result
[Fact]
public async Task CancelOrder_WhenOrderIsShipped_ReturnsCannotCancelError()

[Fact]
public async Task CalculateDiscount_ForPlatinumCustomerWithFiveYears_Returns25Percent()

[Fact]
public async Task ValidateEmail_WithInvalidFormat_ReturnsFalse()

// BAD: Vague names
[Fact]
public async Task Test1()

[Fact]
public async Task CancelOrderTest()

[Fact]
public async Task ItWorks()
```

### TEST-05: Test One Thing Per Test

```csharp
// GOOD: Single responsibility per test
[Fact]
public void Order_AddItem_IncreasesItemCount()
{
    var order = CreateTestOrder();
    var initialCount = order.Items.Count;

    order.AddItem(new ProductId(Guid.NewGuid()), 1, Money.Create(10m, Currency.USD).Value);

    order.Items.Count.Should().Be(initialCount + 1);
}

[Fact]
public void Order_AddItem_UpdatesTotalAmount()
{
    var order = CreateTestOrder();
    var initialTotal = order.TotalAmount;
    var itemPrice = Money.Create(10m, Currency.USD).Value;

    order.AddItem(new ProductId(Guid.NewGuid()), 2, itemPrice);

    order.TotalAmount.Should().Be(initialTotal + Money.Create(20m, Currency.USD).Value);
}

// BAD: Testing multiple things
[Fact]
public void Order_AddItem_Works()
{
    var order = CreateTestOrder();

    order.AddItem(new ProductId(Guid.NewGuid()), 2, Money.Create(10m, Currency.USD).Value);

    order.Items.Count.Should().Be(1);
    order.TotalAmount.Should().Be(Money.Create(20m, Currency.USD).Value);
    order.Status.Should().Be(OrderStatus.Pending);  // Unrelated assertion
}
```

### TEST-06: Use Theory for Parameterized Tests

```csharp
public class EmailValidatorTests
{
    [Theory]
    [InlineData("test@example.com", true)]
    [InlineData("user.name@domain.co.uk", true)]
    [InlineData("invalid", false)]
    [InlineData("missing@domain", false)]
    [InlineData("@nodomain.com", false)]
    [InlineData("", false)]
    [InlineData(null, false)]
    public void IsValid_ReturnsExpectedResult(string? email, bool expected)
    {
        var result = EmailValidator.IsValid(email);

        result.Should().Be(expected);
    }
}

// Using ClassData for complex test data
public class DiscountCalculatorTests
{
    [Theory]
    [ClassData(typeof(DiscountTestData))]
    public void CalculateDiscount_ReturnsExpectedDiscount(
        Customer customer,
        decimal expectedDiscount)
    {
        var calculator = new DiscountCalculator();

        var result = calculator.Calculate(customer);

        result.Should().Be(expectedDiscount);
    }
}

public class DiscountTestData : IEnumerable<object[]>
{
    public IEnumerator<object[]> GetEnumerator()
    {
        yield return [new Customer { Tier = CustomerTier.Bronze }, 0m];
        yield return [new Customer { Tier = CustomerTier.Silver }, 0.05m];
        yield return [new Customer { Tier = CustomerTier.Gold }, 0.10m];
        yield return [new Customer { Tier = CustomerTier.Platinum }, 0.20m];
    }

    IEnumerator IEnumerable.GetEnumerator() => GetEnumerator();
}
```

### TEST-07: Use FluentAssertions

```csharp
// GOOD: FluentAssertions are readable
order.Status.Should().Be(OrderStatus.Confirmed);
order.Items.Should().HaveCount(3);
order.Items.Should().Contain(i => i.ProductId == productId);
order.TotalAmount.Amount.Should().BeApproximately(100.00m, 0.01m);
order.CreatedAt.Should().BeCloseTo(DateTime.UtcNow, TimeSpan.FromSeconds(1));

// Collections
orders.Should().NotBeEmpty()
    .And.HaveCount(5)
    .And.OnlyContain(o => o.Status == OrderStatus.Pending);

// Exceptions
var act = () => order.Cancel("reason");
act.Should().Throw<InvalidOperationException>()
    .WithMessage("*cannot cancel*");

// Async
var act = async () => await service.ProcessAsync(invalidData, CancellationToken.None);
await act.Should().ThrowAsync<ValidationException>();

// Object comparison
order.Should().BeEquivalentTo(expectedOrder, options => options
    .Excluding(o => o.Id)
    .Excluding(o => o.CreatedAt));
```

---

## Integration Testing

### TEST-08: Use WebApplicationFactory

```csharp
public class OrdersApiTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;
    private readonly WebApplicationFactory<Program> _factory;

    public OrdersApiTests(WebApplicationFactory<Program> factory)
    {
        _factory = factory.WithWebHostBuilder(builder =>
        {
            builder.ConfigureServices(services =>
            {
                // Replace real database with in-memory
                services.RemoveAll<DbContextOptions<ApplicationDbContext>>();
                services.AddDbContext<ApplicationDbContext>(options =>
                    options.UseInMemoryDatabase("TestDb"));

                // Replace external services with fakes
                services.RemoveAll<IEmailService>();
                services.AddSingleton<IEmailService, FakeEmailService>();
            });
        });

        _client = _factory.CreateClient();
    }

    [Fact]
    public async Task GetOrders_ReturnsOkWithOrders()
    {
        // Arrange
        await SeedTestDataAsync();

        // Act
        var response = await _client.GetAsync("/api/v1/orders");

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.OK);

        var orders = await response.Content.ReadFromJsonAsync<List<OrderDto>>();
        orders.Should().NotBeEmpty();
    }

    [Fact]
    public async Task CreateOrder_WithValidData_ReturnsCreated()
    {
        // Arrange
        var request = new CreateOrderRequest(
            CustomerId: Guid.NewGuid(),
            Items: [new OrderItemRequest(Guid.NewGuid(), 2)]);

        // Act
        var response = await _client.PostAsJsonAsync("/api/v1/orders", request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Created);
        response.Headers.Location.Should().NotBeNull();
    }

    [Fact]
    public async Task CreateOrder_WithInvalidData_ReturnsBadRequest()
    {
        // Arrange
        var request = new CreateOrderRequest(Guid.Empty, []);

        // Act
        var response = await _client.PostAsJsonAsync("/api/v1/orders", request);

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.BadRequest);

        var problemDetails = await response.Content.ReadFromJsonAsync<ValidationProblemDetails>();
        problemDetails!.Errors.Should().ContainKey("CustomerId");
    }

    private async Task SeedTestDataAsync()
    {
        using var scope = _factory.Services.CreateScope();
        var context = scope.ServiceProvider.GetRequiredService<ApplicationDbContext>();
        context.Orders.Add(CreateTestOrder());
        await context.SaveChangesAsync();
    }
}
```

### TEST-09: Use TestContainers for Real Database Tests

```csharp
public class DatabaseIntegrationTests : IAsyncLifetime
{
    private readonly PostgreSqlContainer _postgres = new PostgreSqlBuilder()
        .WithImage("postgres:16-alpine")
        .Build();

    private ApplicationDbContext _context = null!;

    public async Task InitializeAsync()
    {
        await _postgres.StartAsync();

        var options = new DbContextOptionsBuilder<ApplicationDbContext>()
            .UseNpgsql(_postgres.GetConnectionString())
            .Options;

        _context = new ApplicationDbContext(options);
        await _context.Database.MigrateAsync();
    }

    public async Task DisposeAsync()
    {
        await _context.DisposeAsync();
        await _postgres.DisposeAsync();
    }

    [Fact]
    public async Task Repository_CanSaveAndRetrieveOrder()
    {
        // Arrange
        var repository = new OrderRepository(_context);
        var order = Order.Create(
            new CustomerId(Guid.NewGuid()),
            [new OrderItemDto(Guid.NewGuid(), 1, 10.00m)]);

        // Act
        await repository.AddAsync(order, CancellationToken.None);
        await _context.SaveChangesAsync();

        var retrieved = await repository.GetByIdAsync(order.Id, CancellationToken.None);

        // Assert
        retrieved.Should().NotBeNull();
        retrieved!.Id.Should().Be(order.Id);
    }
}
```

### TEST-10: Test with Authentication

```csharp
public class AuthenticatedApiTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly WebApplicationFactory<Program> _factory;

    public AuthenticatedApiTests(WebApplicationFactory<Program> factory)
    {
        _factory = factory;
    }

    [Fact]
    public async Task ProtectedEndpoint_WithValidToken_ReturnsOk()
    {
        // Arrange
        var client = _factory.CreateClient();
        var token = GenerateTestJwtToken(userId: Guid.NewGuid(), roles: ["User"]);
        client.DefaultRequestHeaders.Authorization =
            new AuthenticationHeaderValue("Bearer", token);

        // Act
        var response = await client.GetAsync("/api/v1/orders/my-orders");

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.OK);
    }

    [Fact]
    public async Task ProtectedEndpoint_WithoutToken_ReturnsUnauthorized()
    {
        // Arrange
        var client = _factory.CreateClient();

        // Act
        var response = await client.GetAsync("/api/v1/orders/my-orders");

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Unauthorized);
    }

    [Fact]
    public async Task AdminEndpoint_WithUserRole_ReturnsForbidden()
    {
        // Arrange
        var client = _factory.CreateClient();
        var token = GenerateTestJwtToken(userId: Guid.NewGuid(), roles: ["User"]);
        client.DefaultRequestHeaders.Authorization =
            new AuthenticationHeaderValue("Bearer", token);

        // Act
        var response = await client.DeleteAsync("/api/v1/orders/" + Guid.NewGuid());

        // Assert
        response.StatusCode.Should().Be(HttpStatusCode.Forbidden);
    }

    private string GenerateTestJwtToken(Guid userId, string[] roles)
    {
        var claims = new List<Claim>
        {
            new(ClaimTypes.NameIdentifier, userId.ToString()),
            new(ClaimTypes.Email, "test@example.com")
        };

        claims.AddRange(roles.Select(r => new Claim(ClaimTypes.Role, r)));

        var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes("TestSecretKeyThatIsLongEnough123!"));
        var credentials = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);

        var token = new JwtSecurityToken(
            issuer: "TestIssuer",
            audience: "TestAudience",
            claims: claims,
            expires: DateTime.UtcNow.AddHours(1),
            signingCredentials: credentials);

        return new JwtSecurityTokenHandler().WriteToken(token);
    }
}
```

---

## Test Organization

### TEST-11: Organize Tests by Feature

```
tests/
├── Domain.Tests/
│   ├── Entities/
│   │   ├── OrderTests.cs
│   │   └── CustomerTests.cs
│   └── ValueObjects/
│       ├── MoneyTests.cs
│       └── EmailTests.cs
│
├── Application.Tests/
│   ├── Orders/
│   │   ├── Commands/
│   │   │   ├── CreateOrderCommandHandlerTests.cs
│   │   │   └── CancelOrderCommandHandlerTests.cs
│   │   └── Queries/
│   │       └── GetOrderQueryHandlerTests.cs
│   └── Customers/
│       └── ...
│
├── Infrastructure.Tests/
│   ├── Repositories/
│   │   └── OrderRepositoryTests.cs
│   └── Services/
│       └── EmailServiceTests.cs
│
└── WebApi.Tests/
    ├── Orders/
    │   └── OrdersApiTests.cs
    └── Customers/
        └── CustomersApiTests.cs
```

### TEST-12: Use Nested Classes for Test Organization

```csharp
public class OrderTests
{
    public class CreateMethod
    {
        [Fact]
        public void WithValidData_CreatesOrder()
        {
            var order = Order.Create(
                new CustomerId(Guid.NewGuid()),
                [new OrderItemDto(Guid.NewGuid(), 1, 10.00m)]);

            order.Should().NotBeNull();
            order.Status.Should().Be(OrderStatus.Pending);
        }

        [Fact]
        public void WithEmptyItems_ThrowsArgumentException()
        {
            var act = () => Order.Create(new CustomerId(Guid.NewGuid()), []);

            act.Should().Throw<ArgumentException>();
        }
    }

    public class CancelMethod
    {
        [Fact]
        public void WhenPending_ChangesStatusToCancelled()
        {
            var order = CreatePendingOrder();

            var result = order.Cancel("Customer request");

            result.IsSuccess.Should().BeTrue();
            order.Status.Should().Be(OrderStatus.Cancelled);
        }

        [Fact]
        public void WhenShipped_ReturnsFailure()
        {
            var order = CreateShippedOrder();

            var result = order.Cancel("Customer request");

            result.IsFailure.Should().BeTrue();
            result.Error.Should().Be(OrderErrors.CannotCancelShippedOrder);
        }
    }

    public class AddItemMethod
    {
        [Fact]
        public void WithValidItem_AddsToItems()
        {
            // ...
        }
    }

    private static Order CreatePendingOrder() => // ...
    private static Order CreateShippedOrder() => // ...
}
```

---

## Mocking and Fakes

### TEST-13: Use Mocks for External Dependencies

```csharp
public class OrderServiceTests
{
    private readonly Mock<IOrderRepository> _repositoryMock;
    private readonly Mock<IEmailService> _emailServiceMock;
    private readonly Mock<ILogger<OrderService>> _loggerMock;
    private readonly OrderService _sut;

    public OrderServiceTests()
    {
        _repositoryMock = new Mock<IOrderRepository>();
        _emailServiceMock = new Mock<IEmailService>();
        _loggerMock = new Mock<ILogger<OrderService>>();

        _sut = new OrderService(
            _repositoryMock.Object,
            _emailServiceMock.Object,
            _loggerMock.Object);
    }

    [Fact]
    public async Task CreateOrder_SendsConfirmationEmail()
    {
        // Arrange
        var request = CreateValidRequest();
        _repositoryMock
            .Setup(r => r.AddAsync(It.IsAny<Order>(), It.IsAny<CancellationToken>()))
            .Returns(Task.CompletedTask);

        // Act
        await _sut.CreateOrderAsync(request, CancellationToken.None);

        // Assert
        _emailServiceMock.Verify(
            e => e.SendOrderConfirmationAsync(
                It.Is<Order>(o => o.CustomerId == new CustomerId(request.CustomerId)),
                It.IsAny<CancellationToken>()),
            Times.Once);
    }
}
```

### TEST-14: Use NSubstitute as Alternative

```csharp
public class OrderServiceNSubstituteTests
{
    private readonly IOrderRepository _repository;
    private readonly IEmailService _emailService;
    private readonly OrderService _sut;

    public OrderServiceNSubstituteTests()
    {
        _repository = Substitute.For<IOrderRepository>();
        _emailService = Substitute.For<IEmailService>();

        _sut = new OrderService(_repository, _emailService, Substitute.For<ILogger<OrderService>>());
    }

    [Fact]
    public async Task CreateOrder_WhenRepositoryFails_ThrowsException()
    {
        // Arrange
        _repository
            .AddAsync(Arg.Any<Order>(), Arg.Any<CancellationToken>())
            .ThrowsAsync(new DbUpdateException());

        // Act & Assert
        var act = () => _sut.CreateOrderAsync(CreateValidRequest(), CancellationToken.None);
        await act.Should().ThrowAsync<DbUpdateException>();
    }

    [Fact]
    public async Task CreateOrder_PassesCorrectOrderToRepository()
    {
        // Arrange
        var request = CreateValidRequest();
        Order? capturedOrder = null;
        await _repository.AddAsync(
            Arg.Do<Order>(o => capturedOrder = o),
            Arg.Any<CancellationToken>());

        // Act
        await _sut.CreateOrderAsync(request, CancellationToken.None);

        // Assert
        capturedOrder.Should().NotBeNull();
        capturedOrder!.CustomerId.Value.Should().Be(request.CustomerId);
    }
}
```

### TEST-15: Create Fakes for Complex Dependencies

```csharp
// Fake implementation for testing
public class FakeEmailService : IEmailService
{
    public List<(string Recipient, string Subject, string Body)> SentEmails { get; } = [];

    public Task SendAsync(string recipient, string subject, string body, CancellationToken ct)
    {
        SentEmails.Add((recipient, subject, body));
        return Task.CompletedTask;
    }

    public Task SendOrderConfirmationAsync(Order order, CancellationToken ct)
    {
        SentEmails.Add((
            order.Customer.Email,
            $"Order Confirmation: {order.Id}",
            $"Thank you for your order"));
        return Task.CompletedTask;
    }
}

// Usage in tests
[Fact]
public async Task CreateOrder_SendsEmailWithCorrectSubject()
{
    // Arrange
    var fakeEmail = new FakeEmailService();
    var service = new OrderService(_repository.Object, fakeEmail, _logger.Object);

    // Act
    var result = await service.CreateOrderAsync(request, CancellationToken.None);

    // Assert
    fakeEmail.SentEmails.Should().ContainSingle()
        .Which.Subject.Should().Contain("Order Confirmation");
}
```

---

## Test Data

### TEST-16: Use Bogus for Fake Data

```csharp
using Bogus;

public static class TestDataFactory
{
    private static readonly Faker<Customer> CustomerFaker = new Faker<Customer>()
        .RuleFor(c => c.Id, f => new CustomerId(f.Random.Guid()))
        .RuleFor(c => c.Email, f => f.Internet.Email())
        .RuleFor(c => c.FirstName, f => f.Name.FirstName())
        .RuleFor(c => c.LastName, f => f.Name.LastName())
        .RuleFor(c => c.CreatedAt, f => f.Date.Past(2));

    private static readonly Faker<Order> OrderFaker = new Faker<Order>()
        .RuleFor(o => o.Id, f => new OrderId(f.Random.Guid()))
        .RuleFor(o => o.Status, f => f.PickRandom<OrderStatus>())
        .RuleFor(o => o.CreatedAt, f => f.Date.Past(1));

    public static Customer CreateCustomer() => CustomerFaker.Generate();
    public static List<Customer> CreateCustomers(int count) => CustomerFaker.Generate(count);

    public static Order CreateOrder(CustomerId? customerId = null)
    {
        var order = OrderFaker.Generate();
        if (customerId.HasValue)
            order.CustomerId = customerId.Value;
        return order;
    }
}

// Usage
[Fact]
public async Task GetCustomerOrders_ReturnsAllOrders()
{
    var customer = TestDataFactory.CreateCustomer();
    var orders = Enumerable.Range(0, 5)
        .Select(_ => TestDataFactory.CreateOrder(customer.Id))
        .ToList();

    // ... test logic
}
```

### TEST-17: Use AutoFixture for Auto-Generated Data

```csharp
public class CustomerServiceTests
{
    private readonly IFixture _fixture;

    public CustomerServiceTests()
    {
        _fixture = new Fixture()
            .Customize(new AutoMoqCustomization());

        // Customize specific types
        _fixture.Register(() => new CustomerId(Guid.NewGuid()));
        _fixture.Register(() => Email.Create(_fixture.Create<string>() + "@example.com").Value);
    }

    [Theory, AutoData]
    public async Task GetCustomer_ReturnsCustomer(Guid customerId)
    {
        var customer = _fixture.Create<Customer>();
        // ...
    }
}
```

---

## Code Coverage

### TEST-18: Configure Code Coverage

```xml
<!-- In test project .csproj -->
<PropertyGroup>
  <CollectCoverage>true</CollectCoverage>
  <CoverletOutputFormat>cobertura</CoverletOutputFormat>
  <ExcludeByFile>**/Migrations/**</ExcludeByFile>
  <Exclude>[*]*.Program,[*]*.Startup</Exclude>
</PropertyGroup>
```

```bash
# Run with coverage
dotnet test --collect:"XPlat Code Coverage"

# Generate report
reportgenerator -reports:**/coverage.cobertura.xml -targetdir:coveragereport
```

### TEST-19: Coverage Guidelines

| Category | Target Coverage | Notes |
|----------|----------------|-------|
| Domain Layer | 90%+ | Business logic is critical |
| Application Layer | 80%+ | Command/Query handlers |
| Infrastructure | 70%+ | Focus on repository logic |
| Controllers | 60%+ | Thin controllers need less |

**Focus on:**
- Branch coverage over line coverage
- Critical paths and error handling
- Domain invariants and business rules

**Don't obsess over:**
- 100% coverage (diminishing returns)
- Trivial code (getters/setters, DTOs)
- Generated code (migrations, scaffolding)
