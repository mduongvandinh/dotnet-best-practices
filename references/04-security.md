# Security Guidelines

> **Impact Level: CRITICAL**
>
> Security vulnerabilities can lead to data breaches, financial loss, and regulatory penalties.

## Table of Contents
- [OWASP Top 10 Mitigations](#owasp-top-10-mitigations)
- [Authentication](#authentication)
- [Authorization](#authorization)
- [Input Validation](#input-validation)
- [Data Protection](#data-protection)
- [GDPR Compliance](#gdpr-compliance)
- [Secrets Management](#secrets-management)

---

## OWASP Top 10 Mitigations

### SEC-01: Injection Prevention (A03:2021)

```csharp
// GOOD: Parameterized queries with EF Core
public async Task<Customer?> GetCustomerByEmailAsync(string email, CancellationToken ct)
{
    return await _context.Customers
        .Where(c => c.Email == email)  // EF Core parameterizes automatically
        .FirstOrDefaultAsync(ct);
}

// GOOD: Raw SQL with parameters
var customers = await _context.Customers
    .FromSqlInterpolated($"SELECT * FROM Customers WHERE Email = {email}")
    .ToListAsync(ct);

// GOOD: Dapper with parameters
var customer = await connection.QueryFirstOrDefaultAsync<Customer>(
    "SELECT * FROM Customers WHERE Email = @Email",
    new { Email = email });

// BAD: String concatenation (SQL Injection!)
var query = $"SELECT * FROM Customers WHERE Email = '{email}'";  // NEVER!

// BAD: String interpolation in raw SQL
var customers = await _context.Customers
    .FromSqlRaw($"SELECT * FROM Customers WHERE Email = '{email}'")  // VULNERABLE!
    .ToListAsync();
```

### SEC-02: Broken Authentication Prevention (A07:2021)

```csharp
// Use ASP.NET Core Identity with secure defaults
builder.Services.AddIdentity<ApplicationUser, IdentityRole>(options =>
{
    // Password requirements
    options.Password.RequiredLength = 12;
    options.Password.RequireDigit = true;
    options.Password.RequireLowercase = true;
    options.Password.RequireUppercase = true;
    options.Password.RequireNonAlphanumeric = true;
    options.Password.RequiredUniqueChars = 4;

    // Lockout settings
    options.Lockout.DefaultLockoutTimeSpan = TimeSpan.FromMinutes(15);
    options.Lockout.MaxFailedAccessAttempts = 5;
    options.Lockout.AllowedForNewUsers = true;

    // User settings
    options.User.RequireUniqueEmail = true;

    // Sign-in settings
    options.SignIn.RequireConfirmedEmail = true;
})
.AddEntityFrameworkStores<ApplicationDbContext>()
.AddDefaultTokenProviders();

// Configure cookie security
builder.Services.ConfigureApplicationCookie(options =>
{
    options.Cookie.HttpOnly = true;
    options.Cookie.SecurePolicy = CookieSecurePolicy.Always;
    options.Cookie.SameSite = SameSiteMode.Strict;
    options.ExpireTimeSpan = TimeSpan.FromHours(1);
    options.SlidingExpiration = true;
});
```

### SEC-03: Broken Access Control Prevention (A01:2021)

```csharp
// GOOD: Authorize at controller level
[ApiController]
[Route("api/v1/[controller]")]
[Authorize]  // Require authentication for all endpoints
public class OrdersController : ControllerBase
{
    // GOOD: Resource-based authorization
    [HttpGet("{id:guid}")]
    public async Task<IActionResult> GetOrder(Guid id, CancellationToken ct)
    {
        var order = await _mediator.Send(new GetOrderQuery(id), ct);

        if (order is null)
            return NotFound();

        // Check if user owns this order
        var userId = User.FindFirstValue(ClaimTypes.NameIdentifier);
        if (order.CustomerId.ToString() != userId && !User.IsInRole("Admin"))
            return Forbid();

        return Ok(order);
    }

    // GOOD: Role-based authorization
    [HttpDelete("{id:guid}")]
    [Authorize(Roles = "Admin")]
    public async Task<IActionResult> DeleteOrder(Guid id, CancellationToken ct)
    {
        // Only admins can delete
    }

    // GOOD: Policy-based authorization
    [HttpPost("{id:guid}/approve")]
    [Authorize(Policy = "CanApproveOrders")]
    public async Task<IActionResult> ApproveOrder(Guid id, CancellationToken ct)
    {
        // Only users with approval permission
    }
}

// Configure policies
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("CanApproveOrders", policy =>
        policy.RequireClaim("permission", "orders:approve"));

    options.AddPolicy("AdminOnly", policy =>
        policy.RequireRole("Admin"));

    options.AddPolicy("OwnerOrAdmin", policy =>
        policy.Requirements.Add(new OwnerOrAdminRequirement()));
});
```

### SEC-04: XSS Prevention (A03:2021)

```csharp
// ASP.NET Core automatically encodes output in Razor views
// But be careful with raw HTML

// GOOD: Automatic encoding in Razor
<p>@Model.UserInput</p>  // Automatically encoded

// BAD: Disabling encoding
<p>@Html.Raw(Model.UserInput)</p>  // XSS vulnerable!

// GOOD: Sanitize if raw HTML is needed
using Ganss.Xss;

public class HtmlSanitizer
{
    private static readonly HtmlSanitizer _sanitizer = new();

    public static string Sanitize(string? html)
    {
        if (string.IsNullOrEmpty(html))
            return string.Empty;

        return _sanitizer.Sanitize(html);
    }
}

// GOOD: Content Security Policy header
app.Use(async (context, next) =>
{
    context.Response.Headers["Content-Security-Policy"] =
        "default-src 'self'; " +
        "script-src 'self' 'nonce-{random}'; " +
        "style-src 'self' 'unsafe-inline'; " +
        "img-src 'self' data: https:; " +
        "font-src 'self'; " +
        "frame-ancestors 'none';";

    await next();
});
```

### SEC-05: Security Misconfiguration Prevention (A05:2021)

```csharp
// GOOD: Environment-specific configuration
if (app.Environment.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
    app.UseSwagger();
    app.UseSwaggerUI();
}
else
{
    // Production: Generic error page
    app.UseExceptionHandler("/error");
    app.UseHsts();
}

// GOOD: Disable unnecessary features
builder.Services.AddControllers(options =>
{
    // Disable automatic model state validation (we handle it explicitly)
    options.SuppressImplicitRequiredAttributeForNonNullableReferenceTypes = true;
});

// GOOD: Remove server header
builder.WebHost.ConfigureKestrel(options =>
{
    options.AddServerHeader = false;
});

// GOOD: Secure JSON serialization
builder.Services.AddControllers()
    .AddJsonOptions(options =>
    {
        options.JsonSerializerOptions.PropertyNamingPolicy = JsonNamingPolicy.CamelCase;
        // Don't include null values
        options.JsonSerializerOptions.DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull;
    });
```

---

## Authentication

### SEC-06: JWT Authentication

```csharp
// Configure JWT authentication
builder.Services.AddAuthentication(options =>
{
    options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
})
.AddJwtBearer(options =>
{
    options.TokenValidationParameters = new TokenValidationParameters
    {
        ValidateIssuer = true,
        ValidIssuer = builder.Configuration["Jwt:Issuer"],

        ValidateAudience = true,
        ValidAudience = builder.Configuration["Jwt:Audience"],

        ValidateIssuerSigningKey = true,
        IssuerSigningKey = new SymmetricSecurityKey(
            Encoding.UTF8.GetBytes(builder.Configuration["Jwt:Key"]!)),

        ValidateLifetime = true,
        ClockSkew = TimeSpan.Zero,  // No tolerance for expiration

        RequireExpirationTime = true,
        RequireSignedTokens = true
    };

    options.Events = new JwtBearerEvents
    {
        OnAuthenticationFailed = context =>
        {
            if (context.Exception is SecurityTokenExpiredException)
            {
                context.Response.Headers["Token-Expired"] = "true";
            }
            return Task.CompletedTask;
        }
    };
});

// Token generation service
public class TokenService(IConfiguration config) : ITokenService
{
    public string GenerateToken(User user)
    {
        var claims = new List<Claim>
        {
            new(ClaimTypes.NameIdentifier, user.Id.ToString()),
            new(ClaimTypes.Email, user.Email),
            new(ClaimTypes.Name, user.Name),
            new("tenant_id", user.TenantId.ToString())
        };

        foreach (var role in user.Roles)
        {
            claims.Add(new Claim(ClaimTypes.Role, role));
        }

        var key = new SymmetricSecurityKey(
            Encoding.UTF8.GetBytes(config["Jwt:Key"]!));
        var credentials = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);

        var token = new JwtSecurityToken(
            issuer: config["Jwt:Issuer"],
            audience: config["Jwt:Audience"],
            claims: claims,
            expires: DateTime.UtcNow.AddMinutes(15),  // Short-lived access token
            signingCredentials: credentials);

        return new JwtSecurityTokenHandler().WriteToken(token);
    }
}
```

### SEC-07: Refresh Token Implementation

```csharp
public class AuthService(
    ApplicationDbContext context,
    ITokenService tokenService,
    IPasswordHasher<User> passwordHasher)
{
    public async Task<AuthResult> LoginAsync(LoginRequest request, CancellationToken ct)
    {
        var user = await context.Users
            .Include(u => u.Roles)
            .FirstOrDefaultAsync(u => u.Email == request.Email, ct);

        if (user is null)
            return AuthResult.Failure("Invalid credentials");  // Don't reveal which field

        var result = passwordHasher.VerifyHashedPassword(
            user, user.PasswordHash, request.Password);

        if (result == PasswordVerificationResult.Failed)
        {
            await RecordFailedLoginAsync(user, ct);
            return AuthResult.Failure("Invalid credentials");
        }

        // Generate tokens
        var accessToken = tokenService.GenerateToken(user);
        var refreshToken = GenerateRefreshToken();

        // Store refresh token
        user.RefreshTokens.Add(new RefreshToken
        {
            Token = refreshToken,
            ExpiresAt = DateTime.UtcNow.AddDays(7),
            CreatedAt = DateTime.UtcNow,
            CreatedByIp = GetClientIp()
        });

        // Remove old refresh tokens
        user.RefreshTokens.RemoveAll(t => t.ExpiresAt < DateTime.UtcNow);

        await context.SaveChangesAsync(ct);

        return AuthResult.Success(accessToken, refreshToken);
    }

    public async Task<AuthResult> RefreshTokenAsync(string refreshToken, CancellationToken ct)
    {
        var user = await context.Users
            .Include(u => u.RefreshTokens)
            .FirstOrDefaultAsync(u => u.RefreshTokens.Any(t => t.Token == refreshToken), ct);

        if (user is null)
            return AuthResult.Failure("Invalid refresh token");

        var token = user.RefreshTokens.Single(t => t.Token == refreshToken);

        if (token.IsRevoked || token.ExpiresAt < DateTime.UtcNow)
            return AuthResult.Failure("Refresh token expired");

        // Rotate refresh token
        token.RevokedAt = DateTime.UtcNow;
        token.ReplacedByToken = GenerateRefreshToken();

        var newRefreshToken = new RefreshToken
        {
            Token = token.ReplacedByToken,
            ExpiresAt = DateTime.UtcNow.AddDays(7),
            CreatedAt = DateTime.UtcNow
        };

        user.RefreshTokens.Add(newRefreshToken);
        await context.SaveChangesAsync(ct);

        var accessToken = tokenService.GenerateToken(user);
        return AuthResult.Success(accessToken, newRefreshToken.Token);
    }

    private static string GenerateRefreshToken()
    {
        var randomBytes = new byte[64];
        using var rng = RandomNumberGenerator.Create();
        rng.GetBytes(randomBytes);
        return Convert.ToBase64String(randomBytes);
    }
}
```

---

## Authorization

### SEC-08: Policy-Based Authorization

```csharp
// Define policies
builder.Services.AddAuthorization(options =>
{
    // Simple role-based
    options.AddPolicy("AdminOnly", policy =>
        policy.RequireRole("Admin"));

    // Claim-based
    options.AddPolicy("PremiumUser", policy =>
        policy.RequireClaim("subscription", "premium", "enterprise"));

    // Custom requirement
    options.AddPolicy("MinimumAge", policy =>
        policy.Requirements.Add(new MinimumAgeRequirement(18)));

    // Combined requirements
    options.AddPolicy("SeniorEditor", policy =>
        policy.RequireRole("Editor")
              .RequireClaim("experience_years")
              .AddRequirements(new MinimumExperienceRequirement(5)));
});

// Custom authorization handler
public class MinimumAgeRequirement(int minimumAge) : IAuthorizationRequirement
{
    public int MinimumAge { get; } = minimumAge;
}

public class MinimumAgeHandler : AuthorizationHandler<MinimumAgeRequirement>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        MinimumAgeRequirement requirement)
    {
        var birthDateClaim = context.User.FindFirst("birth_date");

        if (birthDateClaim is null)
            return Task.CompletedTask;  // Fail silently

        if (DateTime.TryParse(birthDateClaim.Value, out var birthDate))
        {
            var age = DateTime.Today.Year - birthDate.Year;
            if (birthDate > DateTime.Today.AddYears(-age))
                age--;

            if (age >= requirement.MinimumAge)
                context.Succeed(requirement);
        }

        return Task.CompletedTask;
    }
}

// Register handler
builder.Services.AddSingleton<IAuthorizationHandler, MinimumAgeHandler>();
```

### SEC-09: Resource-Based Authorization

```csharp
// Authorization requirement
public class SameUserRequirement : IAuthorizationRequirement { }

public class DocumentOwnerRequirement : IAuthorizationRequirement { }

// Handler for resource-based authorization
public class DocumentAuthorizationHandler :
    AuthorizationHandler<DocumentOwnerRequirement, Document>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        DocumentOwnerRequirement requirement,
        Document document)
    {
        var userId = context.User.FindFirstValue(ClaimTypes.NameIdentifier);

        if (document.OwnerId.ToString() == userId)
        {
            context.Succeed(requirement);
        }
        else if (context.User.IsInRole("Admin"))
        {
            context.Succeed(requirement);
        }

        return Task.CompletedTask;
    }
}

// Usage in controller
[HttpPut("{id:guid}")]
public async Task<IActionResult> UpdateDocument(
    Guid id,
    UpdateDocumentRequest request,
    CancellationToken ct)
{
    var document = await _documentService.GetByIdAsync(id, ct);

    if (document is null)
        return NotFound();

    var authResult = await _authorizationService.AuthorizeAsync(
        User,
        document,
        new DocumentOwnerRequirement());

    if (!authResult.Succeeded)
        return Forbid();

    await _documentService.UpdateAsync(document, request, ct);
    return NoContent();
}
```

---

## Input Validation

### SEC-10: Validate All Input

```csharp
// Use FluentValidation for complex validation
public class CreateOrderRequestValidator : AbstractValidator<CreateOrderRequest>
{
    public CreateOrderRequestValidator()
    {
        RuleFor(x => x.CustomerId)
            .NotEmpty()
            .WithMessage("Customer ID is required");

        RuleFor(x => x.Items)
            .NotEmpty()
            .WithMessage("At least one item is required")
            .Must(items => items.Count <= 100)
            .WithMessage("Maximum 100 items per order");

        RuleForEach(x => x.Items).ChildRules(item =>
        {
            item.RuleFor(x => x.ProductId)
                .NotEmpty();

            item.RuleFor(x => x.Quantity)
                .InclusiveBetween(1, 1000)
                .WithMessage("Quantity must be between 1 and 1000");

            item.RuleFor(x => x.UnitPrice)
                .GreaterThan(0)
                .LessThan(1_000_000);
        });

        RuleFor(x => x.ShippingAddress)
            .SetValidator(new AddressValidator()!)
            .When(x => x.ShippingAddress is not null);

        RuleFor(x => x.Notes)
            .MaximumLength(1000)
            .When(x => x.Notes is not null);
    }
}

// Data annotation validation
public record CreateUserRequest(
    [Required]
    [EmailAddress]
    [MaxLength(256)]
    string Email,

    [Required]
    [MinLength(8)]
    [MaxLength(100)]
    [RegularExpression(@"^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[^\da-zA-Z]).{8,}$",
        ErrorMessage = "Password must contain uppercase, lowercase, digit, and special character")]
    string Password,

    [Required]
    [MaxLength(100)]
    string FirstName,

    [Required]
    [MaxLength(100)]
    string LastName,

    [Phone]
    string? PhoneNumber);
```

### SEC-11: Sanitize File Uploads

```csharp
public class FileUploadService(IConfiguration config)
{
    private static readonly HashSet<string> AllowedExtensions = [".jpg", ".jpeg", ".png", ".pdf"];
    private static readonly HashSet<string> AllowedMimeTypes =
    [
        "image/jpeg",
        "image/png",
        "application/pdf"
    ];

    private const long MaxFileSize = 10 * 1024 * 1024; // 10 MB

    public async Task<Result<string>> UploadFileAsync(
        IFormFile file,
        CancellationToken ct)
    {
        // Validate file size
        if (file.Length == 0)
            return Result<string>.Failure("File is empty");

        if (file.Length > MaxFileSize)
            return Result<string>.Failure($"File exceeds maximum size of {MaxFileSize / 1024 / 1024} MB");

        // Validate extension
        var extension = Path.GetExtension(file.FileName).ToLowerInvariant();
        if (!AllowedExtensions.Contains(extension))
            return Result<string>.Failure($"File type {extension} is not allowed");

        // Validate MIME type
        if (!AllowedMimeTypes.Contains(file.ContentType))
            return Result<string>.Failure($"Content type {file.ContentType} is not allowed");

        // Validate file signature (magic bytes)
        if (!await IsValidFileSignatureAsync(file, extension, ct))
            return Result<string>.Failure("File content does not match extension");

        // Generate safe filename
        var safeFileName = $"{Guid.NewGuid()}{extension}";
        var uploadPath = Path.Combine(config["Storage:UploadPath"]!, safeFileName);

        // Ensure directory exists
        Directory.CreateDirectory(Path.GetDirectoryName(uploadPath)!);

        // Save file
        await using var stream = new FileStream(uploadPath, FileMode.Create);
        await file.CopyToAsync(stream, ct);

        return Result<string>.Success(safeFileName);
    }

    private static async Task<bool> IsValidFileSignatureAsync(
        IFormFile file,
        string extension,
        CancellationToken ct)
    {
        var signatures = new Dictionary<string, byte[][]>
        {
            [".jpg"] = [[0xFF, 0xD8, 0xFF]],
            [".jpeg"] = [[0xFF, 0xD8, 0xFF]],
            [".png"] = [[0x89, 0x50, 0x4E, 0x47]],
            [".pdf"] = [[0x25, 0x50, 0x44, 0x46]]
        };

        if (!signatures.TryGetValue(extension, out var validSignatures))
            return false;

        using var reader = new BinaryReader(file.OpenReadStream());
        var headerBytes = reader.ReadBytes(validSignatures.Max(s => s.Length));

        return validSignatures.Any(signature =>
            headerBytes.Take(signature.Length).SequenceEqual(signature));
    }
}
```

---

## Data Protection

### SEC-12: Encrypt Sensitive Data

```csharp
// Configure Data Protection
builder.Services.AddDataProtection()
    .PersistKeysToFileSystem(new DirectoryInfo(@"/var/keys"))
    .ProtectKeysWithCertificate(certificate)
    .SetDefaultKeyLifetime(TimeSpan.FromDays(90))
    .SetApplicationName("MyApplication");

// Data protection service
public class DataProtectionService(IDataProtectionProvider provider)
{
    private readonly IDataProtector _protector = provider.CreateProtector("SensitiveData.v1");

    public string Encrypt(string plainText)
    {
        return _protector.Protect(plainText);
    }

    public string Decrypt(string encryptedText)
    {
        return _protector.Unprotect(encryptedText);
    }

    // Time-limited protection
    public string EncryptWithExpiration(string plainText, TimeSpan lifetime)
    {
        var timeLimitedProtector = _protector.ToTimeLimitedDataProtector();
        return timeLimitedProtector.Protect(plainText, lifetime);
    }
}

// Encrypt PII in database
public class Customer
{
    public Guid Id { get; set; }

    // Stored encrypted
    public string EncryptedSocialSecurityNumber { get; set; } = null!;

    // Computed property for access
    [NotMapped]
    public string SocialSecurityNumber
    {
        get => _dataProtection.Decrypt(EncryptedSocialSecurityNumber);
        set => EncryptedSocialSecurityNumber = _dataProtection.Encrypt(value);
    }
}
```

### SEC-13: Secure Password Hashing

```csharp
// Use ASP.NET Core Identity's password hasher (PBKDF2 by default)
public class UserService(IPasswordHasher<User> passwordHasher)
{
    public async Task<Result> CreateUserAsync(CreateUserRequest request, CancellationToken ct)
    {
        var user = new User
        {
            Email = request.Email,
            PasswordHash = passwordHasher.HashPassword(null!, request.Password)
        };

        // Save user...
    }

    public async Task<bool> VerifyPasswordAsync(User user, string password)
    {
        var result = passwordHasher.VerifyHashedPassword(user, user.PasswordHash, password);

        return result switch
        {
            PasswordVerificationResult.Success => true,
            PasswordVerificationResult.SuccessRehashNeeded => await RehashPasswordAsync(user, password),
            _ => false
        };
    }

    private async Task<bool> RehashPasswordAsync(User user, string password)
    {
        user.PasswordHash = passwordHasher.HashPassword(user, password);
        await _context.SaveChangesAsync();
        return true;
    }
}

// Or use Argon2 for enhanced security
using Konscious.Security.Cryptography;

public class Argon2PasswordHasher
{
    public string HashPassword(string password)
    {
        var salt = RandomNumberGenerator.GetBytes(16);

        using var argon2 = new Argon2id(Encoding.UTF8.GetBytes(password))
        {
            Salt = salt,
            DegreeOfParallelism = 4,
            MemorySize = 65536,
            Iterations = 3
        };

        var hash = argon2.GetBytes(32);
        return $"{Convert.ToBase64String(salt)}:{Convert.ToBase64String(hash)}";
    }
}
```

---

## GDPR Compliance

### SEC-14: Data Subject Rights Implementation

```csharp
public interface IGdprService
{
    Task<PersonalDataExport> ExportPersonalDataAsync(Guid userId, CancellationToken ct);
    Task<Result> DeletePersonalDataAsync(Guid userId, CancellationToken ct);
    Task<Result> AnonymizeDataAsync(Guid userId, CancellationToken ct);
}

public class GdprService(
    ApplicationDbContext context,
    ILogger<GdprService> logger) : IGdprService
{
    // Article 20: Right to data portability
    public async Task<PersonalDataExport> ExportPersonalDataAsync(Guid userId, CancellationToken ct)
    {
        var user = await context.Users
            .Include(u => u.Orders)
            .Include(u => u.Addresses)
            .FirstOrDefaultAsync(u => u.Id == userId, ct);

        if (user is null)
            throw new UserNotFoundException(userId);

        logger.LogInformation(
            "Personal data export requested for user {UserId}",
            userId);

        return new PersonalDataExport
        {
            ExportedAt = DateTime.UtcNow,
            PersonalInfo = new PersonalInfo
            {
                Email = user.Email,
                FirstName = user.FirstName,
                LastName = user.LastName,
                PhoneNumber = user.PhoneNumber,
                CreatedAt = user.CreatedAt
            },
            Orders = user.Orders.Select(o => new OrderExport
            {
                OrderId = o.Id.Value,
                OrderDate = o.CreatedAt,
                TotalAmount = o.TotalAmount.Amount
            }).ToList(),
            Addresses = user.Addresses.Select(a => new AddressExport
            {
                Street = a.Street,
                City = a.City,
                PostalCode = a.PostalCode,
                Country = a.Country
            }).ToList()
        };
    }

    // Article 17: Right to erasure
    public async Task<Result> DeletePersonalDataAsync(Guid userId, CancellationToken ct)
    {
        var user = await context.Users.FindAsync([userId], ct);

        if (user is null)
            return Result.Failure(UserErrors.NotFound);

        // Check for legal retention requirements
        if (await HasLegalRetentionRequirementAsync(user, ct))
        {
            return Result.Failure(GdprErrors.LegalRetentionRequired);
        }

        // Soft delete with scheduled hard delete
        user.DeletionRequestedAt = DateTime.UtcNow;
        user.ScheduledDeletionAt = DateTime.UtcNow.AddDays(30);  // Grace period

        await context.SaveChangesAsync(ct);

        logger.LogInformation(
            "Personal data deletion requested for user {UserId}, scheduled for {DeletionDate}",
            userId,
            user.ScheduledDeletionAt);

        return Result.Success();
    }

    // Alternative: Anonymization instead of deletion
    public async Task<Result> AnonymizeDataAsync(Guid userId, CancellationToken ct)
    {
        var user = await context.Users
            .Include(u => u.Orders)
            .FirstOrDefaultAsync(u => u.Id == userId, ct);

        if (user is null)
            return Result.Failure(UserErrors.NotFound);

        // Anonymize personal data while keeping business data for analytics
        user.Email = $"deleted_{Guid.NewGuid()}@anonymized.local";
        user.FirstName = "DELETED";
        user.LastName = "USER";
        user.PhoneNumber = null;
        user.IsAnonymized = true;
        user.AnonymizedAt = DateTime.UtcNow;

        await context.SaveChangesAsync(ct);

        return Result.Success();
    }

    private async Task<bool> HasLegalRetentionRequirementAsync(User user, CancellationToken ct)
    {
        // Check for orders within tax retention period (typically 7 years)
        var retentionCutoff = DateTime.UtcNow.AddYears(-7);

        return await context.Orders
            .AnyAsync(o => o.CustomerId == new CustomerId(user.Id)
                        && o.CreatedAt > retentionCutoff, ct);
    }
}
```

### SEC-15: Audit Logging for PII Access

```csharp
public class AuditInterceptor(
    ICurrentUserService currentUser,
    IAuditLogService auditLog) : SaveChangesInterceptor
{
    public override async ValueTask<InterceptionResult<int>> SavingChangesAsync(
        DbContextEventData eventData,
        InterceptionResult<int> result,
        CancellationToken ct = default)
    {
        var context = eventData.Context;
        if (context is null)
            return await base.SavingChangesAsync(eventData, result, ct);

        var entries = context.ChangeTracker.Entries()
            .Where(e => e.Entity is IAuditable &&
                       e.State is EntityState.Added or EntityState.Modified or EntityState.Deleted);

        foreach (var entry in entries)
        {
            var auditEntry = new AuditLog
            {
                EntityName = entry.Entity.GetType().Name,
                EntityId = GetPrimaryKey(entry),
                Action = entry.State.ToString(),
                UserId = currentUser.UserId,
                Timestamp = DateTime.UtcNow,
                Changes = GetChanges(entry)
            };

            await auditLog.LogAsync(auditEntry, ct);
        }

        return await base.SavingChangesAsync(eventData, result, ct);
    }

    private static Dictionary<string, AuditChange> GetChanges(EntityEntry entry)
    {
        var changes = new Dictionary<string, AuditChange>();

        foreach (var property in entry.Properties)
        {
            // Skip non-PII fields for audit
            if (!property.Metadata.ClrType.GetCustomAttributes(typeof(PersonalDataAttribute), true).Any())
                continue;

            if (entry.State == EntityState.Added)
            {
                changes[property.Metadata.Name] = new AuditChange(null, "[SET]");
            }
            else if (entry.State == EntityState.Deleted)
            {
                changes[property.Metadata.Name] = new AuditChange("[REMOVED]", null);
            }
            else if (property.IsModified)
            {
                changes[property.Metadata.Name] = new AuditChange("[MODIFIED]", "[MODIFIED]");
            }
        }

        return changes;
    }
}
```

---

## Secrets Management

### SEC-16: Never Hardcode Secrets

```csharp
// BAD: Hardcoded secrets
var connectionString = "Server=db;Database=app;User=admin;Password=secret123";
var apiKey = "sk-1234567890abcdef";

// GOOD: Use configuration
var connectionString = builder.Configuration.GetConnectionString("Default");
var apiKey = builder.Configuration["ExternalApi:ApiKey"];

// GOOD: Use Secret Manager for development
// dotnet user-secrets set "ExternalApi:ApiKey" "sk-1234567890abcdef"
builder.Configuration.AddUserSecrets<Program>();

// GOOD: Use Azure Key Vault for production
builder.Configuration.AddAzureKeyVault(
    new Uri($"https://{builder.Configuration["KeyVault:Name"]}.vault.azure.net/"),
    new DefaultAzureCredential());

// GOOD: Use environment variables
var apiKey = Environment.GetEnvironmentVariable("EXTERNAL_API_KEY");
```

### SEC-17: Secure Configuration Pattern

```csharp
// Options pattern with validation
public class JwtOptions
{
    public const string Section = "Jwt";

    [Required]
    public string Key { get; set; } = null!;

    [Required]
    public string Issuer { get; set; } = null!;

    [Required]
    public string Audience { get; set; } = null!;

    [Range(1, 1440)]
    public int AccessTokenExpirationMinutes { get; set; } = 15;

    [Range(1, 30)]
    public int RefreshTokenExpirationDays { get; set; } = 7;
}

// Registration with validation
builder.Services.AddOptions<JwtOptions>()
    .Bind(builder.Configuration.GetSection(JwtOptions.Section))
    .ValidateDataAnnotations()
    .ValidateOnStart();  // Fail fast if configuration is invalid

// Usage
public class TokenService(IOptions<JwtOptions> options)
{
    private readonly JwtOptions _options = options.Value;

    public string GenerateToken(User user)
    {
        // Use _options.Key, _options.Issuer, etc.
    }
}
```
