# Basic Information

|      |      |
|------|------|
| Name | security |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/security |
| Package Name | docs.src.main.java.com.sopromadze.blogapi.security |
| Brief Description | JwtTokenProvider handles JWT token generation, parsing, and validation. UserPrincipal represents user authentication information. JwtAuthenticationEntryPoint manages unauthorized errors. JwtAuthenticationFilter validates JWT tokens. The CurrentUser annotation retrieves current user information. |

# Description

## Overview  
This module is a JWT authentication implementation for Spring Security, with core responsibilities including token generation/validation (JwtTokenProvider), user identity encapsulation (UserPrincipal), and authentication flow interception (JwtAuthenticationFilter). The interface specifications comply with JWT standards, such as passing Bearer tokens through the Authorization header and using the HS256 algorithm for signing. Key data structures include UserPrincipal (user ID, permission set) and JWT claims (user ID, expiration time). External dependencies are the Spring Security and JJWT libraries. For example, JwtTokenProvider signs tokens with jwtSecret, and UserPrincipal implements the UserDetails interface.

## Key Business Scenarios  
The complete workflow is as follows: after user login, a JWT is generated (e.g., JwtTokenProvider.createToken), and subsequent requests are validated by JwtAuthenticationFilter, which loads the UserPrincipal. Typical scenarios include: unauthenticated access triggering JwtAuthenticationEntryPoint to return a 401, or obtaining the current user via the @CurrentUser annotation. The interaction pattern resembles gateway validation, such as the filter parsing the Authorization header and UserPrincipal providing permission checks. API types cover token generation, parsing, and user context injection, with integration examples like permission control in a blog system.


### Package Internal Structure View

```mermaid
graph TD
    security --> JwtTokenProvider.java
    security --> UserPrincipal.java
    security --> JwtAuthenticationEntryPoint.java
    security --> JwtAuthenticationFilter.java
    security --> CurrentUser.java
```

This flowchart illustrates the file structure relationships within the `security` directory of a Spring Boot blog REST API project. The `security` root node directly contains five Java class files, including the JWT token provider, user credentials, authentication entry point, authentication filter, and current user information class. These files collectively form the foundational structure of the project's security authentication module, handling JWT token generation/validation and user permission management functionalities.

# File List

| Name   | Type  | Description |
|-------|------|-------------|
| [JwtTokenProvider.java](JwtTokenProvider.md) | file | The JwtTokenProvider class is used to generate, parse, and validate JWT tokens, including configuration for secret keys and expiration times, and provides functionality for extracting user IDs and checking token validity. |
| [UserPrincipal.java](UserPrincipal.md) | file | The UserPrincipal class implements the UserDetails interface, containing user ID, name, username, email, password, and permission information, providing account status checks and permission management functions. |
| [JwtAuthenticationEntryPoint.java](JwtAuthenticationEntryPoint.md) | file | This is a Spring component class designed to handle responses for JWT authentication failures. When authentication fails, it logs an error and returns a 401 Unauthorized status code along with an error message. |
| [JwtAuthenticationFilter.java](JwtAuthenticationFilter.md) | file | The `JwtAuthenticationFilter` class extends `OncePerRequestFilter` and is used for JWT authentication. It retrieves the token from the request header, validates it, resolves the user ID, loads user details, and sets the authentication information into the security context. In case of exceptions, it logs the error and continues the filter chain. |
| [CurrentUser.java](CurrentUser.md) | file | The Java annotation `@CurrentUser` is used to mark method parameters or annotation types, retained at runtime, documentable, and inherits the functionality of `@AuthenticationPrincipal`. |


