# **Implementing Custom Authorization in .NET with EF Core Database-First and Token Encryption**

In this blog, we’ll walk through the **complete implementation** of a custom authorization system in a .NET application using **Entity Framework Core (EF Core) Database-First** approach. We’ll also use **Effortless.Net.Encryption** for token encryption and decryption. This solution includes user registration, login, token generation, and role-based authorization.

---

## **Table of Contents**
1. **Introduction**
2. **Database Schema**
3. **Business Logic Flow**
4. **Token Encryption and Decryption**
5. **Custom Authorization Attribute**
6. **User Registration and Login**
7. **Controller Implementation**
8. **Conclusion**

---

## **1. Introduction**

In modern web applications, **authentication** and **authorization** are critical for securing resources. While .NET provides built-in mechanisms like `[Authorize]`, sometimes we need **custom logic** to handle specific requirements. In this blog, we’ll build a custom authorization system that:
- Uses **EF Core Database-First** to manage users, roles, and permissions.
- Encrypts and decrypts tokens using **Effortless.Net.Encryption**.
- Implements **role-based authorization** using custom attributes.

---

## **2. Database Schema**

We’ll start by defining the database schema. Here are the tables we’ll use:

### **2.1. SQL Script for Database Tables**

```sql
CREATE TABLE Tbl_User (
    UserId INT PRIMARY KEY IDENTITY(1,1),
    Username NVARCHAR(100) NOT NULL,
    Password NVARCHAR(256) NOT NULL, -- Hashed password
    Email NVARCHAR(100) NOT NULL
);

CREATE TABLE Tbl_Role (
    RoleId INT PRIMARY KEY IDENTITY(1,1),
    RoleName NVARCHAR(50) NOT NULL,
    RoleDescription NVARCHAR(255)
);

CREATE TABLE Tbl_RolePermission (
    RolePermissionId INT PRIMARY KEY IDENTITY(1,1),
    RoleId INT NOT NULL,
    UserId INT NOT NULL,
    FOREIGN KEY (RoleId) REFERENCES Tbl_Role(RoleId),
    FOREIGN KEY (UserId) REFERENCES Tbl_User(UserId)
);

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

### **2.2. Scaffold EF Core Models**

Using the EF Core Database-First approach, scaffold the models from the database:

```bash
dotnet ef dbcontext scaffold "Server=YourServer;Database=YourDatabase;User Id=YourUser;Password=YourPassword;" Microsoft.EntityFrameworkCore.SqlServer --output-dir Models --context-dir Data --context ApplicationDbContext
```

This generates:
- `Models/Tbl_User.cs`
- `Models/Tbl_Role.cs`
- `Models/Tbl_RolePermission.cs`
- `Models/Tbl_UserLogin.cs`
- `Data/ApplicationDbContext.cs`

---

## **3. Business Logic Flow**

Here’s the flow of our application:

1. **User Registration**:
   - Hash the password using **Effortless.Net.Encryption**.
   - Save the user to `Tbl_User`.
   - Assign roles to the user in `Tbl_RolePermission`.

2. **User Login**:
   - Validate the username and password.
   - Generate a session ID and save it to `Tbl_UserLogin`.
   - Generate an encrypted token containing `UserId`, `SessionId`, and `Roles`.

3. **Token Validation**:
   - Decrypt the token.
   - Validate the session and roles.
   - Authorize access based on the user's roles.

---

## **4. Token Encryption and Decryption**

We’ll use **Effortless.Net.Encryption** to encrypt and decrypt tokens. Here’s the `TokenService` class:

```csharp
using Effortless.Net.Encryption;
using Newtonsoft.Json;
using System;
using System.Collections.Generic;

public static class TokenService
{
    private static readonly string EncryptionKey = "YourSecretEncryptionKey";

    public static string GenerateToken(int userId, string sessionId, List<string> roles)
    {
        var tokenData = new
        {
            UserId = userId,
            SessionId = sessionId,
            Roles = roles
        };

        string jsonToken = JsonConvert.SerializeObject(tokenData);
        byte[] encryptedBytes = AES.Encrypt(jsonToken, EncryptionKey, Bytes.GenerateSalt());
        return Convert.ToBase64String(encryptedBytes);
    }

    public static (int UserId, string SessionId, List<string> Roles) DecryptToken(string encryptedToken)
    {
        byte[] encryptedBytes = Convert.FromBase64String(encryptedToken);
        string jsonToken = AES.Decrypt(encryptedBytes, EncryptionKey, Bytes.GenerateSalt());
        return JsonConvert.DeserializeObject<(int UserId, string SessionId, List<string> Roles)>(jsonToken);
    }
}
```

---

## **5. Custom Authorization Attribute**

The `CustomAuthorizeAttribute` validates the token and checks roles:

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;
using System;
using System.Linq;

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
            context.Result = new UnauthorizedResult();
            return;
        }

        try
        {
            var (userId, sessionId, roles) = TokenService.DecryptToken(token);

            using (var db = new ApplicationDbContext())
            {
                var session = db.Tbl_UserLogin
                    .FirstOrDefault(ul => ul.UserId == userId && ul.SessionId == sessionId && ul.SessionExpiredDate > DateTime.UtcNow && ul.LogoutDate == null);

                if (session == null)
                {
                    context.Result = new UnauthorizedResult();
                    return;
                }
            }

            if (_requiredRoles.Length > 0 && !_requiredRoles.Any(role => roles.Contains(role)))
            {
                context.Result = new ForbidResult();
                return;
            }

            context.HttpContext.Items["UserId"] = userId;
            context.HttpContext.Items["Roles"] = roles;
        }
        catch
        {
            context.Result = new UnauthorizedResult();
        }
    }
}
```

