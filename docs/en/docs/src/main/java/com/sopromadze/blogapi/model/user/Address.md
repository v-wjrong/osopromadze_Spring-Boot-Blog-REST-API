# Basic Information

|      |      |
|------|------|
| Name | Address |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/user/Address.java |
| Package Name | com.sopromadze.blogapi.model.user |
| Dependencies | ['com.fasterxml.jackson.annotation.JsonIgnore', 'com.sopromadze.blogapi.model.audit.UserDateAudit', 'lombok.AllArgsConstructor', 'lombok.Data', 'lombok.EqualsAndHashCode', 'lombok.NoArgsConstructor', 'javax.persistence.CascadeType', 'javax.persistence.Column', 'javax.persistence.Entity', 'javax.persistence.GeneratedValue', 'javax.persistence.GenerationType', 'javax.persistence.Id', 'javax.persistence.JoinColumn', 'javax.persistence.OneToOne', 'javax.persistence.Table', 'java.time.Instant'] |
| Brief Description | This is a Java entity class Address, which extends UserDateAudit. It includes fields such as street, suite, city, and zip code, and has a one-to-one relationship with Geo and User. Lombok is used to simplify the code, and the JSON serialization of audit fields is ignored. |

# Description

This is a Java entity class named Address, which extends the UserDateAudit class and is used to represent address information. The class utilizes Lombok annotations to simplify the code, containing fields such as id, street, suite, city, postal code, etc., and establishes a one-to-one relationship with the Geo entity class. It also forms a reverse one-to-one relationship with the User entity class. The class overrides multiple parent class methods and adds the @JsonIgnore annotation to avoid exposing sensitive information during serialization. It provides a no-argument constructor and a parameterized constructor for creating address objects.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| Address | class | The Address class inherits from UserDateAudit, containing fields for street, suite, city, postal code, and geographic information. It has a one-to-one association with User and uses JPA annotations for ORM mapping. |



## Class Address

|      |      |
|------|------|
| Access Modifier | @EqualsAndHashCode(callSuper = true);@Entity;@Data;@NoArgsConstructor;@Table(name = "address");public |
| Type | class |
| Name | Address |
| Description | The Address class inherits from UserDateAudit, containing fields for street, suite, city, postal code, and geographic information. It has a one-to-one association with User and uses JPA annotations for ORM mapping. |


### UML Class Diagram

```mermaid
classDiagram
    class UserDateAudit {
        <<Interface>>
        +Long getCreatedBy()
        +void setCreatedBy(Long createdBy)
        +Long getUpdatedBy()
        +void setUpdatedBy(Long updatedBy)
        +Instant getCreatedAt()
        +void setCreatedAt(Instant createdAt)
        +Instant getUpdatedAt()
        +void setUpdatedAt(Instant updatedAt)
    }

    class Geo {
        // Geo class not fully defined, only for association reference
    }

    class User {
        // User class not fully defined, only for association reference
    }

    class Address {
        -Long id
        -String street
        -String suite
        -String city
        -String zipcode
        -Geo geo
        -User user
        +Address(String street, String suite, String city, String zipcode, Geo geo)
        +Long getId()
        +String getStreet()
        +String getSuite()
        +String getCity()
        +String getZipcode()
        +Geo getGeo()
        +User getUser()
        // Following methods inherited from UserDateAudit and marked with @JsonIgnore
        +Long getCreatedBy()
        +void setCreatedBy(Long createdBy)
        +Long getUpdatedBy()
        +void setUpdatedBy(Long updatedBy)
        +Instant getCreatedAt()
        +void setCreatedAt(Instant createdAt)
        +Instant getUpdatedAt()
        +void setUpdatedAt(Instant updatedAt)
    }

    Address --|> UserDateAudit : Inheritance
    Address --> Geo : 1-to-1 Association
    Address --> User : 1-to-1 Inverse Association
```

Class diagram description: The Address class inherits from the UserDateAudit interface, containing basic address fields (street, city, etc.) and a one-to-one association with Geo, while forming an inverse one-to-one association with the User class. Lombok annotations simplify getter/setter methods, and audit field methods from UserDateAudit are overridden, all marked with @JsonIgnore to avoid serialization. This design demonstrates the combination of JPA entities with auditing functionality.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class Address"]
    B["Inherits: UserDateAudit"]
    C["Annotations: @Entity @Data"]
    D["Field: Long id"]
    E["Field: String street"]
    F["Field: String suite"]
    G["Field: String city"]
    H["Field: String zipcode"]
    I["Association: Geo geo"]
    J["Association: User user"]
    K["Constructor: Address(String, String, String, String, Geo)"]
    L["Method: Long getId()"]
    M["Overridden methods: getCreatedBy/setCreatedBy"]
    N["Overridden methods: getUpdatedBy/setUpdatedBy"]
    O["Overridden methods: getCreatedAt/setCreatedAt"]
    P["Overridden methods: getUpdatedAt/setUpdatedAt"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    A --> J
    A --> K
    A --> L
    A --> M
    A --> N
    A --> O
    A --> P
```

This flowchart illustrates the complete structure of the Address class, a JPA entity inheriting from UserDateAudit. The class contains basic address fields (street/suite/city/zipcode), a one-to-one association with Geo, a bidirectional mapping to User, and overridden audit field access methods with @JsonIgnore annotations. All fields are annotated with JPA persistence markers while inheriting parent class auditing capabilities, demonstrating the combined use of Spring Data JPA entities and Lombok annotations.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| user | User | One-to-one mapping relationship, maintained by the address attribute of the User object. |
| zipcode | String | Database field mapping: zipcode corresponds to the private string variable zipcode. |
| id | Long | The code defines an auto-incrementing primary key field 'id', which is generated using the database's auto-increment strategy. |
| city | String | Database table field mapping: city corresponds to the private string variable city. |
| suite | String | The entity class field `suite` corresponds to the database column name `suite` and is of type `String`. |
| street | String | Database table field mapping: street corresponds to the private string variable street. |
| geo | Geo | One-to-one association, cascade all operations, foreign key column as geo_id, associated with Geo entity. |
| serialVersionUID = 1L | long | Define the serial version UID as 1L to ensure class version compatibility. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getId | Long | Methods for obtaining IDs that ignore JSON serialization. |
| setUpdatedBy | void | Ignore the updater setting method for JSON serialization and directly call the parent class implementation. |
| getUpdatedBy | Long | Ignore the updater ID retrieval method for JSON serialization and directly call the parent class implementation. |
| setCreatedBy | void | Ignore the creator setter method for JSON serialization and directly invoke the parent class implementation. |
| getCreatedBy | Long | The code snippet uses the @JsonIgnore annotation to ignore the return value of the parent class's getCreatedBy method, preventing the field from being included during JSON serialization. |
| getCreatedAt | Instant | Ignore the creation time method for JSON serialization and directly return the parent class value. |
| setCreatedAt | void | Ignore the createdAt property setter method for JSON serialization and invoke the parent class implementation. |
| getUpdatedAt | Instant | Ignore the update time field for JSON serialization and directly return the parent class value. |
| setUpdatedAt | void | The code snippet defines a method marked with the @JsonIgnore annotation, which overrides the parent class's setUpdatedAt method to set the update time without participating in JSON serialization. |




