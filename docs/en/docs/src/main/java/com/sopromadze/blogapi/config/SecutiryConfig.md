# Basic Information

|      |      |
|------|------|
| Name | SecutiryConfig |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/config/SecutiryConfig.java |
| Package Name | com.sopromadze.blogapi.config |
| Dependencies | ['com.sopromadze.blogapi.repository.UserRepository', 'com.sopromadze.blogapi.security.JwtAuthenticationEntryPoint', 'com.sopromadze.blogapi.security.JwtAuthenticationFilter', 'com.sopromadze.blogapi.service.impl.CustomUserDetailsServiceImpl', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.context.annotation.Bean', 'org.springframework.context.annotation.Configuration', 'org.springframework.http.HttpMethod', 'org.springframework.security.authentication.AuthenticationManager', 'org.springframework.security.config.BeanIds', 'org.springframework.security.config.annotation.authentication.builders.AuthenticationManagerBuilder', 'org.springframework.security.config.annotation.method.configuration.EnableGlobalMethodSecurity', 'org.springframework.security.config.annotation.web.builders.HttpSecurity', 'org.springframework.security.config.annotation.web.configuration.EnableWebSecurity', 'org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter', 'org.springframework.security.config.http.SessionCreationPolicy', 'org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder', 'org.springframework.security.crypto.password.PasswordEncoder', 'org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter'] |
| Brief Description | Spring Security configuration class, enabling JWT authentication, disabling CSRF, setting stateless sessions, granting open access to specific APIs, and requiring authentication for all others. |

# Description

This is a Spring Security configuration class designed to set up JWT-based authentication and authorization mechanisms. The class enables web security, method-level security controls, and configures a custom user details service, JWT authentication entry point, and filter. By overriding the configure method, it disables CSRF protection, sets up stateless session management, and defines public API paths along with request rules requiring authentication. It also registers a password encoder and authentication manager bean to ensure proper password encryption and authentication workflow.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| SecutiryConfig | class | Spring Security configuration class, enabling JWT authentication, disabling CSRF, setting stateless sessions, opening permissions for certain APIs, while requiring authentication for the rest, using BCrypt encryption. |



## Class SecutiryConfig

|      |      |
|------|------|
| Access Modifier | @Configuration;@EnableWebSecurity;@EnableGlobalMethodSecurity(;		securedEnabled = true,;		jsr250Enabled = true,;		prePostEnabled = true);public |
| Type | class |
| Name | SecutiryConfig |
| Description | Spring Security configuration class, enabling JWT authentication, disabling CSRF, setting stateless sessions, opening permissions for certain APIs, while requiring authentication for the rest, using BCrypt encryption. |


### UML Class Diagram

```mermaid
classDiagram
    class SecurityConfig {
        -CustomUserDetailsServiceImpl customUserDetailsService
        -JwtAuthenticationEntryPoint unauthorizedHandler
        -JwtAuthenticationFilter jwtAuthenticationFilter
        +SecurityConfig(UserRepository, CustomUserDetailsServiceImpl, JwtAuthenticationEntryPoint, JwtAuthenticationFilter)
        +configure(HttpSecurity http) void
        +configure(AuthenticationManagerBuilder authenticationManagerBuilder) void
        +authenticationManagerBean() AuthenticationManager
        +passwordEncoder() PasswordEncoder
    }

    class CustomUserDetailsServiceImpl {
        <<Interface>>
    }

    class JwtAuthenticationEntryPoint {
        <<Interface>>
    }

    class JwtAuthenticationFilter {
        <<Interface>>
    }

    class UserRepository {
        <<Interface>>
    }

    SecurityConfig --> CustomUserDetailsServiceImpl : Dependency
    SecurityConfig --> JwtAuthenticationEntryPoint : Dependency
    SecurityConfig --> JwtAuthenticationFilter : Dependency
    SecurityConfig --> UserRepository : Dependency
```

This code illustrates a Spring Security configuration class `SecurityConfig`, which extends `WebSecurityConfigurerAdapter` to configure the application's security policies. The class obtains components such as user details service, JWT authentication handlers, and filters through dependency injection, and defines HTTP security rules, authentication managers, and password encoders. The `SecurityConfig` class has dependency relationships with other interfaces, collectively forming the application's security authentication system.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class SecurityConfig"]
    B["Property: CustomUserDetailsServiceImpl customUserDetailsService"]
    C["Property: JwtAuthenticationEntryPoint unauthorizedHandler"]
    D["Property: JwtAuthenticationFilter jwtAuthenticationFilter"]
    E["Constructor: SecurityConfig(UserRepository, CustomUserDetailsServiceImpl, JwtAuthenticationEntryPoint, JwtAuthenticationFilter)"]
    F["Method: configure(HttpSecurity http)"]
    G["Method: configure(AuthenticationManagerBuilder authenticationManagerBuilder)"]
    H["Method: authenticationManagerBean()"]
    I["Method: passwordEncoder()"]
    J["HTTP Security Configuration Chain"]
    K["Add JWT Filter"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    F --> J["'Disable cors/csrf' --> 'Exception handling config' --> 'Stateless session' --> 'Request authorization rules'"]
    F --> K["'Add jwtAuthenticationFilter'"]
    G --> "'Set UserDetailsService and password encoder'"
    H --> "'Return authentication manager Bean'"
    I --> "'Return BCryptPasswordEncoder'"
```

This code represents a Spring Security configuration class that primarily implements JWT authentication and security controls. The flowchart illustrates the class structure, dependency injection relationships, and core method invocation chains, including HTTP security configuration, authentication manager construction, and password encoder definition. Key configurations involve disabling CSRF, setting up stateless sessions, defining open API paths, and adding JWT filters before the authentication process.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| jwtAuthenticationFilter | JwtAuthenticationFilter | A member variable of an immutable Jwt authentication filter is declared in the class. |
| unauthorizedHandler | JwtAuthenticationEntryPoint | Declared an immutable Jwt authentication failure handler object. |
| customUserDetailsService | CustomUserDetailsServiceImpl | A private immutable instance of the custom user details service implementation class. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| passwordEncoder | PasswordEncoder | Define the password encoder Bean using the BCrypt hashing algorithm. |
| configure | void | Configure HTTP security policies: Disable CORS and CSRF, set stateless sessions, allow GET and certain POST requests, require authentication for others, and add a JWT filter. |
| configure | void | Configure the authentication manager to use a custom user details service and password encoder. |
| authenticationManagerBean | AuthenticationManager | The code defines a Spring Bean for obtaining an AuthenticationManager instance, directly invoking the parent class method to implement authentication management functionality. |




