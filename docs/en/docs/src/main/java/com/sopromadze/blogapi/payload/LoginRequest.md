# Basic Information

|      |      |
|------|------|
| Name | LoginRequest |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/LoginRequest.java |
| Package Name | com.sopromadze.blogapi.payload |
| Dependencies | ['lombok.Data', 'javax.validation.constraints.NotBlank'] |
| Brief Description | Login request class, containing username or email and password fields, all of which cannot be empty. |

# Description

The content defines a Java class named LoginRequest, which is used to handle login request data. The class contains two mandatory fields: usernameOrEmail represents the username or email address, and password represents the password. Both fields are annotated with @NotBlank to ensure the input values cannot be empty or contain only whitespace characters. The class-level @Data annotation indicates that this is a POJO class with automatically generated getter, setter, and other methods. The entire structure concisely describes the basic data model required for the login functionality.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| LoginRequest | class | Login request class, containing username or email and password fields, all of which are non-nullable. |



## Class LoginRequest

|      |      |
|------|------|
| Access Modifier | @Data;public |
| Type | class |
| Name | LoginRequest |
| Description | Login request class, containing username or email and password fields, all of which are non-nullable. |


### UML Class Diagram

```mermaid
classDiagram
    class LoginRequest {
        -String usernameOrEmail
        -String password
        +String getUsernameOrEmail()
        +void setUsernameOrEmail(String usernameOrEmail)
        +String getPassword()
        +void setPassword(String password)
        +boolean equals(Object o)
        +int hashCode()
        +String toString()
    }
    <<Data>> LoginRequest
```

This code defines a Data Transfer Object (DTO) named `LoginRequest`, which uses Lombok's `@Data` annotation to automatically generate getter/setter methods, as well as `equals`, `hashCode`, and `toString` methods. The class contains two private fields: `usernameOrEmail` and `password`, each annotated with `@NotBlank` to enforce non-null validation. This design is used to encapsulate user login credential information and is suitable for receiving JSON data as a controller parameter in frameworks like Spring.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class LoginRequest"]
    B["Annotation: @Data"]
    C["Field: @NotBlank String usernameOrEmail"]
    D["Field: @NotBlank String password"]
    
    A --> B
    A --> C
    A --> D
```

This flowchart illustrates the structure of the `LoginRequest` class, which is a POJO class annotated with Lombok's `@Data`. It contains two string fields with `@NotBlank` validation annotations: `usernameOrEmail` and `password`. The `@Data` annotation automatically generates getters, setters, toString() method, etc., while `@NotBlank` ensures the field values are neither empty nor blank. The entire class is designed to encapsulate user credential data for login requests.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| password | String | Password field, non-null validation. |
| usernameOrEmail | String | The field usernameOrEmail cannot be empty, used to store the username or email. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|




