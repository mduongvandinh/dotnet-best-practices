# Database Guidelines

> **Impact Level: MEDIUM-HIGH**
>
> Proper database design and access patterns are critical for performance and data integrity.

## Table of Contents
- [Entity Framework Core 9](#entity-framework-core-9)
- [Entity Configuration](#entity-configuration)
- [Query Optimization](#query-optimization)
- [Migrations](#migrations)
- [Repository Pattern](#repository-pattern)
- [Data Patterns](#data-patterns)

---

## Entity Framework Core 9

### DB-01: Configure DbContext Properly

```csharp
public class ApplicationDbContext(DbContextOptions<ApplicationDbContext> options)
    : DbContext(options)
{
    public DbSet<Order> Orders => Set<Order>();
    public DbSet<Customer> Customers => Set<Customer>();
    public DbSet<Product> Products => Set<Product>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Apply all configurations from assembly
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(ApplicationDbContext).Assembly);

        // Global query filters
        modelBuilder.Entity<Order>().HasQueryFilter(o => !o.IsDeleted);
        modelBuilder.Entity<Customer>().HasQueryFilter(c => !c.IsDeleted);
    }

    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        // Enable sensitive data logging only in development
        #if DEBUG
        optionsBuilder.EnableSensitiveDataLogging();
        optionsBuilder.EnableDetailedErrors();
        #endif
    }

    public override async Task<int> SaveChangesAsync(CancellationToken ct = default)
    {
        // Automatic audit fields
        foreach (var entry in ChangeTracker.Entries<IAuditable>())
        {
            switch (entry.State)
            {
                case EntityState.Added:
                    entry.Entity.CreatedAt = DateTime.UtcNow;
                    break;
                case EntityState.Modified:
                    entry.Entity.UpdatedAt = DateTime.UtcNow;
                    break;
            }
        }

        return await base.SaveChangesAsync(ct);
    }
}
```

### DB-02: Register DbContext with Proper Lifetime

```csharp
// Program.cs
builder.Services.AddDbContext<ApplicationDbContext>(options =>
{
    options.UseNpgsql(
        builder.Configuration.GetConnectionString("Default"),
        npgsqlOptions =>
        {
            npgsqlOptions.EnableRetryOnFailure(
                maxRetryCount: 3,
                maxRetryDelay: TimeSpan.FromSeconds(5),
                errorCodesToAdd: null);

            npgsqlOptions.CommandTimeout(30);

            npgsqlOptions.MigrationsHistoryTable("__EFMigrationsHistory", "public");
        });

    // Enable query splitting for complex queries
    options.UseQueryTrackingBehavior(QueryTrackingBehavior.NoTrackingWithIdentityResolution);
});

// For high-performance scenarios, use pooling
builder.Services.AddDbContextPool<ApplicationDbContext>(options =>
{
    options.UseNpgsql(builder.Configuration.GetConnectionString("Default"));
}, poolSize: 128);
```

---

## Entity Configuration

### DB-03: Use Fluent API for Configuration

```csharp
public class OrderConfiguration : IEntityTypeConfiguration<Order>
{
    public void Configure(EntityTypeBuilder<Order> builder)
    {
        // Table name
        builder.ToTable("orders");

        // Primary key with strongly-typed ID
        builder.HasKey(o => o.Id);
        builder.Property(o => o.Id)
            .HasConversion(
                id => id.Value,
                value => new OrderId(value))
            .HasColumnName("id");

        // Value object mapping
        builder.OwnsOne(o => o.TotalAmount, money =>
        {
            money.Property(m => m.Amount)
                .HasColumnName("total_amount")
                .HasPrecision(18, 2);

            money.Property(m => m.Currency)
                .HasColumnName("currency")
                .HasMaxLength(3)
                .HasConversion<string>();
        });

        // Enum conversion
        builder.Property(o => o.Status)
            .HasConversion<string>()
            .HasMaxLength(50)
            .HasColumnName("status");

        // Required fields
        builder.Property(o => o.CustomerId)
            .IsRequired()
            .HasConversion(
                id => id.Value,
                value => new CustomerId(value));

        // Relationships
        builder.HasOne<Customer>()
            .WithMany()
            .HasForeignKey(o => o.CustomerId)
            .OnDelete(DeleteBehavior.Restrict);

        builder.HasMany(o => o.Items)
            .WithOne()
            .HasForeignKey("OrderId")
            .OnDelete(DeleteBehavior.Cascade);

        // Indexes
        builder.HasIndex(o => o.CustomerId).HasDatabaseName("ix_orders_customer_id");
        builder.HasIndex(o => o.Status).HasDatabaseName("ix_orders_status");
        builder.HasIndex(o => o.CreatedAt).HasDatabaseName("ix_orders_created_at");

        // Composite index
        builder.HasIndex(o => new { o.CustomerId, o.Status })
            .HasDatabaseName("ix_orders_customer_status");

        // Audit columns
        builder.Property(o => o.CreatedAt)
            .HasColumnName("created_at")
            .HasDefaultValueSql("CURRENT_TIMESTAMP");

        builder.Property(o => o.UpdatedAt)
            .HasColumnName("updated_at");

        // Soft delete
        builder.Property(o => o.IsDeleted)
            .HasColumnName("is_deleted")
            .HasDefaultValue(false);

        // Concurrency token
        builder.Property(o => o.Version)
            .HasColumnName("version")
            .IsRowVersion();
    }
}
```

### DB-04: Configure Value Objects

```csharp
public class CustomerConfiguration : IEntityTypeConfiguration<Customer>
{
    public void Configure(EntityTypeBuilder<Customer> builder)
    {
        builder.ToTable("customers");

        // Complex type for Email value object (EF Core 8+)
        builder.ComplexProperty(c => c.Email, email =>
        {
            email.Property(e => e.Value)
                .HasColumnName("email")
                .HasMaxLength(256)
                .IsRequired();
        });

        // Owned type for Address value object
        builder.OwnsOne(c => c.Address, address =>
        {
            address.Property(a => a.Street)
                .HasColumnName("street")
                .HasMaxLength(200);

            address.Property(a => a.City)
                .HasColumnName("city")
                .HasMaxLength(100);

            address.Property(a => a.PostalCode)
                .HasColumnName("postal_code")
                .HasMaxLength(20);

            address.Property(a => a.Country)
                .HasColumnName("country")
                .HasMaxLength(2);  // ISO code
        });

        // Collection of owned types
        builder.OwnsMany(c => c.PhoneNumbers, phone =>
        {
            phone.ToTable("customer_phone_numbers");

            phone.Property(p => p.Number)
                .HasColumnName("number")
                .HasMaxLength(20);

            phone.Property(p => p.Type)
                .HasColumnName("type")
                .HasConversion<string>();
        });
    }
}
```

### DB-05: Use JSON Columns for Flexible Data

```csharp
public class ProductConfiguration : IEntityTypeConfiguration<Product>
{
    public void Configure(EntityTypeBuilder<Product> builder)
    {
        builder.ToTable("products");

        // JSON column for attributes (EF Core 7+)
        builder.OwnsOne(p => p.Attributes, attributes =>
        {
            attributes.ToJson("attributes");

            attributes.Property(a => a.Color).HasMaxLength(50);
            attributes.Property(a => a.Size).HasMaxLength(20);
            attributes.Property(a => a.Weight);

            // Nested JSON
            attributes.OwnsMany(a => a.Tags);
        });

        // JSON column for metadata
        builder.Property(p => p.Metadata)
            .HasColumnType("jsonb")
            .HasConversion(
                v => JsonSerializer.Serialize(v, JsonSerializerOptions.Default),
                v => JsonSerializer.Deserialize<Dictionary<string, object>>(v, JsonSerializerOptions.Default)!);
    }
}
```

---

## Query Optimization

### DB-06: Use Projections Instead of Loading Full Entities

```csharp
// GOOD: Project to DTO
public async Task<List<OrderSummaryDto>> GetOrderSummariesAsync(
    Guid customerId,
    CancellationToken ct)
{
    return await _context.Orders
        .Where(o => o.CustomerId == new CustomerId(customerId))
        .Select(o => new OrderSummaryDto(
            o.Id.Value,
            o.Status,
            o.TotalAmount.Amount,
            o.CreatedAt,
            o.Items.Count))
        .ToListAsync(ct);
}

// BAD: Loading full entities then mapping
public async Task<List<OrderSummaryDto>> GetOrderSummariesBadAsync(
    Guid customerId,
    CancellationToken ct)
{
    var orders = await _context.Orders
        .Include(o => o.Items)  // Loads all data
        .Where(o => o.CustomerId == new CustomerId(customerId))
        .ToListAsync(ct);

    return orders.Select(o => new OrderSummaryDto(...)).ToList();  // Maps in memory
}
```

### DB-07: Use Split Queries for Multiple Includes

```csharp
// GOOD: Split query prevents cartesian explosion
public async Task<Order?> GetOrderWithDetailsAsync(Guid orderId, CancellationToken ct)
{
    return await _context.Orders
        .Include(o => o.Items)
            .ThenInclude(i => i.Product)
        .Include(o => o.Customer)
        .AsSplitQuery()  // Generates separate queries
        .FirstOrDefaultAsync(o => o.Id == new OrderId(orderId), ct);
}

// Single query (default) - can cause cartesian explosion with many-to-many
// Results in: Orders x Items x Products rows
```

### DB-08: Use Compiled Queries for Hot Paths

```csharp
public class OrderRepository(ApplicationDbContext context) : IOrderRepository
{
    // Compiled query - parsed and cached once
    private static readonly Func<ApplicationDbContext, OrderId, Task<Order?>> GetByIdCompiled =
        EF.CompileAsyncQuery((ApplicationDbContext ctx, OrderId id) =>
            ctx.Orders
                .Include(o => o.Items)
                .FirstOrDefault(o => o.Id == id));

    private static readonly Func<ApplicationDbContext, CustomerId, IAsyncEnumerable<Order>> GetByCustomerCompiled =
        EF.CompileAsyncQuery((ApplicationDbContext ctx, CustomerId customerId) =>
            ctx.Orders.Where(o => o.CustomerId == customerId));

    public Task<Order?> GetByIdAsync(OrderId id, CancellationToken ct)
        => GetByIdCompiled(context, id);

    public IAsyncEnumerable<Order> GetByCustomerAsync(CustomerId customerId)
        => GetByCustomerCompiled(context, customerId);
}
```

### DB-09: Avoid N+1 Query Problems

```csharp
// BAD: N+1 queries
public async Task<List<CustomerDto>> GetCustomersWithOrderCountBadAsync(CancellationToken ct)
{
    var customers = await _context.Customers.ToListAsync(ct);

    return customers.Select(c => new CustomerDto
    {
        Id = c.Id,
        Name = c.Name,
        // This executes a query for EACH customer!
        OrderCount = _context.Orders.Count(o => o.CustomerId == c.Id)
    }).ToList();
}

// GOOD: Single query with projection
public async Task<List<CustomerDto>> GetCustomersWithOrderCountAsync(CancellationToken ct)
{
    return await _context.Customers
        .Select(c => new CustomerDto
        {
            Id = c.Id.Value,
            Name = c.Name,
            OrderCount = c.Orders.Count  // Translated to subquery
        })
        .ToListAsync(ct);
}

// GOOD: Using GroupJoin
public async Task<List<CustomerDto>> GetCustomersWithOrderCountAltAsync(CancellationToken ct)
{
    return await _context.Customers
        .GroupJoin(
            _context.Orders,
            c => c.Id,
            o => o.CustomerId,
            (customer, orders) => new CustomerDto
            {
                Id = customer.Id.Value,
                Name = customer.Name,
                OrderCount = orders.Count()
            })
        .ToListAsync(ct);
}
```

### DB-10: Use Raw SQL When Needed

```csharp
// Complex queries that EF can't optimize well
public async Task<List<SalesReportDto>> GetSalesReportAsync(
    DateTime startDate,
    DateTime endDate,
    CancellationToken ct)
{
    return await _context.Database
        .SqlQuery<SalesReportDto>($"""
            SELECT
                DATE_TRUNC('day', o.created_at) as Date,
                COUNT(*) as OrderCount,
                SUM(o.total_amount) as TotalSales,
                AVG(o.total_amount) as AverageOrderValue
            FROM orders o
            WHERE o.created_at >= {startDate}
              AND o.created_at < {endDate}
              AND o.is_deleted = false
            GROUP BY DATE_TRUNC('day', o.created_at)
            ORDER BY Date
            """)
        .ToListAsync(ct);
}
```

---

## Migrations

### DB-11: Migration Best Practices

```csharp
// Migration naming: YYYYMMDDHHMMSS_DescriptiveName
// Example: 20240115143000_AddCustomerTierColumn

public partial class AddCustomerTierColumn : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        // Add column with default value
        migrationBuilder.AddColumn<string>(
            name: "tier",
            table: "customers",
            type: "varchar(20)",
            maxLength: 20,
            nullable: false,
            defaultValue: "Bronze");

        // Add index
        migrationBuilder.CreateIndex(
            name: "ix_customers_tier",
            table: "customers",
            column: "tier");
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.DropIndex(
            name: "ix_customers_tier",
            table: "customers");

        migrationBuilder.DropColumn(
            name: "tier",
            table: "customers");
    }
}
```

### DB-12: Safe Migrations for Production

```csharp
// GOOD: Add nullable column first, then populate, then make required
public partial class AddOrderNumberSafe : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        // Step 1: Add nullable column
        migrationBuilder.AddColumn<string>(
            name: "order_number",
            table: "orders",
            type: "varchar(20)",
            maxLength: 20,
            nullable: true);

        // Step 2: Populate existing rows (in a separate migration or script)
        migrationBuilder.Sql("""
            UPDATE orders
            SET order_number = 'ORD-' || LPAD(id::text, 10, '0')
            WHERE order_number IS NULL
            """);

        // Step 3: Make non-nullable (in a separate migration after data is populated)
        // migrationBuilder.AlterColumn<string>(
        //     name: "order_number",
        //     table: "orders",
        //     nullable: false);
    }
}

// BAD: Adding non-nullable column without default on large table
public partial class AddOrderNumberUnsafe : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        // This will fail if table has existing rows!
        migrationBuilder.AddColumn<string>(
            name: "order_number",
            table: "orders",
            nullable: false);  // No default value
    }
}
```

### DB-13: Use Transactions for Data Migrations

```csharp
public partial class MigrateCustomerData : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        // Data migration should be wrapped in transaction
        migrationBuilder.Sql("""
            BEGIN;

            -- Create backup
            CREATE TABLE customers_backup AS SELECT * FROM customers;

            -- Migrate data
            UPDATE customers c
            SET full_name = CONCAT(first_name, ' ', last_name)
            FROM customer_profiles cp
            WHERE c.id = cp.customer_id;

            -- Verify migration
            DO $$
            BEGIN
                IF EXISTS (SELECT 1 FROM customers WHERE full_name IS NULL) THEN
                    RAISE EXCEPTION 'Migration verification failed';
                END IF;
            END $$;

            -- Drop backup after verification
            DROP TABLE customers_backup;

            COMMIT;
            """);
    }
}
```

---

## Repository Pattern

### DB-14: Generic Repository Interface

```csharp
public interface IRepository<TEntity, TId>
    where TEntity : Entity<TId>
    where TId : notnull
{
    Task<TEntity?> GetByIdAsync(TId id, CancellationToken ct = default);
    Task<IReadOnlyList<TEntity>> GetAllAsync(CancellationToken ct = default);
    Task AddAsync(TEntity entity, CancellationToken ct = default);
    void Update(TEntity entity);
    void Remove(TEntity entity);
}

// Specific repository with domain-specific methods
public interface IOrderRepository : IRepository<Order, OrderId>
{
    Task<IReadOnlyList<Order>> GetByCustomerAsync(CustomerId customerId, CancellationToken ct = default);
    Task<IReadOnlyList<Order>> GetPendingOrdersAsync(CancellationToken ct = default);
    Task<Order?> GetWithItemsAsync(OrderId id, CancellationToken ct = default);
}
```

### DB-15: Repository Implementation

```csharp
public class OrderRepository(ApplicationDbContext context) : IOrderRepository
{
    public async Task<Order?> GetByIdAsync(OrderId id, CancellationToken ct = default)
    {
        return await context.Orders.FindAsync([id], ct);
    }

    public async Task<Order?> GetWithItemsAsync(OrderId id, CancellationToken ct = default)
    {
        return await context.Orders
            .Include(o => o.Items)
            .FirstOrDefaultAsync(o => o.Id == id, ct);
    }

    public async Task<IReadOnlyList<Order>> GetByCustomerAsync(
        CustomerId customerId,
        CancellationToken ct = default)
    {
        return await context.Orders
            .Where(o => o.CustomerId == customerId)
            .OrderByDescending(o => o.CreatedAt)
            .ToListAsync(ct);
    }

    public async Task<IReadOnlyList<Order>> GetPendingOrdersAsync(CancellationToken ct = default)
    {
        return await context.Orders
            .Where(o => o.Status == OrderStatus.Pending)
            .ToListAsync(ct);
    }

    public async Task<IReadOnlyList<Order>> GetAllAsync(CancellationToken ct = default)
    {
        return await context.Orders.ToListAsync(ct);
    }

    public async Task AddAsync(Order entity, CancellationToken ct = default)
    {
        await context.Orders.AddAsync(entity, ct);
    }

    public void Update(Order entity)
    {
        context.Orders.Update(entity);
    }

    public void Remove(Order entity)
    {
        context.Orders.Remove(entity);
    }
}
```

### DB-16: Unit of Work Pattern

```csharp
public interface IUnitOfWork
{
    IOrderRepository Orders { get; }
    ICustomerRepository Customers { get; }
    IProductRepository Products { get; }

    Task<int> SaveChangesAsync(CancellationToken ct = default);
    Task BeginTransactionAsync(CancellationToken ct = default);
    Task CommitTransactionAsync(CancellationToken ct = default);
    Task RollbackTransactionAsync(CancellationToken ct = default);
}

public class UnitOfWork(
    ApplicationDbContext context,
    IOrderRepository orders,
    ICustomerRepository customers,
    IProductRepository products) : IUnitOfWork
{
    private IDbContextTransaction? _transaction;

    public IOrderRepository Orders => orders;
    public ICustomerRepository Customers => customers;
    public IProductRepository Products => products;

    public async Task<int> SaveChangesAsync(CancellationToken ct = default)
    {
        return await context.SaveChangesAsync(ct);
    }

    public async Task BeginTransactionAsync(CancellationToken ct = default)
    {
        _transaction = await context.Database.BeginTransactionAsync(ct);
    }

    public async Task CommitTransactionAsync(CancellationToken ct = default)
    {
        if (_transaction is null)
            throw new InvalidOperationException("No transaction started");

        await _transaction.CommitAsync(ct);
        await _transaction.DisposeAsync();
        _transaction = null;
    }

    public async Task RollbackTransactionAsync(CancellationToken ct = default)
    {
        if (_transaction is null)
            throw new InvalidOperationException("No transaction started");

        await _transaction.RollbackAsync(ct);
        await _transaction.DisposeAsync();
        _transaction = null;
    }
}
```

---

## Data Patterns

### DB-17: Soft Delete Pattern

```csharp
public interface ISoftDeletable
{
    bool IsDeleted { get; set; }
    DateTime? DeletedAt { get; set; }
    string? DeletedBy { get; set; }
}

// Interceptor for soft delete
public class SoftDeleteInterceptor(ICurrentUserService currentUser)
    : SaveChangesInterceptor
{
    public override ValueTask<InterceptionResult<int>> SavingChangesAsync(
        DbContextEventData eventData,
        InterceptionResult<int> result,
        CancellationToken ct = default)
    {
        var context = eventData.Context;
        if (context is null)
            return base.SavingChangesAsync(eventData, result, ct);

        foreach (var entry in context.ChangeTracker.Entries<ISoftDeletable>())
        {
            if (entry.State == EntityState.Deleted)
            {
                entry.State = EntityState.Modified;
                entry.Entity.IsDeleted = true;
                entry.Entity.DeletedAt = DateTime.UtcNow;
                entry.Entity.DeletedBy = currentUser.UserId?.ToString();
            }
        }

        return base.SavingChangesAsync(eventData, result, ct);
    }
}

// Global query filter
modelBuilder.Entity<Order>().HasQueryFilter(o => !o.IsDeleted);

// Bypass filter when needed
var allOrders = await context.Orders
    .IgnoreQueryFilters()
    .ToListAsync(ct);
```

### DB-18: Audit Trail Pattern

```csharp
public interface IAuditable
{
    DateTime CreatedAt { get; set; }
    string? CreatedBy { get; set; }
    DateTime? UpdatedAt { get; set; }
    string? UpdatedBy { get; set; }
}

public class AuditInterceptor(ICurrentUserService currentUser, TimeProvider timeProvider)
    : SaveChangesInterceptor
{
    public override ValueTask<InterceptionResult<int>> SavingChangesAsync(
        DbContextEventData eventData,
        InterceptionResult<int> result,
        CancellationToken ct = default)
    {
        var context = eventData.Context;
        if (context is null)
            return base.SavingChangesAsync(eventData, result, ct);

        var now = timeProvider.GetUtcNow().UtcDateTime;
        var userId = currentUser.UserId?.ToString();

        foreach (var entry in context.ChangeTracker.Entries<IAuditable>())
        {
            switch (entry.State)
            {
                case EntityState.Added:
                    entry.Entity.CreatedAt = now;
                    entry.Entity.CreatedBy = userId;
                    break;

                case EntityState.Modified:
                    entry.Entity.UpdatedAt = now;
                    entry.Entity.UpdatedBy = userId;
                    break;
            }
        }

        return base.SavingChangesAsync(eventData, result, ct);
    }
}
```

### DB-19: Optimistic Concurrency

```csharp
public class Order : IAuditable
{
    public OrderId Id { get; private set; }

    // Concurrency token
    [Timestamp]
    public byte[] Version { get; private set; } = null!;

    // Or use a simple version number
    // public int Version { get; private set; }
}

// Configuration
builder.Property(o => o.Version)
    .IsRowVersion();

// Handling concurrency conflicts
public async Task UpdateOrderAsync(Order order, CancellationToken ct)
{
    try
    {
        context.Orders.Update(order);
        await context.SaveChangesAsync(ct);
    }
    catch (DbUpdateConcurrencyException ex)
    {
        var entry = ex.Entries.Single();
        var databaseValues = await entry.GetDatabaseValuesAsync(ct);

        if (databaseValues is null)
        {
            throw new OrderNotFoundException(order.Id);
        }

        // Option 1: Client wins - force overwrite
        entry.OriginalValues.SetValues(databaseValues);
        await context.SaveChangesAsync(ct);

        // Option 2: Database wins - discard client changes
        // entry.CurrentValues.SetValues(databaseValues);

        // Option 3: Merge - custom merge logic
        // var currentValues = entry.CurrentValues;
        // var proposedValues = entry.CurrentValues;
        // MergeValues(currentValues, databaseValues, proposedValues);
    }
}
```

### DB-20: Multi-Tenancy

```csharp
public interface ITenant
{
    Guid TenantId { get; set; }
}

// Tenant provider
public interface ITenantProvider
{
    Guid GetCurrentTenantId();
}

// Apply tenant filter
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    // Apply to all entities implementing ITenant
    foreach (var entityType in modelBuilder.Model.GetEntityTypes())
    {
        if (typeof(ITenant).IsAssignableFrom(entityType.ClrType))
        {
            var parameter = Expression.Parameter(entityType.ClrType, "e");
            var tenantProperty = Expression.Property(parameter, nameof(ITenant.TenantId));
            var tenantId = Expression.Constant(_tenantProvider.GetCurrentTenantId());
            var filter = Expression.Lambda(Expression.Equal(tenantProperty, tenantId), parameter);

            modelBuilder.Entity(entityType.ClrType).HasQueryFilter(filter);
        }
    }
}

// Interceptor to set tenant on insert
public class TenantInterceptor(ITenantProvider tenantProvider) : SaveChangesInterceptor
{
    public override ValueTask<InterceptionResult<int>> SavingChangesAsync(
        DbContextEventData eventData,
        InterceptionResult<int> result,
        CancellationToken ct = default)
    {
        var context = eventData.Context;
        if (context is null)
            return base.SavingChangesAsync(eventData, result, ct);

        foreach (var entry in context.ChangeTracker.Entries<ITenant>())
        {
            if (entry.State == EntityState.Added)
            {
                entry.Entity.TenantId = tenantProvider.GetCurrentTenantId();
            }
        }

        return base.SavingChangesAsync(eventData, result, ct);
    }
}
```
