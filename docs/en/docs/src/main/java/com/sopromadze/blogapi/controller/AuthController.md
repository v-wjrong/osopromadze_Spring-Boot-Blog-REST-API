# Basic Information

|      |      |
|------|------|
| Name | AuthController |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/controller/AuthController.java |
| Package Name | com.sopromadze.blogapi.controller |
| Dependencies | ['com.sopromadze.blogapi.exception.AppException', 'com.sopromadze.blogapi.exception.BlogapiException', 'com.sopromadze.blogapi.model.role.Role', 'com.sopromadze.blogapi.model.role.RoleName', 'com.sopromadze.blogapi.model.user.User', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.JwtAuthenticationResponse', 'com.sopromadze.blogapi.payload.LoginRequest', 'com.sopromadze.blogapi.payload.SignUpRequest', 'com.sopromadze.blogapi.repository.RoleRepository', 'com.sopromadze.blogapi.repository.UserRepository', 'com.sopromadze.blogapi.security.JwtTokenProvider', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.http.HttpStatus', 'org.springframework.http.ResponseEntity', 'org.springframework.security.authentication.AuthenticationManager', 'org.springframework.security.authentication.UsernamePasswordAuthenticationToken', 'org.springframework.security.core.Authentication', 'org.springframework.security.core.context.SecurityContextHolder', 'org.springframework.security.crypto.password.PasswordEncoder', 'org.springframework.web.bind.annotation.PostMapping', 'org.springframework.web.bind.annotation.RequestBody', 'org.springframework.web.bind.annotation.RequestMapping', 'org.springframework.web.bind.annotation.RestController', 'org.springframework.web.servlet.support.ServletUriComponentsBuilder', 'javax.validation.Valid', 'java.net.URI', 'java.util.ArrayList', 'java.util.List'] |
| Brief Description | The AuthController handles user authentication and registration. The signin interface verifies users and returns a JWT token. The signup interface checks for duplicate usernames and emails, creates users, and assigns roles, with the first user being designated as an administrator. |

# Description

This is a Spring Boot authentication controller class that implements user login and registration functionalities. The controller is mapped to the `/api/auth` path and includes two main endpoints: `signin` for user login, which validates credentials and returns a generated JWT token upon success; and `signup` for user registration, which checks for existing usernames and emails, encrypts passwords, and assigns different roles (regular user or admin) based on whether the user is the first registrant. Upon successful registration, it returns a creation response along with user information. The entire process integrates JWT authentication, password encryption, and role management capabilities.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| AuthController | class | The AuthController handles user authentication and registration, providing signin and signup interfaces. The signin interface verifies users and returns a JWT token, while the signup interface checks for duplicate usernames and email addresses, creates users, and assigns roles. |



## Class AuthController

|      |      |
|------|------|
| Access Modifier | @RestController;@RequestMapping("/api/auth");public |
| Type | class |
| Name | AuthController |
| Description | The AuthController handles user authentication and registration, providing signin and signup interfaces. The signin interface verifies users and returns a JWT token, while the signup interface checks for duplicate usernames and email addresses, creates users, and assigns roles. |


### UML Class Diagram

```mermaid
classDiagram
    class AuthController {
        -String USER_ROLE_NOT_SET
        -AuthenticationManager authenticationManager
        -UserRepository userRepository
        -RoleRepository roleRepository
        -PasswordEncoder passwordEncoder
        -JwtTokenProvider jwtTokenProvider
        +authenticateUser(LoginRequest loginRequest) ResponseEntity~JwtAuthenticationResponse~
        +registerUser(SignUpRequest signUpRequest) ResponseEntity~ApiResponse~
    }

    class LoginRequest {
        <<Interface>>
        +String getUsernameOrEmail()
        +String getPassword()
    }

    class SignUpRequest {
        <<Interface>>
        +String getUsername()
        +String getEmail()
        +String getFirstName()
        +String getLastName()
        +String getPassword()
    }

    class JwtAuthenticationResponse {
        +String accessToken
    }

    class ApiResponse {
        +Boolean success
        +String message
    }

    class User {
        +String firstName
        +String lastName
        +String username
        +String email
        +String password
        +List~Role~ roles
    }

    class Role {
        +RoleName name
    }

    class BlogapiException {
        +HttpStatus status
        +String message
    }

    class AppException {
        +String message
    }

    AuthController --> LoginRequest : uses
    AuthController --> SignUpRequest : uses
    AuthController --> JwtTokenProvider : depends
    AuthController --> UserRepository : depends
    AuthController --> RoleRepository : depends
    AuthController --> PasswordEncoder : depends
    AuthController --> AuthenticationManager : depends
    UserRepository --> User : operates
    RoleRepository --> Role : operates
```

This code represents a Spring Boot authentication controller with user login and registration functionalities. During login, JWT tokens are generated, while registration validates username/email uniqueness and assigns roles. The class diagram illustrates the controller's interactions with request objects, response objects, exception classes, and persistence layer components. Core dependencies include user management, role management, password encryption, and JWT token generation modules.


### Internal Method Call Graph

```mermaid
graph TD
    A["AuthController Class"]
    B["Dependency Injection: AuthenticationManager"]
    C["Dependency Injection: UserRepository"]
    D["Dependency Injection: RoleRepository"]
    E["Dependency Injection: PasswordEncoder"]
    F["Dependency Injection: JwtTokenProvider"]
    G["Constant: USER_ROLE_NOT_SET"]
    H["Method: authenticateUser"]
    I["Method: registerUser"]
    J["Process: User Login Verification"]
    K["Process: User Registration Verification"]
    L["Exception Handling: BlogapiException"]
    M["Exception Handling: AppException"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    H --> J
    I --> K
    K --> L
    K --> M

    J --> J1["Call authenticationManager.authenticate"]
    J1 --> J2["Set SecurityContext"]
    J2 --> J3["Generate JWT Token"]
    J3 --> J4["Return Response"]

    K --> K1["Check Username Duplication"]
    K1 --> K2["Check Email Duplication"]
    K2 --> K3["Process User Information"]
    K3 --> K4["Set User Role"]
    K4 --> K5["Save User"]
    K5 --> K6["Build Response"]
```

This flowchart illustrates the core structure of AuthController in Spring Boot, encompassing two main processes: user login and registration. The login process involves authentication, security context setup, and JWT generation; the registration process includes input validation, role assignment, and user persistence. The diagram clearly marks dependency injection relationships and exception handling paths, demonstrating a complete RESTful API authentication workflow.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| roleRepository | RoleRepository | Using @Autowired to automatically inject the RoleRepository instance. |
| authenticationManager | AuthenticationManager | Use the @Autowired annotation to automatically inject an instance of AuthenticationManager for handling authentication requests. |
| userRepository | UserRepository | Automatically inject the UserRepository instance. |
| USER_ROLE_NOT_SET = "User role not set" | String | Constant string definitions when user role is not set. |
| passwordEncoder | PasswordEncoder | Automatically inject the password encoder instance. |
| jwtTokenProvider | JwtTokenProvider | Using @Autowired to automatically inject an instance of JwtTokenProvider. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| authenticateUser | ResponseEntity<JwtAuthenticationResponse> | This is a user login interface that generates and returns a JWT token after validating the username and password. |
| registerUser | ResponseEntity<ApiResponse> | User registration interface, checks for duplicate usernames and emails, processes user information and assigns roles, and returns the registration result. |




