# Building a Custom Role-Based Authorization System in ASP.NET Core

In this blog post, we’ll walk through the implementation of a **custom role-based authorization system** in ASP.NET Core. This system includes user registration, login, role management, and secure endpoint access using custom authorization attributes. We’ll also cover how to set up the project using **EF Core Database-First** and install the necessary NuGet packages. Let’s break it down step by step.

---

## Overview of the System

The system consists of the following components:

1. **Database Schema**: Defines tables for users, roles, role permissions, and user logins.
2. **Authentication Service**: Handles user login and token generation.
3. **User Service**: Manages user registration and role assignment.
4. **Custom Authorization Attribute**: Enforces role-based access control on endpoints.
5. **Token Service**: Encrypts and decrypts tokens for secure communication.

---

## Step-by-Step: Package Installation and EF Core Database-First Setup

To get started, you’ll need to install the necessary NuGet packages and set up EF Core using the **Database-First** approach. Follow these steps:

---

### 1. **Install Required NuGet Packages**

Open your project in Visual Studio or your preferred IDE, and install the following NuGet packages:

#### Core Packages
- **Microsoft.EntityFrameworkCore**: The main EF Core package.
- **Microsoft.EntityFrameworkCore.SqlServer**: For SQL Server database support.
- **Microsoft.EntityFrameworkCore.Tools**: For EF Core migrations and scaffolding.
- **Microsoft.EntityFrameworkCore.Design**: Required for EF Core design-time tools (e.g., `Scaffold-DbContext`).

Run the following commands in the **Package Manager Console**:

```bash
Install-Package Microsoft.EntityFrameworkCore
Install-Package Microsoft.EntityFrameworkCore.SqlServer
Install-Package Microsoft.EntityFrameworkCore.Tools
Install-Package Microsoft.EntityFrameworkCore.Design
```

#### Additional Packages
- **Effortless.Net.Encryption**: For password hashing and token encryption.
- **Newtonsoft.Json**: For JSON serialization and deserialization.

Run the following commands:

```bash
Install-Package Effortless.Net.Encryption
Install-Package Newtonsoft.Json
```

---

### 2. **Set Up the Database**

If you haven’t already, create the database using the following SQL scripts:

#### `Tbl_User`
Stores user information, including username, hashed password, and email.

```sql
CREATE TABLE Tbl_User (
    UserId INT PRIMARY KEY IDENTITY(1,1),
    Username NVARCHAR(100) NOT NULL,
    Password NVARCHAR(256) NOT NULL, -- Hashed password
    Email NVARCHAR(100) NOT NULL
);
```

#### `Tbl_Role`
Stores roles and their descriptions.

```sql
CREATE TABLE Tbl_Role (
    RoleId INT PRIMARY KEY IDENTITY(1,1),
    RoleName NVARCHAR(50) NOT NULL,
    RoleDescription NVARCHAR(255)
);
```

#### `Tbl_RolePermission`
Links users to their roles.

```sql
CREATE TABLE Tbl_RolePermission (
    RolePermissionId INT PRIMARY KEY IDENTITY(1,1),
    RoleId INT NOT NULL,
    UserId INT NOT NULL,
    FOREIGN KEY (RoleId) REFERENCES Tbl_Role(RoleId),
    FOREIGN KEY (UserId) REFERENCES Tbl_User(UserId)
);
```

#### `Tbl_UserLogin`
Tracks user login sessions.

```sql
CREATE TABLE Tbl_UserLogin (
    UserLoginId INT PRIMARY KEY IDENTITY(1,1),
    UserId INT NOT NULL,
    SessionId NVARCHAR(50) NOT NULL,
    SessionExpiredDate DATETIME NOT NULL,
    LogoutDate DATETIME NULL,
    FOREIGN KEY (UserId) REFERENCES Tbl_User(UserId)
);
```

---

### 3. **Scaffold the Database Using EF Core**

EF Core’s **Database-First** approach allows you to generate entity classes and a `DbContext` from an existing database. Here’s how to do it:

