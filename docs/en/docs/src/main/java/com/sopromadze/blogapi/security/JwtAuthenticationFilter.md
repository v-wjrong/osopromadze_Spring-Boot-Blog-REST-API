# Basic Information

|      |      |
|------|------|
| Name | JwtAuthenticationFilter |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/security/JwtAuthenticationFilter.java |
| Package Name | com.sopromadze.blogapi.security |
| Dependencies | ['com.sopromadze.blogapi.service.CustomUserDetailsService', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.security.authentication.UsernamePasswordAuthenticationToken', 'org.springframework.security.core.context.SecurityContextHolder', 'org.springframework.security.core.userdetails.UserDetails', 'org.springframework.security.web.authentication.WebAuthenticationDetailsSource', 'org.springframework.util.StringUtils', 'org.springframework.web.filter.OncePerRequestFilter', 'javax.servlet.FilterChain', 'javax.servlet.ServletException', 'javax.servlet.http.HttpServletRequest', 'javax.servlet.http.HttpServletResponse', 'java.io.IOException'] |
| Brief Description | The JwtAuthenticationFilter class extends OncePerRequestFilter and is used for JWT authentication. It retrieves the token from the request header, validates it, parses the user ID, loads user details, and sets the authentication information into the security context. In case of exceptions, it logs the error and continues the filter chain. |

# Description

JwtAuthenticationFilter is a filter class that extends OncePerRequestFilter, designed to handle JWT authentication. It validates the JWT token in the request using the injected JwtTokenProvider and CustomUserDetailsService. The core logic resides in the doFilterInternal method: it retrieves the JWT token from the request header, verifies its validity, extracts the user ID, loads user details, creates an authentication token, and finally sets it in the security context. If an exception occurs, an error log is recorded. The getJwtFromRequest method is responsible for extracting the Bearer token from the Authorization header.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| JwtAuthenticationFilter | class | The JwtAuthenticationFilter class is used to validate JWT tokens, extract user IDs, and set security context authentication information. |



## Class JwtAuthenticationFilter

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | JwtAuthenticationFilter |
| Description | The JwtAuthenticationFilter class is used to validate JWT tokens, extract user IDs, and set security context authentication information. |


### UML Class Diagram

```mermaid
classDiagram
    class JwtAuthenticationFilter {
        -LOGGER : Logger
        -tokenProvider : JwtTokenProvider
        -customUserDetailsService : CustomUserDetailsService
        +doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) void
        -getJwtFromRequest(HttpServletRequest request) String
    }

    class JwtTokenProvider {
        <<Interface>>
        +validateToken(String jwt) boolean
        +getUserIdFromJWT(String jwt) Long
    }

    class CustomUserDetailsService {
        <<Interface>>
        +loadUserById(Long userId) UserDetails
    }

    class UserDetails {
        <<Interface>>
        +getAuthorities() Collection~GrantedAuthority~
    }

    class UsernamePasswordAuthenticationToken {
        +UsernamePasswordAuthenticationToken(UserDetails principal, Object credentials, Collection~GrantedAuthority~ authorities)
        +setDetails(Object details) void
    }

    class WebAuthenticationDetailsSource {
        +buildDetails(HttpServletRequest request) WebAuthenticationDetails
    }

    class SecurityContextHolder {
        +getContext() SecurityContext
    }

    JwtAuthenticationFilter --> JwtTokenProvider : depends on
    JwtAuthenticationFilter --> CustomUserDetailsService : depends on
    CustomUserDetailsService --> UserDetails : returns
    JwtAuthenticationFilter --> UsernamePasswordAuthenticationToken : creates
    UsernamePasswordAuthenticationToken --> WebAuthenticationDetailsSource : uses
    JwtAuthenticationFilter --> SecurityContextHolder : uses
```

This code defines a JWT authentication filter `JwtAuthenticationFilter`, which inherits from `OncePerRequestFilter` and is used to perform JWT authentication on each request. The filter extracts the JWT token from the request header, validates the token's validity and retrieves the user ID through `JwtTokenProvider`, then loads user details via `CustomUserDetailsService`, and finally constructs an authentication object and sets it in the security context. The entire process involves multiple core Spring Security components, including token provision, user detail services, and authentication context management.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class JwtAuthenticationFilter"]
    B["Property: Logger LOGGER"]
    C["Property: JwtTokenProvider tokenProvider"]
    D["Property: CustomUserDetailsService customUserDetailsService"]
    E["Method: doFilterInternal"]
    F["Method: getJwtFromRequest"]
    G["Process: Obtain JWT"]
    H["Process: Validate JWT"]
    I["Process: Extract User ID"]
    J["Process: Load User Details"]
    K["Process: Create Authentication Token"]
    L["Process: Set Security Context"]
    M["Exception Handling: Log Error"]
    N["Process: Execute Filter Chain"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    E --> G["Invoke getJwtFromRequest"]
    G --> H["Verify JWT validity"]
    H -->|Valid| I["Invoke getUserIdFromJWT"]
    I --> J["Invoke loadUserById"]
    J --> K["Create UsernamePasswordAuthenticationToken"]
    K --> L["SecurityContextHolder.setAuthentication"]
    H -->|Invalid| N
    E -->|Exception| M["LOGGER.error"]
    E --> N["filterChain.doFilter"]
```

This code implements a JWT authentication filter. The main workflow includes: extracting JWT tokens from request headers, validating token authenticity, resolving user IDs, loading user details to create authentication objects, and finally setting the security context. Error logs are recorded in case of exceptions, and the filter chain continues execution regardless of authentication success. Inheriting from Spring's OncePerRequestFilter ensures single filtration per request, with core logic concentrated in the doFilterInternal method.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| LOGGER = LoggerFactory.getLogger(JwtAuthenticationFilter.class) | Logger | The class JwtAuthenticationFilter defines a static immutable logger named LOGGER for recording log information. |
| customUserDetailsService | CustomUserDetailsService | The code snippet declares a private member variable `customUserDetailsService` and utilizes the `@Autowired` annotation to achieve automatic dependency injection. |
| tokenProvider | JwtTokenProvider | The code snippet uses @Autowired to automatically inject an instance of JwtTokenProvider named tokenProvider. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| doFilterInternal | void | This is a Spring Security filter method that validates JWT tokens and sets user authentication information. It extracts the JWT from the request, validates it to obtain the user ID, loads user details, sets the authentication context, and finally proceeds with the filter chain. |
| getJwtFromRequest | String | Retrieve the JWT token from the HTTP request headers, check if the Authorization field starts with "Bearer", and return the token after removing "Bearer" if true; otherwise, return null. |




