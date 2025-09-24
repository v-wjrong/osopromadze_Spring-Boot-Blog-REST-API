# Basic Information

|      |      |
|------|------|
| Name | Geo |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/user/Geo.java |
| Package Name | com.sopromadze.blogapi.model.user |
| Dependencies | ['com.fasterxml.jackson.annotation.JsonIgnore', 'com.sopromadze.blogapi.model.audit.UserDateAudit', 'lombok.Data', 'lombok.EqualsAndHashCode', 'lombok.NoArgsConstructor', 'javax.persistence.Column', 'javax.persistence.Entity', 'javax.persistence.GeneratedValue', 'javax.persistence.GenerationType', 'javax.persistence.Id', 'javax.persistence.OneToOne', 'javax.persistence.Table', 'java.time.Instant'] |
| Brief Description | The Geo entity class inherits from UserDateAudit, contains latitude and longitude fields, has a one-to-one association with Address, and uses JPA annotations for ORM mapping, while ignoring the JSON serialization of audit fields. |

# Description

This is a Java entity class named Geo, which extends the UserDateAudit class and is used to represent geographic location information. The class utilizes Lombok annotations to simplify the code, containing fields such as id, latitude (lat), and longitude (lng), where id is an auto-incremented primary key. Geo has a one-to-one relationship with Address, linked through the address field. The class overrides the audit field methods (creator, updater, creation time, update time) from the parent class and uses @JsonIgnore to exclude these fields from serialization. It provides a no-argument constructor and a constructor with latitude and longitude parameters.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| Geo | class | The Geo entity class inherits from UserDateAudit, containing latitude and longitude fields (lat, lng), with a one-to-one association to Address. It uses JPA annotations for ORM mapping and ignores the JSON serialization of audit fields. |



## Class Geo

|      |      |
|------|------|
| Access Modifier | @EqualsAndHashCode(callSuper = true);@Entity;@Data;@NoArgsConstructor;@Table(name = "geo");public |
| Type | class |
| Name | Geo |
| Description | The Geo entity class inherits from UserDateAudit, containing latitude and longitude fields (lat, lng), with a one-to-one association to Address. It uses JPA annotations for ORM mapping and ignores the JSON serialization of audit fields. |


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
        -Long id
        -String lat
        -String lng
        -Address address
        +Geo(String lat, String lng)
        +Long getCreatedBy()
        +void setCreatedBy(Long createdBy)
        +Long getUpdatedBy()
        +void setUpdatedBy(Long updatedBy)
        +Instant getCreatedAt()
        +void setCreatedAt(Instant createdAt)
        +Instant getUpdatedAt()
        +void setUpdatedAt(Instant updatedAt)
    }

    class Address {
        // Address class not fully defined, only showing relationship
    }

    Geo --|> UserDateAudit : Inheritance
    Geo --> Address : 1-to-1 Association
```

This code defines a Geo entity class that inherits from the UserDateAudit interface, containing geographic location information (lat/lng) and forming a one-to-one association with the Address class. The Geo class implements basic functionality of a data object through Lombok annotations, while overriding the audit field access methods of the UserDateAudit interface and ignoring JSON serialization of these fields with @JsonIgnore. The class diagram clearly illustrates the inheritance relationship and inter-class associations.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class Geo"]
    B["Inheritance: UserDateAudit"]
    C["Annotations: @Entity @Data @NoArgsConstructor"]
    D["Table Mapping: @Table(name='geo')"]
    E["Property: Long id"]
    F["Property: String lat"]
    G["Property: String lng"]
    H["Association: Address address"]
    I["Constructor: Geo(String lat, String lng)"]
    J["Method Group: Override UserDateAudit's audit field methods"]

    A -->|Inherits| B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    A -.-> J
    J --> K["getCreatedBy/setCreatedBy"]
    J --> L["getUpdatedBy/setUpdatedBy"]
    J --> M["getCreatedAt/setCreatedAt"]
    J --> N["getUpdatedAt/setUpdatedAt"]
```

This flowchart illustrates the complete structure of the Geo class, an entity class utilizing Lombok annotations and JPA specifications. Key components include: inheriting from the UserDateAudit base class to obtain audit fields, declaring a persistent entity via @Entity, containing basic latitude/longitude properties (lat/lng), and a one-to-one association with Address. It specifically highlights the overriding logic for parent class audit field methods, where all overridden methods are annotated with @JsonIgnore to prevent serialization. The class structure clearly demonstrates the combined design of JPA entity and auditing functionality.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| lat | String | Database table field mapping: The lat column corresponds to the String-type lat variable. |
| id | Long | Ignore the auto-increment primary key ID field during JSON serialization. |
| address | Address | This code defines a one-to-one association relationship, where the Address entity inversely maps to the current entity through the geo attribute. |
| lng | String | Database table field mapping: lng corresponds to a private string-type variable. |
| serialVersionUID = 1L | long | Declare a private static final serial version UID 1L for class version control. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getUpdatedBy | Long | Ignore the JSON serialization updater ID retrieval method and directly return the parent class value. |
| getCreatedAt | Instant | Ignore the creation time method for JSON serialization and directly return the parent class value. |
| setCreatedAt | void | Ignore the JSON serialization of the setCreatedAt method and call the parent class method to set the creation time. |
| getUpdatedAt | Instant | Ignore the update time field for JSON serialization and directly return the parent class value. |
| setUpdatedAt | void | Override the parent class's setUpdatedAt method, using @JsonIgnore to ignore JSON serialization, with the parameter being an Instant-type updatedAt. |
| setUpdatedBy | void | Ignore the updater setting method for JSON serialization and directly call the parent class implementation. |
| setCreatedBy | void | Ignore the createdBy field setting method for JSON serialization and directly call the parent class implementation. |
| getCreatedBy | Long | Ignore the creator field in JSON serialization and directly return the parent class value. |




