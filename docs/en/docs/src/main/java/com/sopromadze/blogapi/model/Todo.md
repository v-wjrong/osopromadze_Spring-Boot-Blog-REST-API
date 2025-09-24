# Basic Information

|      |      |
|------|------|
| Name | Todo |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/Todo.java |
| Package Name | com.sopromadze.blogapi.model |
| Dependencies | ['com.fasterxml.jackson.annotation.JsonIgnore', 'com.sopromadze.blogapi.model.audit.UserDateAudit', 'com.sopromadze.blogapi.model.user.User', 'lombok.Data', 'lombok.EqualsAndHashCode', 'javax.persistence.Column', 'javax.persistence.Entity', 'javax.persistence.FetchType', 'javax.persistence.GeneratedValue', 'javax.persistence.GenerationType', 'javax.persistence.Id', 'javax.persistence.JoinColumn', 'javax.persistence.ManyToOne', 'javax.persistence.Table', 'javax.persistence.UniqueConstraint', 'javax.validation.constraints.NotBlank'] |
| Brief Description | This is a Todo entity class that extends UserDateAudit, containing fields for id, title, completed, and a user association, with JPA annotations defining the table structure and constraints. |

# Description

This is a Java entity class named Todo, which extends the UserDateAudit class. It maps to the `todos` table in the database and has a unique constraint on the `title` field. The class includes fields such as `id` (primary key, auto-incremented), `title` (non-null), `completed`, and `user` (many-to-one relationship with the User entity). The Lombok annotations are used to implement `equals`, `hashCode`, and getter/setter methods, while the getter method for the `user` field is marked with `JsonIgnore` to avoid JSON serialization. The class implements the `Serializable` interface and defines a `serialVersionUID`.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| Todo | class | Java entity class Todo, extending UserDateAudit, containing fields id, title, completed and user association, with JPA and Lombok annotations. |



## Class Todo

|      |      |
|------|------|
| Access Modifier | @EqualsAndHashCode(callSuper = true);@Entity;@Data;@Table(name = "todos", uniqueConstraints = { @UniqueConstraint(columnNames = { "title" }) });public |
| Type | class |
| Name | Todo |
| Description | Java entity class Todo, extending UserDateAudit, containing fields id, title, completed and user association, with JPA and Lombok annotations. |


### UML Class Diagram

```mermaid
classDiagram
    class Todo {
        -Long id
        -String title
        -Boolean completed
        -User user
        +User getUser()
    }
    class User {
        <<Entity>>
    }
    class UserDateAudit {
        <<Abstract>>
    }
    Todo --|> UserDateAudit : Inheritance
    Todo --> User : Association
```

This code defines an entity class named Todo, which inherits from the abstract class UserDateAudit and has a many-to-one association with the User class. The Todo class contains private fields such as id, title, and completed, with getter/setter and equals/hashCode methods automatically generated via Lombok annotations. As a JPA entity, it maps to the "todos" table in the database, where the title field has a unique constraint. The user field is associated with the User table via the foreign key user_id and is configured with lazy loading strategy.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class Todo"]
    B["Inherits: UserDateAudit"]
    C["Annotation: @EqualsAndHashCode(callSuper=true)"]
    D["Annotation: @Entity"]
    E["Annotation: @Data"]
    F["Annotation: @Table(name='todos', uniqueConstraints)"]
    G["Field: serialVersionUID = 1L"]
    H["Field: @Id @GeneratedValue Long id"]
    I["Field: @NotBlank @Column String title"]
    J["Field: @Column Boolean completed"]
    K["Field: @ManyToOne @JoinColumn User user"]
    L["Method: @JsonIgnore getUser()"]

    A -->|extends| B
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
```

This code defines a JPA entity class named Todo, which inherits from UserDateAudit and represents a to-do item. The class includes fields such as id, title, and completed, and establishes a @ManyToOne relationship with the User entity. Lombok annotations simplify getter/setter and equals/hashCode methods, while JPA annotations configure database mapping rules, including table name, unique constraints, and field constraints. @JsonIgnore ensures the getUser() method is ignored during JSON serialization.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| id | Long | The primary key field of an entity class uses an auto-increment strategy to generate unique IDs. |
| user | User | This code defines a many-to-one association relationship, utilizing lazy loading, and associates with the User entity through the user_id field. |
| serialVersionUID = 1L | long | Define a static constant for the serialization version number 1L. |
| title | String | The field title cannot be empty, corresponding to the database column name title, with the type String. |
| completed | Boolean | Database field mapping: completed is a boolean type, corresponding to the table column name completed. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getUser | User | Method to retrieve User object ignoring JSON serialization. |