#### Step 3.1: Open the Package Manager Console
In Visual Studio, go to **Tools > NuGet Package Manager > Package Manager Console**.

#### Step 3.2: Run the Scaffold Command
Use the `Scaffold-DbContext` command to generate the entity classes and `DbContext` from your database. Replace the placeholders with your database connection details:

```bash
Scaffold-DbContext "Server=YOUR_SERVER_NAME;Database=YOUR_DATABASE_NAME;Trusted_Connection=True;" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Database/Models -ContextDir Database/Data -Context ApplicationDbContext
```

#### Explanation of the Command:
- **Server**: Your SQL Server instance (e.g., `localhost` or `.\SQLEXPRESS`).
- **Database**: The name of your database.
- **Trusted_Connection=True**: Use Windows authentication. Alternatively, you can use `User Id=your_user;Password=your_password` for SQL authentication.
- **OutputDir**: The folder where entity classes will be generated.
- **ContextDir**: The folder where the `DbContext` class will be generated.
- **Context**: The name of the `DbContext` class.

#### Step 3.3: Verify the Generated Files
After running the command, you should see the following files in your project:
- **Entity Classes**: Generated in the `Database/Models` folder (e.g., `TblUser.cs`, `TblRole.cs`).
- **DbContext Class**: Generated in the `Database/Data` folder (e.g., `ApplicationDbContext.cs`).

---

### 4. **Configure the DbContext in `Program.cs`**

Register the `ApplicationDbContext` in the dependency injection container. Open `Program.cs` and add the following code:

```csharp
var builder = WebApplication.CreateBuilder(args);

// Add DbContext with SQL Server
builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));

var app = builder.Build();
```

#### Add Connection String to `appsettings.json`
Add your database connection string to the `appsettings.json` file:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=YOUR_SERVER_NAME;Database=YOUR_DATABASE_NAME;Trusted_Connection=True;"
  }
}
```

---

### 5. **Run Migrations (Optional)**

If you make changes to the database schema and want to update your EF Core models, you can use migrations. However, since we’re using the **Database-First** approach, migrations are optional.

#### Step 5.1: Enable Migrations
Run the following command in the Package Manager Console:

```bash
Add-Migration InitialCreate
```

#### Step 5.2: Update the Database
Apply the migrations to the database:

```bash
Update-Database
```

---

## Authentication and User Services

### `AuthService`
Handles user login and token generation.

```csharp
public class AuthService
{
    private readonly ApplicationDbContext _db;

    public AuthService(ApplicationDbContext db)
    {
        _db = db;
    }

    public string Login(string username, string password)
    {
        var user = _db.TblUsers.FirstOrDefault(u => u.Username == username);

        if (user == null || !Hash.Verify(HashType.SHA256, password, "YourSalt", false, user.Password))
        {
            throw new UnauthorizedAccessException("Invalid credentials");
        }

        string sessionId = Ulid.NewUlid().ToString();
        var roles = _db.TblRolePermissions
            .Where(rp => rp.UserId == user.UserId)
            .Select(rp => rp.Role.RoleName)
            .ToList();

        _db.TblUserLogins.Add(new TblUserLogin
        {
            UserId = user.UserId,
            SessionId = sessionId,
            SessionExpiredDate = DateTime.UtcNow.AddHours(1), // 1-hour session
            LogoutDate = null
        });

        _db.SaveChanges();

        return TokenService.GenerateToken(user.UserId, sessionId, roles);
    }
}
```

### `UserService`
Handles user registration and role assignment.

```csharp
public class UserService
{
    private readonly ApplicationDbContext _db;

    public UserService(ApplicationDbContext db)
    {
        _db = db;
    }

