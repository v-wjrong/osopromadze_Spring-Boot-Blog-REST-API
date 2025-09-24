# Basic Information

|      |      |
|------|------|
| Name | JwtAuthenticationEntryPoint |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/security/JwtAuthenticationEntryPoint.java |
| Package Name | com.sopromadze.blogapi.security |
| Dependencies | ['org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'org.springframework.security.core.AuthenticationException', 'org.springframework.security.web.AuthenticationEntryPoint', 'org.springframework.stereotype.Component', 'javax.servlet.ServletException', 'javax.servlet.http.HttpServletRequest', 'javax.servlet.http.HttpServletResponse', 'java.io.IOException'] |
| Brief Description | This is a Spring component class designed to handle responses when JWT authentication fails. Upon authentication failure, it logs an error and returns a 401 unauthorized status code along with an error message. |

# Description

This is a Spring component class named JwtAuthenticationEntryPoint, which implements the AuthenticationEntryPoint interface. When a user attempts to access a protected resource without authentication, this class handles the unauthorized error. It uses a logger to record error messages and returns an HTTP response with a 401 unauthorized status code and a prompt message. The core functionality is to intercept authentication exceptions and return standardized error responses.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| JwtAuthenticationEntryPoint | class | This is a Spring component class designed to handle JWT authentication failures, log errors, and return a 401 unauthorized response. |



## Class JwtAuthenticationEntryPoint

|      |      |
|------|------|
| Access Modifier | @Component;public |
| Type | class |
| Name | JwtAuthenticationEntryPoint |
| Description | This is a Spring component class designed to handle JWT authentication failures, log errors, and return a 401 unauthorized response. |


### UML Class Diagram

```mermaid
classDiagram
    class JwtAuthenticationEntryPoint {
        -Logger LOGGER
        +commence(HttpServletRequest httpServletRequest, HttpServletResponse httpServletResponse, AuthenticationException e) void
    }
    <<Interface>> AuthenticationEntryPoint {
        +commence(HttpServletRequest, HttpServletResponse, AuthenticationException) void
    }
    JwtAuthenticationEntryPoint ..|> AuthenticationEntryPoint : implements
```

This class diagram illustrates the relationship where the `JwtAuthenticationEntryPoint` class implements the `AuthenticationEntryPoint` interface. The class contains a private `LOGGER` instance and a public `commence` method for handling unauthorized requests. When authentication fails, this method logs error messages and returns a 401 Unauthorized status code via the HTTP response. The class is marked with the `@Component` annotation, indicating it is managed by the Spring container.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class JwtAuthenticationEntryPoint"]
    B["Property: Logger LOGGER"]
    C["Method: commence(HttpServletRequest, HttpServletResponse, AuthenticationException)"]
    D["Logging: LOGGER.error('Responding...')"]
    E["Response setup: httpServletResponse.sendError(401, 'Sorry...')"]

    A --> B
    A --> C
    C --> D
    C --> E
```

This flowchart illustrates the core structure of the JwtAuthenticationEntryPoint class, a Spring Security component used to handle unauthorized access. When authentication fails, the commence method is triggered, which first logs an error and then returns a 401 unauthorized status code with a prompt message to the client. The process clearly demonstrates the complete handling chain from exception triggering to logging and finally to response return.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| LOGGER = LoggerFactory.getLogger(JwtAuthenticationEntryPoint.class) | Logger | Declare a private static immutable logger instance for logging output in the JwtAuthenticationEntryPoint class. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| commence | void | This is a Java method that handles unauthorized access requests. When a user lacks permission, it logs an error and returns an HTTP 401 Unauthorized status code along with a prompt message. |




