# Basic Information

|      |      |
|------|------|
| Name | BlogApiApplication |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/BlogApiApplication.java |
| Package Name | com.sopromadze.blogapi |
| Dependencies | ['com.sopromadze.blogapi.security.JwtAuthenticationFilter', 'org.modelmapper.ModelMapper', 'org.springframework.boot.SpringApplication', 'org.springframework.boot.autoconfigure.SpringBootApplication', 'org.springframework.boot.autoconfigure.domain.EntityScan', 'org.springframework.context.annotation.Bean', 'org.springframework.data.convert.Jsr310Converters', 'javax.annotation.PostConstruct', 'java.util.TimeZone'] |
| Brief Description | SpringBoot application main class, configuring entity scanning, JWT filter, ModelMapper, and initializing UTC timezone. |

# Description

This is the main class of a Spring Boot application used to launch the blog API service. The class is annotated with `@SpringBootApplication`, indicating it is a Spring Boot application. The `@EntityScan` annotation specifies the base package path for entity class scanning. The `main` method serves as the program entry point to start the application. The initialization method sets the default timezone to UTC. The class defines two Beans: `JwtAuthenticationFilter` for JWT authentication and `ModelMapper` for object mapping conversion.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| BlogApiApplication | class | The main class of a SpringBoot application, incorporating JWT filters, ModelMapper, and UTC timezone configuration, with entity class scanning upon startup. |



## Class BlogApiApplication

|      |      |
|------|------|
| Access Modifier | @SpringBootApplication;@EntityScan(basePackageClasses = { BlogApiApplication.class, Jsr310Converters.class });;public |
| Type | class |
| Name | BlogApiApplication |
| Description | The main class of a SpringBoot application, incorporating JWT filters, ModelMapper, and UTC timezone configuration, with entity class scanning upon startup. |


### UML Class Diagram

```mermaid
classDiagram
    class BlogApiApplication {
        +main(String[] args) void
        -init() void
        +jwtAuthenticationFilter() JwtAuthenticationFilter
        +modelMapper() ModelMapper
    }

    class JwtAuthenticationFilter {
        <<Spring Bean>>
    }

    class ModelMapper {
        <<Spring Bean>>
    }

    BlogApiApplication --> JwtAuthenticationFilter : creates
    BlogApiApplication --> ModelMapper : creates
```

This code snippet illustrates the main class `BlogApiApplication` of a Spring Boot application, which is marked as the entry point by the `@SpringBootApplication` annotation. The class defines the main method to launch the application and initializes timezone settings via `@PostConstruct`. It also exposes two Spring Beans: `JwtAuthenticationFilter` for JWT authentication filtering and `ModelMapper` for object mapping. The class diagram clearly depicts the creation relationship between the main class and the two Beans.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class BlogApiApplication"]
    B["Annotation: @SpringBootApplication"]
    C["Annotation: @EntityScan"]
    D["Main method: main(String[] args)"]
    E["Initialization method: @PostConstruct init()"]
    F["Bean method: @Bean jwtAuthenticationFilter()"]
    G["Bean method: @Bean modelMapper()"]
    H["Invocation: SpringApplication.run"]
    I["Configuration: TimeZone.setDefault"]
    J["Creation: new JwtAuthenticationFilter"]
    K["Creation: new ModelMapper"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    D --> H
    E --> I
    F --> J
    G --> K
```

This flowchart illustrates the core structure of the Spring Boot application BlogApiApplication. The class includes startup configuration annotations @SpringBootApplication and @EntityScan, defines the main method to launch the Spring application, sets the UTC timezone during initialization, and declares two key Beans: a JWT authentication filter and a model mapper. The arrows clearly depict the call chain from the class to methods and then to specific operations, reflecting the typical initialization process and dependency injection pattern of a Spring Boot application.

### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| init | void | Use the @PostConstruct annotation to set the default time zone to UTC during initialization. |
| main | void | The Java main method launches the Spring Boot application BlogApiApplication. |
| jwtAuthenticationFilter | JwtAuthenticationFilter | Define a Spring Bean that returns an instance of JwtAuthenticationFilter. |
| modelMapper | ModelMapper | Define a Spring Bean that returns a ModelMapper instance for object mapping. |




