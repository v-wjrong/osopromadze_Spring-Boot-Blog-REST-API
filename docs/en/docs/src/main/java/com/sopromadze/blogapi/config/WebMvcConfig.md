# Basic Information

|      |      |
|------|------|
| Name | WebMvcConfig |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/config/WebMvcConfig.java |
| Package Name | com.sopromadze.blogapi.config |
| Dependencies | ['org.springframework.beans.factory.annotation.Value', 'org.springframework.context.annotation.Configuration', 'org.springframework.web.servlet.config.annotation.CorsRegistry', 'org.springframework.web.servlet.config.annotation.WebMvcConfigurer'] |
| Brief Description | Configuration class implements cross-origin settings, allowing specified origins for GET, POST, PUT, DELETE requests, with all headers open and caching for 3600 seconds. |

# Description

This is a Spring MVC configuration class designed to set up Cross-Origin Resource Sharing (CORS) rules. The class implements the WebMvcConfigurer interface and injects the allowed origin addresses via the @Value annotation. In the addCorsMappings method, it configures global CORS rules: allowing all paths (/**), using the injected origin addresses, supporting GET, POST, PUT, and DELETE methods, permitting all request headers, and setting the preflight request cache duration to 3600 seconds.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| WebMvcConfig | class | Java configuration class implements cross-origin request settings, allowing specified origins for GET, POST, PUT, DELETE requests, with all headers open and cached for 1 hour. |



## Class WebMvcConfig

|      |      |
|------|------|
| Access Modifier | @Configuration;public |
| Type | class |
| Name | WebMvcConfig |
| Description | Java configuration class implements cross-origin request settings, allowing specified origins for GET, POST, PUT, DELETE requests, with all headers open and cached for 1 hour. |


### UML Class Diagram

```mermaid
classDiagram
    class WebMvcConfig {
        -String allowedOrigins
        +addCorsMappings(CorsRegistry registry) void
    }
    class CorsRegistry {
        +addMapping(String pathPattern) CorsRegistration
    }
    class CorsRegistration {
        +allowedOrigins(String... origins) CorsRegistration
        +allowedMethods(String... methods) CorsRegistration
        +allowedHeaders(String... headers) CorsRegistration
        +maxAge(long maxAge) CorsRegistration
    }
    class WebMvcConfigurer {
        <<Interface>>
        +addCorsMappings(CorsRegistry registry) void
    }

    WebMvcConfig --> CorsRegistry : uses
    WebMvcConfig ..|> WebMvcConfigurer : implements
    CorsRegistry --> CorsRegistration : creates
```

Class diagram description: This diagram illustrates the class structure for CORS configuration in Spring MVC. WebMvcConfig implements the WebMvcConfigurer interface and configures CORS rules by injecting CorsRegistry. The core class CorsRegistry creates CorsRegistration objects, whose methods are chained to set allowed origins, methods, headers, and cache duration. The design modularly reflects Spring's support for CORS.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class WebMvcConfig"]
    B["Property: String allowedOrigins"]
    C["Method: addCorsMappings(CorsRegistry registry)"]
    D["Constant: MAX_AGE_SECS = 3600"]
    E["Configure CORS: registry.addMapping('/**')"]
    F["Set allowed origins: allowedOrigins(allowedOrigins)"]
    G["Set allowed methods: 'GET','POST','PUT','DELETE'"]
    H["Set allowed headers: allowedHeaders('*')"]
    I["Set cache duration: maxAge(MAX_AGE_SECS)"]

    A --> B
    A --> C
    C --> D
    C --> E
    E --> F
    E --> G
    E --> H
    E --> I
```

This code represents a Spring MVC configuration class for setting Cross-Origin Resource Sharing (CORS) rules. The flowchart illustrates the complete process from class structure to specific configurations: First, the allowed origin addresses are injected via @Value, then the addCorsMappings method defines the maximum cache duration and configures CORS rules, including permitted HTTP methods, request headers, and cache duration. This configuration applies to all paths (/**) with a validity period of 3600 seconds.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| allowedOrigins | String | The code defines a private String variable named allowedOrigins, whose value is injected from the configuration item cors.allowedOrings via the @Value annotation. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| addCorsMappings | void | This method configures CORS cross-origin support, allowing GET, POST, PUT, and DELETE requests from specified origins, all request headers, with a cache duration of 3600 seconds. |




