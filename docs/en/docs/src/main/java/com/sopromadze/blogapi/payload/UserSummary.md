# Basic Information

|      |      |
|------|------|
| Name | UserSummary |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/UserSummary.java |
| Package Name | com.sopromadze.blogapi.payload |
| Dependencies | ['lombok.AllArgsConstructor', 'lombok.Data'] |
| Brief Description | The UserSummary class includes fields for user ID, username, last name, and first name, utilizing Lombok annotations to simplify the code. |

# Description

This is a Java class named UserSummary, which utilizes the @Data and @AllArgsConstructor annotations from the Lombok library. The class contains four private attributes: id (Long type), username (String type), firstName (String type), and lastName (String type). These annotations automatically generate getter, setter, equals, hashCode, toString methods, as well as a full-parameter constructor.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| UserSummary | class | The UserSummary class contains fields for user ID, username, last name, and first name, using Lombok annotations to simplify the code. |



## Class UserSummary

|      |      |
|------|------|
| Access Modifier | @Data;@AllArgsConstructor;public |
| Type | class |
| Name | UserSummary |
| Description | The UserSummary class contains fields for user ID, username, last name, and first name, using Lombok annotations to simplify the code. |


### UML Class Diagram

```mermaid
classDiagram
    class UserSummary {
        -Long id
        -String username
        -String firstName
        -String lastName
        <<Data>>
        <<AllArgsConstructor>>
    }
```

This code defines a class named UserSummary, utilizing Lombok's @Data and @AllArgsConstructor annotations. The class contains four private fields: id (Long type), username (String type), firstName (String type), and lastName (String type). The @Data annotation automatically generates getter, setter, equals, hashCode, and toString methods, while @AllArgsConstructor creates a constructor with all fields. This class is typically used to represent user summary information and is suitable for DTO (Data Transfer Object) scenarios.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class UserSummary"]
    B["Attribute: Long id"]
    C["Attribute: String username"]
    D["Attribute: String firstName"]
    E["Attribute: String lastName"]
    F["Lombok Annotation: @Data"]
    G["Lombok Annotation: @AllArgsConstructor"]

    A --> B
    A --> C
    A --> D
    A --> E
    A -.-> F
    A -.-> G
```

This flowchart illustrates the structure of the `UserSummary` class, which contains four private attributes (id, username, firstName, lastName) and two Lombok annotations (@Data and @AllArgsConstructor). The @Data annotation automatically generates getter, setter, equals, hashCode, and toString methods, while @AllArgsConstructor generates a full-parameter constructor. Solid arrows indicate direct associations between the class and its attributes, whereas dashed arrows represent indirect associations between the class and annotations.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| username | String | Declare a private string variable username. |
| id | Long | Private long integer ID field. |
| firstName | String | Declare a private string variable firstName. |
| lastName | String | Declare a private string variable lastName. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|