---

## **6. User Registration and Login**

### **6.1. User Registration**

```csharp
using Effortless.Net.Encryption;
using System;
using System.Collections.Generic;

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

        var user = new Tbl_User
        {
            Username = username,
            Password = hashedPassword,
            Email = email
        };

        _db.Tbl_User.Add(user);
        _db.SaveChanges();

        foreach (var roleName in roles)
        {
            var role = _db.Tbl_Role.FirstOrDefault(r => r.RoleName == roleName);
            if (role != null)
            {
                _db.Tbl_RolePermission.Add(new Tbl_RolePermission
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

### **6.2. User Login**

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

public class AuthService
{
    private readonly ApplicationDbContext _db;

    public AuthService(ApplicationDbContext db)
    {
        _db = db;
    }

    public string Login(string username, string password)
    {
        var user = _db.Tbl_User.FirstOrDefault(u => u.Username == username);

        if (user == null || !Hash.Validate(HashType.SHA256, password, user.Password, "YourSalt", false))
        {
            throw new UnauthorizedAccessException("Invalid credentials");
        }

        string sessionId = Ulid.NewUlid().ToString();
        var roles = _db.Tbl_RolePermission
            .Where(rp => rp.UserId == user.UserId)
            .Select(rp => rp.Role.RoleName)
            .ToList();

        _db.Tbl_UserLogin.Add(new Tbl_UserLogin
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

---

## **7. Controller Implementation**

### **7.1. Register Endpoint**

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;

[ApiController]
[Route("api/[controller]")]
public class AuthController : ControllerBase
{
    private readonly UserService _userService;

    public AuthController(UserService userService)
    {
        _userService = userService;
    }

    [HttpPost("register")]
    public IActionResult Register([FromBody] RegisterRequest request)
    {
        try
        {
            _userService.RegisterUser(request.Username, request.Password, request.Email, request.Roles);
            return Ok("User registered successfully!");
        }
        catch (Exception ex)
        {
            return BadRequest(ex.Message);
        }
    }
}

public class RegisterRequest
{
    public string Username { get; set; }
    public string Password { get; set; }
    public string Email { get; set; }
    public List<string> Roles { get; set; }
}
```

---

### **7.2. Role Endpoint**

```csharp
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("api/[controller]")]
public class RoleController : ControllerBase
{
    private readonly ApplicationDbContext _db;

    public RoleController(ApplicationDbContext db)
    {
        _db = db;
    }

    [HttpPost("create")]
    public IActionResult CreateRole([FromBody] CreateRoleRequest request)
    {
        var role = new Tbl_Role
        {
            RoleName = request.RoleName,
            RoleDescription = request.RoleDescription
        };

        _db.Tbl_Role.Add(role);
        _db.SaveChanges();

        return Ok("Role created successfully!");
    }
}

public class CreateRoleRequest
{
    public string RoleName { get; set; }
    public string RoleDescription { get; set; }
}
```

---

### **7.3. Login Endpoint**

```csharp
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("api/[controller]")]
public class AuthController : ControllerBase
{
    private readonly AuthService _authService;

    public AuthController(AuthService authService)
    {
        _authService = authService;
    }

    [HttpPost("login")]
    public IActionResult Login([FromBody] LoginRequest request)
    {
        try
        {
            var token = _authService.Login(request.Username, request.Password);
            return Ok(new { Token = token });
        }
        catch (UnauthorizedAccessException ex)
        {
            return Unauthorized(ex.Message);
        }
    }
}

public class LoginRequest
{
    public string Username { get; set; }
    public string Password { get; set; }
}
```

---

### **7.4. Secure Endpoints**

```csharp
using Microsoft.AspNetCore.Mvc;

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

## **8. Conclusion**

In this blog, we built a **custom authorization system** in .NET using:
- **EF Core Database-First** for database management.
- **Effortless.Net.Encryption** for token encryption and decryption.
- **Custom Authorization Attributes** for role-based access control.

This solution is highly customizable and can be extended to meet specific business requirements. Whether you’re building a small application or a large enterprise system, this approach provides a solid foundation for secure authentication and authorization.

---

Feel free to adapt this implementation to your needs and explore further enhancements like:
- Refresh tokens.
- Multi-factor authentication.
- Integration with external identity providers.

Happy coding! 🚀