# Basic Information

|      |      |
|------|------|
| Name | JwtTokenProvider |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/security/JwtTokenProvider.java |
| Package Name | com.sopromadze.blogapi.security |
| Dependencies | ['io.jsonwebtoken.Claims', 'io.jsonwebtoken.ExpiredJwtException', 'io.jsonwebtoken.Jwts', 'io.jsonwebtoken.MalformedJwtException', 'io.jsonwebtoken.SignatureAlgorithm', 'io.jsonwebtoken.SignatureException', 'io.jsonwebtoken.UnsupportedJwtException', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'org.springframework.beans.factory.annotation.Value', 'org.springframework.security.core.Authentication', 'org.springframework.stereotype.Component', 'java.util.Date'] |
| Brief Description | The JwtTokenProvider class is used to generate, parse, and validate JWT tokens, including configuration for secret keys and expiration times, and provides functionality for extracting user IDs and checking token validity. |

# Description

This is a Spring component class named JwtTokenProvider, designed to handle the generation, parsing, and validation of JWT tokens. The class reads the jwtSecret and jwtExpirationInMs parameters from the configuration file via @Value annotations. The generateToken method generates a JWT token containing the user ID, issuance time, and expiration time based on user authentication information. The getUserIdFromJWT method extracts the user ID from the token. The validateToken method verifies the token's validity, catching various exceptions and logging error messages. The entire class encapsulates the core operational functionalities of JWT tokens.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| JwtTokenProvider | class | The JwtTokenProvider class is used to generate, parse, and validate JWT tokens. It includes configurations for secret keys and expiration times, and provides functionalities for extracting user IDs and checking token validity. |



## Class JwtTokenProvider

|      |      |
|------|------|
| Access Modifier | @Component;public |
| Type | class |
| Name | JwtTokenProvider |
| Description | The JwtTokenProvider class is used to generate, parse, and validate JWT tokens. It includes configurations for secret keys and expiration times, and provides functionalities for extracting user IDs and checking token validity. |


### UML Class Diagram

```mermaid
classDiagram
    class JwtTokenProvider {
        -Logger LOGGER
        -String jwtSecret
        -int jwtExpirationInMs
        +generateToken(Authentication authentication) String
        +getUserIdFromJWT(String token) Long
        +validateToken(String authToken) boolean
    }

    class UserPrincipal {
        <<Interface>>
        +getId() Long
    }

    class Authentication {
        <<Interface>>
        +getPrincipal() Object
    }

    class Jwts {
        +builder() JwtBuilder
        +parser() JwtParser
    }

    class JwtBuilder {
        +setSubject(String sub) JwtBuilder
        +setIssuedAt(Date date) JwtBuilder
        +setExpiration(Date date) JwtBuilder
        +signWith(SignatureAlgorithm alg, String key) JwtBuilder
        +compact() String
    }

    class JwtParser {
        +setSigningKey(String key) JwtParser
        +parseClaimsJws(String token) Jws~Claims~
    }

    class Claims {
        +getSubject() String
    }

    JwtTokenProvider --> UserPrincipal : Dependency
    JwtTokenProvider --> Authentication : Dependency
    JwtTokenProvider --> Jwts : Dependency
    Jwts --> JwtBuilder : Creates
    Jwts --> JwtParser : Creates
    JwtParser --> Claims : Parses to generate
```

This code implements a JWT token provider with functionalities for token generation, user ID extraction, and token validation. The class diagram illustrates the interaction between JwtTokenProvider and Spring Security's Authentication interface, UserPrincipal, as well as the token construction/parsing process via JJWT library's Jwts utility class. Core dependencies include JwtBuilder for token construction, JwtParser for claims resolution, and Claims object for subject retrieval. The validation method handles 5 exception scenarios with logging.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class JwtTokenProvider"]
    B["Property: Logger LOGGER"]
    C["Property: String jwtSecret"]
    D["Property: int jwtExpirationInMs"]
    E["Method: generateToken(Authentication authentication)"]
    F["Method: getUserIdFromJWT(String token)"]
    G["Method: validateToken(String authToken)"]
    H["Sub-process: Generate JWT"]
    I["Sub-process: Parse JWT"]
    J["Sub-process: Validate JWT"]
    K["Exception Handling: SignatureException etc."]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    E --> H
    F --> I
    G --> J
    J --> K
```

This code represents a JWT token provider class, whose primary functionalities include generating JWT tokens, extracting user IDs from tokens, and validating token authenticity. The flowchart illustrates the core structure of the class and the invocation relationships of its main methods, encompassing property definitions, token generation flow, parsing flow, and validation flow—where the validation flow includes detailed exception handling branches. The class is marked as a component via Spring's @Component annotation and injects secret key and expiration time parameters from configuration.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| jwtSecret | String | The code snippet defines a private String variable jwtSecret, whose value is dynamically injected from the configuration property app.jwtSecret via Spring's @Value annotation. |
| jwtExpirationInMs | int | The code defines a private integer variable jwtExpirationInMs, whose value is injected from the app.jwtExpirationInMs property in the configuration file via Spring's @Value annotation. |
| LOGGER = LoggerFactory.getLogger(JwtTokenProvider.class) | Logger | The JwtTokenProvider class declares a static immutable logger instance. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| generateToken | String | This method generates a JWT token based on user authentication information, containing the user ID, issuance time, expiration time, and is signed using the HS512 algorithm and a secret key. |
| getUserIdFromJWT | Long | Parse the JWT token to obtain the user ID, verify the signature using the secret key, and extract the subject field to convert it into a long integer for return. |
| validateToken | boolean | Verify the validity of the JWT token, returning true if successful, or logging the error and returning false if failed. Handle exceptions such as invalid signature, malformed format, expiration, unsupported tokens, and empty claims. |




