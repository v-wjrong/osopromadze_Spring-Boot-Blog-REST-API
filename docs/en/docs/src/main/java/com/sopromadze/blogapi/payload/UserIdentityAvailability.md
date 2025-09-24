# Basic Information

|      |      |
|------|------|
| Name | UserIdentityAvailability |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/UserIdentityAvailability.java |
| Package Name | com.sopromadze.blogapi.payload |
| Dependencies | ['lombok.AllArgsConstructor', 'lombok.Data'] |
| Brief Description | This is a Java class UserIdentityAvailability, utilizing Lombok annotations @Data and @AllArgsConstructor, containing a boolean field 'available' to indicate availability. |

# Description

This is a Java class named UserIdentityAvailability, utilizing Lombok library's @Data and @AllArgsConstructor annotations. The class contains a boolean field called available, indicating whether the user identity is available. The @Data annotation automatically generates getter, setter, toString methods, etc., while @AllArgsConstructor generates a constructor with all parameters.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| UserIdentityAvailability | class | The class `UserIdentityAvailability` is annotated with `@Data` and `@AllArgsConstructor`, containing a boolean field `available` that indicates the availability of the user identity. |



## Class UserIdentityAvailability

|      |      |
|------|------|
| Access Modifier | @Data;@AllArgsConstructor;public |
| Type | class |
| Name | UserIdentityAvailability |
| Description | The class `UserIdentityAvailability` is annotated with `@Data` and `@AllArgsConstructor`, containing a boolean field `available` that indicates the availability of the user identity. |


### UML Class Diagram

```mermaid
classDiagram
    class UserIdentityAvailability {
        -Boolean available
        +UserIdentityAvailability(Boolean available)
        +Boolean getAvailable()
        +void setAvailable(Boolean available)
        +boolean equals(Object o)
        +int hashCode()
        +String toString()
    }
```

This class diagram illustrates a simple `UserIdentityAvailability` class that utilizes Lombok annotations to automatically generate getters/setters, constructors, equals/hashCode, and toString methods. The class contains a single private Boolean field `available`, which indicates the availability status of a user identity. Through the @Data and @AllArgsConstructor annotations, it simplifies the writing of Java boilerplate code, resulting in a more concise class structure.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class UserIdentityAvailability"]
    B["Annotation: @Data"]
    C["Annotation: @AllArgsConstructor"]
    D["Field: Boolean available"]
    E["Auto-generated method: getAvailable()"]
    F["Auto-generated method: setAvailable()"]
    G["Auto-generated method: equals()"]
    H["Auto-generated method: hashCode()"]
    I["Auto-generated method: toString()"]
    J["Auto-generated constructor: UserIdentityAvailability(Boolean available)"]

    A --> B
    A --> C
    A --> D
    B --> E
    B --> F
    B --> G
    B --> H
    B --> I
    C --> J
```

This code defines a UserIdentityAvailability class using Lombok annotations, where @Data auto-generates getter/setter, equals, hashCode, and toString methods, and @AllArgsConstructor generates a full-parameter constructor. The core functionality is to encapsulate a Boolean-type available field for representing user identity availability status. The flowchart illustrates the class structure and its relationships with Lombok's auto-generated methods.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| available | Boolean | The boolean field 'available' indicates the status of availability. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|




