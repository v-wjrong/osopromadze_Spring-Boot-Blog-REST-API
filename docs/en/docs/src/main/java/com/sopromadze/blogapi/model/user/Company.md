# Basic Information

|      |      |
|------|------|
| Name | Company |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/user/Company.java |
| Package Name | com.sopromadze.blogapi.model.user |
| Dependencies | ['com.fasterxml.jackson.annotation.JsonIgnore', 'com.sopromadze.blogapi.model.audit.UserDateAudit', 'lombok.Data', 'lombok.EqualsAndHashCode', 'lombok.NoArgsConstructor', 'javax.persistence.Column', 'javax.persistence.Entity', 'javax.persistence.GeneratedValue', 'javax.persistence.GenerationType', 'javax.persistence.Id', 'javax.persistence.OneToOne', 'javax.persistence.Table', 'java.time.Instant'] |
| Brief Description | Java entity class Company, inheriting from UserDateAudit, contains fields: id, name, catchPhrase, bs, with a one-to-one association to User, using Lombok annotations to simplify code. |

# Description

This is a Java class named Company, which extends the UserDateAudit class and represents a company entity. The class is marked as a database entity using JPA annotations, corresponding to the table named "company." It includes fields such as id, name, catchPhrase, and bs, where id is the primary key and auto-incremented. It has a one-to-one relationship with the User class. The class provides a no-argument constructor and a parameterized constructor. It overrides the equals and hashCode methods and inherits the audit fields (createdBy, updatedBy, createdAt, updatedAt) from the parent class, but these fields are marked with @JsonIgnore to avoid serialization. Lombok annotations are used on the class to simplify the code.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| Company | class | Java entity class Company, inherits from UserDateAudit, contains fields: id, name, catchPhrase, bs, has a one-to-one association with User, uses Lombok annotations to simplify code. |



## Class Company

|      |      |
|------|------|
| Access Modifier | @EqualsAndHashCode(callSuper = true);@Entity;@Data;@NoArgsConstructor;@Table(name = "company");public |
| Type | class |
| Name | Company |
| Description | Java entity class Company, inherits from UserDateAudit, contains fields: id, name, catchPhrase, bs, has a one-to-one association with User, uses Lombok annotations to simplify code. |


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

    class Company {
        -Long id
        -String name
        -String catchPhrase
        -String bs
        -User user
        +Company(String name, String catchPhrase, String bs)
        +Long getId()
        +void setId(Long id)
        +Long getCreatedBy()
        +void setCreatedBy(Long createdBy)
        +Long getUpdatedBy()
        +void setUpdatedBy(Long updatedBy)
        +Instant getCreatedAt()
        +void setCreatedAt(Instant createdAt)
        +Instant getUpdatedAt()
        +void setUpdatedAt(Instant updatedAt)
    }

    class User {
        // Relationship placeholder
    }

    Company --|> UserDateAudit : Inheritance
    Company --> User : 1..1
```

Class Diagram Description: This diagram illustrates the core entity relationships in a company management system. The Company class inherits from the UserDateAudit interface, implementing common audit field management with basic attributes such as id, name, and catchphrase. It establishes a one-to-one association with the User class. All audit field methods are annotated with @JsonIgnore, indicating these fields are excluded from JSON serialization. The class structure demonstrates a typical integration of JPA entities with auditing functionality.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class Company"]
    B["Inheritance: UserDateAudit"]
    C["Annotations: @Entity @Data @NoArgsConstructor"]
    D["Table mapping: @Table(name='company')"]
    E["Field: Long id @Id"]
    F["Field: String name @Column"]
    G["Field: String catchPhrase @Column"]
    H["Field: String bs @Column"]
    I["Association: User user @OneToOne"]
    J["Constructor: Company(String name, String catchPhrase, String bs)"]
    K["Method: getId/setId @JsonIgnore"]
    L["Overridden method: getCreatedBy/setCreatedBy @JsonIgnore"]
    M["Overridden method: getUpdatedBy/setUpdatedBy @JsonIgnore"]
    N["Overridden method: getCreatedAt/setCreatedAt @JsonIgnore"]
    O["Overridden method: getUpdatedAt/setUpdatedAt @JsonIgnore"]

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
```

This flowchart illustrates the complete structure of the Company class, including its inheritance relationship, JPA entity annotations, database table mapping, field definitions, and association with User. It particularly highlights methods annotated with @JsonIgnore and overridden audit field methods inherited from UserDateAudit, demonstrating the entity class's dual capabilities of data persistence and JSON serialization control. All arrows clearly indicate the membership relationship between class components and the main class body.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| user | User | One-to-one association, where the association relationship is maintained by the `company` attribute of `User`. |
| name | String | Database field mapping: the name column corresponds to the private string variable name. |
| serialVersionUID = 1L | long | Declare a static final serial version UID 1L for class version control. |
| catchPhrase | String | Database field mapping: The private string-type variable `catchPhrase` corresponds to the column name `catch_phrase` in the table. |
| id | Long | The primary key field of an entity class uses an auto-increment strategy to generate unique IDs. |
| bs | String | Database table field mapping, column name "bs", type String, private variable bs. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| setCreatedAt | void | Ignore the createdAt property setter for JSON serialization and invoke the parent class implementation. |
| setId | void | Methods for setting object ID: assign the parameter id to the id property of the current object. |
| getCreatedBy | Long | Ignore the creator ID retrieval method for JSON serialization and directly invoke the parent class implementation. |
| getId | Long | Ignore the JSON serialized ID retrieval method and return a long integer ID. |
| setUpdatedBy | void | This method uses the @JsonIgnore annotation to ignore JSON serialization, overrides the setUpdatedBy method, and invokes the parent class implementation. |
| getCreatedAt | Instant | Ignore the creation time method for JSON serialization and directly return the parent class value. |
| setCreatedBy | void | Ignore the creator setter method for JSON serialization and invoke the parent class implementation. |
| getUpdatedBy | Long | Ignore the updater ID retrieval method for JSON serialization and directly invoke the parent class implementation. |
| getUpdatedAt | Instant | Ignore the update time method for JSON serialization and directly return the parent class value. |
| setUpdatedAt | void | Ignore the update time setting method for JSON serialization and call the parent class implementation. |




