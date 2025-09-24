# Basic Information

|      |      |
|------|------|
| Name | Comment |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/Comment.java |
| Package Name | com.sopromadze.blogapi.model |
| Dependencies | ['com.fasterxml.jackson.annotation.JsonIgnore', 'com.sopromadze.blogapi.model.audit.UserDateAudit', 'com.sopromadze.blogapi.model.user.User', 'lombok.Data', 'lombok.EqualsAndHashCode', 'lombok.NoArgsConstructor', 'javax.persistence.Column', 'javax.persistence.Entity', 'javax.persistence.FetchType', 'javax.persistence.GeneratedValue', 'javax.persistence.GenerationType', 'javax.persistence.Id', 'javax.persistence.JoinColumn', 'javax.persistence.ManyToOne', 'javax.persistence.Table', 'javax.validation.constraints.Email', 'javax.validation.constraints.NotBlank', 'javax.validation.constraints.Size'] |
| Brief Description | Java entity class Comment, containing ID, name, email, and content fields, associated with Post and User, using Lombok to simplify code, and implementing data validation and auditing functionality. |

# Description

This is a Java entity class named `Comment`, representing comment data. It extends the `UserDateAudit` class and includes fields such as `id`, `name`, `email`, and `body`. Among these, `name` and `email` have length constraints and cannot be null, while `body` must be at least 10 characters long. The class is associated with the `Post` and `User` entities through many-to-one relationships, employing lazy loading strategy. It provides a no-argument constructor and a constructor with a `body` parameter. Lombok annotations are used on the class to simplify code, automatically generating methods like `equals`, `hashCode`, and getter/setter. It is also marked as a JPA entity, corresponding to the `comments` table in the database. Some methods are annotated with `JsonIgnore` to prevent circular references during JSON serialization.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| Comment | class | Comment entity class, containing ID, name, email, and content fields, associated with articles and users, with strict validation rules. |



## Class Comment

|      |      |
|------|------|
| Access Modifier | @EqualsAndHashCode(callSuper = true);@Entity;@Data;@NoArgsConstructor;@Table(name = "comments");public |
| Type | class |
| Name | Comment |
| Description | Comment entity class, containing ID, name, email, and content fields, associated with articles and users, with strict validation rules. |


### UML Class Diagram

```mermaid
classDiagram
    class UserDateAudit {
        <<Interface>>
    }

    class Comment {
        -Long id
        -String name
        -String email
        -String body
        -Post post
        -User user
        +Comment(String body)
        +Post getPost()
        +User getUser()
    }

    class Post {
        // Post class definition
    }

    class User {
        // User class definition
    }

    Comment --|> UserDateAudit : Inheritance
    Comment --> Post : Association
    Comment --> User : Association
```

This code defines a `Comment` entity class that inherits from the `UserDateAudit` interface. It includes basic comment fields such as id, name, email, and body, and establishes associations with the `Post` and `User` entities through `@ManyToOne` annotations. The class utilizes Lombok annotations to simplify the code and includes validation annotations to ensure data validity. The `getPost()` and `getUser()` methods are marked with `@JsonIgnore` to avoid circular references during JSON serialization.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class Comment"]
    B["Inheritance: UserDateAudit"]
    C["Annotations: @Entity @Data @NoArgsConstructor"]
    D["Table mapping: @Table(name='comments')"]
    E["Field: Long id"]
    F["Field: String name"]
    G["Field: String email"]
    H["Field: String body"]
    I["Association: Post post"]
    J["Association: User user"]
    K["Constructor: Comment(String body)"]
    L["Method: Post getPost()"]
    M["Method: User getUser()"]
    N["Annotations: @Id @GeneratedValue"]
    O["Validation: @NotBlank @Size @Email"]
    P["Association annotations: @ManyToOne @JoinColumn"]
    Q["Serialization control: @JsonIgnore"]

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
    E --> N
    F --> O
    G --> O
    H --> O
    I --> P
    J --> P
    L --> Q
    M --> Q
```

This flowchart illustrates the complete structure of the Comment class, highlighting its inheritance relationship, JPA entity annotations, field validation rules, association mappings, and serialization control. As a Spring Data JPA entity, it implements many-to-one associations with Post/User through @ManyToOne, employs @NotBlank/@Size for field validation, and controls JSON serialization via @JsonIgnore. The class inherits UserDateAudit to obtain audit fields while adhering to Lombok's @Data specification for POJO method implementation.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| user | User | This code defines a many-to-one relationship, utilizing lazy loading, and associates with the User entity via the user_id field. |
| post | Post | This code defines a many-to-one relationship, lazily associating with the Post entity through a foreign key connection via the post_id field. |
| email | String | The database field "email" must be non-null, conform to email format, and have a length limit of 4 to 50 characters. |
| name | String | Define a string field named 'name' with a database column name 'name', which must be non-null and have a length between 4 and 50. |
| body | String | The database field is named body, which is required to be non-null and have a minimum length of 10 characters. |
| id | Long | The primary key field of an entity class uses an auto-increment strategy to generate unique IDs. |
| serialVersionUID = 1L | long | Defined a static immutable serial version UID 1L for class version control. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getUser | User | Ignore JSON serialization when retrieving User objects. |
| getPost | Post | Method to retrieve Post objects ignoring JSON serialization. |