    public void RegisterUser(string username, string password, string email, List<string> roles)
    {
        string hashedPassword = Hash.Create(HashType.SHA256, password, "YourSalt", false);

        var user = new TblUser
        {
            Username = username,
            Password = hashedPassword,
            Email = email
        };

        _db.TblUsers.Add(user);
        _db.SaveChanges();

        foreach (var roleName in roles)
        {
            var role = _db.TblRoles.FirstOrDefault(r => r.RoleName == roleName);
            if (role != null)
            {
                _db.TblRolePermissions.Add(new TblRolePermission
                {
                    RoleId = role.RoleId,
                    UserId = user.UserId
                });
            }
        }

        _db.SaveChanges();
    }
}
```

---

## Token Service

The `TokenService` class handles token generation and decryption using symmetric encryption.

```csharp
public static class TokenService
{
    private static byte[] key = Convert.FromBase64String("WmPQUr3jhiIv9em4r7NRGF9rzsLnPqrFl6B7vDqwNb0=");
    private static byte[] iv = Convert.FromBase64String("yzs39jDC0/cvRRaIJCfjyA==");

    public static string GenerateToken(int userId, string sessionId, List<string> roles)
    {
        var tokenData = new
        {
            UserId = userId,
            SessionId = sessionId,
            Roles = roles
        };

        string jsonToken = JsonConvert.SerializeObject(tokenData);
        return Strings.Encrypt(jsonToken, key, iv);
    }

    public static (int UserId, string SessionId, List<string> Roles) DecryptToken(string encrypted)
    {
        var decrypted = Strings.Decrypt(encrypted, key, iv);
        var result = JsonConvert.DeserializeObject<UserTokenModel>(decrypted);
        return (result!.UserId, result.SessionId, result.Roles);
    }

    private class UserTokenModel
    {
        public int UserId { get; set; }
        public string SessionId { get; set; }
        public List<string> Roles { get; set; }
    }
}
```

---

## Custom Authorization Attribute

The `CustomAuthorizeAttribute` enforces role-based access control on endpoints.

```csharp
public class CustomAuthorizeAttribute : Attribute, IAuthorizationFilter
{
    private readonly string[] _requiredRoles;

    public CustomAuthorizeAttribute(params string[] requiredRoles)
    {
        _requiredRoles = requiredRoles;
    }

    public void OnAuthorization(AuthorizationFilterContext context)
    {
        if (!context.HttpContext.Request.Headers.TryGetValue("Authorization", out var token))
        {
            context.Result = new UnauthorizedResult(); // 401 Unauthorized
            return;
        }

        try
        {
            var (userId, sessionId, roles) = TokenService.DecryptToken(token!);

            using (var db = new ApplicationDbContext())
            {
                var session = db.TblUserLogins
                    .FirstOrDefault(ul => ul.UserId == userId && ul.SessionId == sessionId && ul.SessionExpiredDate > DateTime.UtcNow && ul.LogoutDate == null);

                if (session == null)
                {
                    context.Result = new UnauthorizedResult(); // 401 Unauthorized
                    return;
                }
            }

            if (_requiredRoles.Length > 0 && !_requiredRoles.Any(role => roles.Contains(role)))
            {
                context.Result = new StatusCodeResult(403); // 403 Forbidden
                return;
            }

            // Store user information in HttpContext for later use
            context.HttpContext.Items["UserId"] = userId;
            context.HttpContext.Items["Roles"] = roles;
        }
        catch
        {
            context.Result = new UnauthorizedResult(); // 401 Unauthorized
        }
    }
}
```

---

## Secure Endpoints

The `SecureController` demonstrates how to use the `CustomAuthorizeAttribute` to protect endpoints.

```csharp
[ApiController]
[Route("api/[controller]")]
public class SecureController : ControllerBase
{
    [CustomAuthorize("Admin")]
    [HttpGet("admin")]
    public IActionResult AdminEndpoint()
    {
        return Ok("Welcome, Admin!");
    }

    [CustomAuthorize("User")]
    [HttpGet("user")]
    public IActionResult UserEndpoint()
    {
        return Ok("Welcome, User!");
    }
}
```

---

## Conclusion

This custom role-based authorization system provides a robust way to manage user authentication and authorization in ASP.NET Core. By leveraging hashing, encryption, and custom attributes, we’ve built a secure and scalable solution. You can extend this system further by adding features like password reset, role management, and more.