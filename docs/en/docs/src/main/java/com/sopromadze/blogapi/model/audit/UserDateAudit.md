# Basic Information

|      |      |
|------|------|
| Name | UserDateAudit |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/audit/UserDateAudit.java |
| Package Name | com.sopromadze.blogapi.model.audit |
| Dependencies | ['com.fasterxml.jackson.annotation.JsonIgnoreProperties', 'lombok.Data', 'lombok.EqualsAndHashCode', 'org.springframework.data.annotation.CreatedBy', 'org.springframework.data.annotation.LastModifiedBy', 'javax.persistence.Column', 'javax.persistence.MappedSuperclass'] |
| Brief Description | The abstract class `UserDateAudit` extends `DateAudit`, uses Lombok annotations to simplify code, and includes creator and updater fields. These two fields are ignored during JSON serialization but allowed for deserialization. |

# Description

This code defines an abstract class named `UserDateAudit`, which extends the `DateAudit` class. It uses the Lombok annotation `@Data` to automatically generate getters, setters, and other methods, while `@EqualsAndHashCode` ensures the inclusion of parent class fields in the `equals` and `hashCode` methods. The class is annotated with `@MappedSuperclass`, indicating it serves as a base class for JPA entities. Through `@JsonIgnoreProperties`, it excludes the `createdBy` and `updatedBy` fields from serialization but allows deserialization. The class includes two fields: `createdBy` and `updatedBy`, annotated with `@CreatedBy` and `@LastModifiedBy` respectively, representing the creator and last modifier user IDs, with the `createdBy` field configured as non-updatable. The class implements the `Serializable` interface and defines a `serialVersionUID`.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| UserDateAudit | class | The abstract class UserDateAudit extends DateAudit, utilizes Lombok annotations to implement data methods, and includes fields for created and updated by users, while ignoring certain JSON properties. |



## Class UserDateAudit

|      |      |
|------|------|
| Access Modifier | @EqualsAndHashCode(callSuper = true);@MappedSuperclass;@Data;@JsonIgnoreProperties(;		value = { "createdBY", "updatedBy" },;		allowGetters = true;);public abstract |
| Type | class |
| Name | UserDateAudit |
| Description | The abstract class UserDateAudit extends DateAudit, utilizes Lombok annotations to implement data methods, and includes fields for created and updated by users, while ignoring certain JSON properties. |


### UML Class Diagram

```mermaid
classDiagram
    class DateAudit {
        <<Abstract>>
        // Base audit timestamp fields class
    }

    class UserDateAudit {
        <<Abstract>>
        -Long createdBy
        -Long updatedBy
        ~static final long serialVersionUID
        // Extends user operation auditing functionality
    }

    DateAudit <|-- UserDateAudit : Inheritance
    UserDateAudit --> "@CreatedBy" : Uses
    UserDateAudit --> "@LastModifiedBy" : Uses
```

Class diagram description:  
UserDateAudit is an abstract class that inherits from the base DateAudit class, extending user operation auditing functionality. It contains two private fields, createdBy and updatedBy, which automatically record creators and modifiers through JPA's @CreatedBy and @LastModifiedBy annotations respectively. The class is annotated with Lombok's @Data, @EqualsAndHashCode, etc., and configured with JSON serialization rules. This design implements standardized storage of audit information, suitable for business scenarios requiring operator tracking.


### Internal Method Call Graph

```mermaid
graph TD
    A["Abstract Class UserDateAudit"]
    B["Inherits From: DateAudit"]
    C["Annotation: @EqualsAndHashCode(callSuper=true)"]
    D["Annotation: @MappedSuperclass"]
    E["Annotation: @Data"]
    F["Annotation: @JsonIgnoreProperties"]
    G["Field: Long createdBy"]
    H["Field: Long updatedBy"]
    I["Constant: serialVersionUID=1L"]

    A -->|Inheritance| B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    G -->|Annotation| J["@CreatedBy"]
    G -->|Annotation| K["@Column(updatable=false)"]
    H -->|Annotation| L["@LastModifiedBy"]
```

This flowchart illustrates the structure of the abstract class UserDateAudit, which inherits from the DateAudit class and contains two audit fields: createdBy and updatedBy. The class is annotated with Lombok's @Data and @EqualsAndHashCode annotations, JPA's @MappedSuperclass annotation, and Jackson's @JsonIgnoreProperties annotation. The createdBy field is marked as non-updatable (@Column) and automatically populated with the creator (@CreatedBy), while the updatedBy field is marked with the last modifier (@LastModifiedBy). The entire class implements the Serializable interface and defines the version number serialVersionUID.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| createdBy | Long | Field createdBy, type Long, non-updatable, records creator information. |
| serialVersionUID = 1L | long | Declare a private static final serial version UID 1L for class version control. |
| updatedBy | Long | The field updatedBy records the ID of the last modifier, with a type of Long. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|




