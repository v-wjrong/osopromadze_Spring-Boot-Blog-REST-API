# Basic Information

|      |      |
|------|------|
| Name | Album |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/Album.java |
| Package Name | com.sopromadze.blogapi.model |
| Dependencies | ['com.fasterxml.jackson.annotation.JsonIgnore', 'com.sopromadze.blogapi.model.audit.UserDateAudit', 'com.sopromadze.blogapi.model.user.User', 'lombok.Data', 'lombok.EqualsAndHashCode', 'javax.persistence.CascadeType', 'javax.persistence.Column', 'javax.persistence.Entity', 'javax.persistence.FetchType', 'javax.persistence.GeneratedValue', 'javax.persistence.GenerationType', 'javax.persistence.Id', 'javax.persistence.JoinColumn', 'javax.persistence.ManyToOne', 'javax.persistence.OneToMany', 'javax.persistence.Table', 'javax.persistence.UniqueConstraint', 'javax.validation.constraints.NotBlank', 'java.util.ArrayList', 'java.util.Collections', 'java.util.List'] |
| Brief Description | Java entity class Album, inheriting from UserDateAudit, includes fields such as id, title, user, and photo. It uses JPA annotations to define table relationships and constraints, with title being unique, supporting lazy loading and cascade operations. |

# Description

This is a Java class named Album, mapped to the albums table in the database, with a unique constraint ensuring the uniqueness of the title field. The class inherits from UserDateAudit and includes fields such as id (auto-incremented primary key), title (non-null), user (many-to-one association with the User class), and photo (one-to-many association with the Photo class, with cascade operations and orphan removal). The getUser method is ignored via @JsonIgnore, getPhoto returns an unmodifiable copy, and setPhoto sets an unmodifiable list.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| Album | class | Java entity class Album, containing id, title, user, and photo fields, uses JPA annotations to define the mapping relationship with the database table albums, supporting cascade operations and immutable lists. |



## Class Album

|      |      |
|------|------|
| Access Modifier | @EqualsAndHashCode(callSuper = true);@Entity;@Data;@Table(name = "albums", uniqueConstraints = { @UniqueConstraint(columnNames = { "title" }) });public |
| Type | class |
| Name | Album |
| Description | Java entity class Album, containing id, title, user, and photo fields, uses JPA annotations to define the mapping relationship with the database table albums, supporting cascade operations and immutable lists. |


### UML Class Diagram

```mermaid
classDiagram
    class UserDateAudit {
        <<Abstract>>
    }
    
    class Album {
        -Long id
        -String title
        -User user
        -List~Photo~ photo
        +Album()
        +User getUser()
        +List~Photo~ getPhoto()
        +void setPhoto(List~Photo~ photo)
    }
    
    class User {
        // User entity details would be defined elsewhere
    }
    
    class Photo {
        // Photo entity details would be defined elsewhere
    }
    
    UserDateAudit <|-- Album : Inheritance
    Album "1" *-- "0..*" Photo : Contains
    Album "1" --> "1" User : Association
```

Class Diagram Description: This diagram illustrates an Album entity class inheriting from the abstract UserDateAudit class, with association relationships to User and Photo. Album has private attributes such as id and title, along with methods to retrieve user and photo lists. The @OneToMany and @ManyToOne annotations establish database associations with Photo (one-to-many) and User (many-to-one), where the photo list is protected via defensive copying using immutable collections.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class Album"]
    B["Inheritance: UserDateAudit"]
    C["Annotations: @Entity @Data"]
    D["Table constraints: albums table, title unique"]
    E["Field: Long id"]
    F["Field: @NotBlank String title"]
    G["Association: @ManyToOne User user"]
    H["Association: @OneToMany List<Photo> photo"]
    I["Method: @JsonIgnore getUser()"]
    J["Method: getPhoto() defensive copy"]
    K["Method: setPhoto() immutable list handling"]

    A -->|Inherits| B
    A -->|Annotations| C
    A -->|Database| D
    A -->|Primary key| E
    A -->|Not null| F
    A -->|Many-to-one| G
    A -->|One-to-many| H
    A -->|Method| I
    A -->|Method| J
    A -->|Method| K
```

This flowchart illustrates the complete structure of the Album class, highlighting four key dimensions: 1) Inheritance relationship (UserDateAudit); 2) JPA entity annotations and table constraint configurations; 3) Core field definitions (including primary key, non-null constraints, and associations); 4) Critical method logic (covering JSON ignoring, defensive copying, and immutable collection handling). The class implements cascading relationships with Photo and User through @OneToMany and @ManyToOne, while ensuring data security and consistency via getter/setter methods.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| serialVersionUID = 1L | long | Declare a static final serial version ID with an initial value of 1L. |
| title | String | Entity class field: Non-empty string title, corresponding to database column name title. |
| photo | List<Photo> | One-to-many relationship, with the association field as album, cascading all operations, automatically deleting orphaned records. |
| id | Long | The code defines an auto-generated long integer ID field using a database auto-increment strategy. |
| user | User | This code defines a many-to-one relationship, using lazy loading, associated with the field named user_id, pointing to the User entity. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getUser | User | Methods for obtaining User objects ignoring JSON serialization. |
| getPhoto | List<Photo> | The method returns a copy of the photo list, or null if the original list is empty. Ensures external modifications do not affect internal data. |
| setPhoto | void | This method is used to set the photo list. If the input is null, it will be set to null; otherwise, it will be set to an unmodifiable list. |




