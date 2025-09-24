# Basic Information

|      |      |
|------|------|
| Name | User |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/user/User.java |
| Package Name | com.sopromadze.blogapi.model.user |
| Dependencies | ['com.fasterxml.jackson.annotation.JsonIgnore', 'com.fasterxml.jackson.annotation.JsonProperty', 'com.sopromadze.blogapi.model.Album', 'com.sopromadze.blogapi.model.audit.DateAudit', 'com.sopromadze.blogapi.model.Comment', 'com.sopromadze.blogapi.model.Post', 'com.sopromadze.blogapi.model.role.Role', 'com.sopromadze.blogapi.model.Todo', 'lombok.Data', 'lombok.EqualsAndHashCode', 'lombok.NoArgsConstructor', 'org.hibernate.annotations.NaturalId', 'javax.persistence.CascadeType', 'javax.persistence.Column', 'javax.persistence.Entity', 'javax.persistence.FetchType', 'javax.persistence.GeneratedValue', 'javax.persistence.GenerationType', 'javax.persistence.Id', 'javax.persistence.JoinColumn', 'javax.persistence.JoinTable', 'javax.persistence.ManyToMany', 'javax.persistence.OneToMany', 'javax.persistence.OneToOne', 'javax.persistence.Table', 'javax.persistence.UniqueConstraint', 'javax.validation.constraints.Email', 'javax.validation.constraints.NotBlank', 'javax.validation.constraints.Size', 'java.util.ArrayList', 'java.util.Collections', 'java.util.List'] |
| Brief Description | User entity class, containing basic information, address, roles, and associated data (todos, albums, posts, comments, etc.), with table structure and constraints defined using JPA annotations. |

# Description

This is a Java entity class named User, which extends the DateAudit class and is used to represent user information. The class includes basic attributes such as id, name, username, password, email, etc., and maps to the database table `users` through annotations. Unique constraints are set for the username and email fields. The class also defines one-to-one or one-to-many relationships with entities such as address, role, todo, album, post, comment, and company. Constructors and multiple getter/setter methods are provided, where the setter methods for collection types convert the incoming lists into unmodifiable lists. Lombok annotations are used on the class to simplify the code, including automatically generating equals and hashCode methods, getter/setter methods, and a no-argument constructor.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| User | class | User entity class, including basic information, unique constraints, association relationships, and immutable collection management. |



## Class User

|      |      |
|------|------|
| Access Modifier | @EqualsAndHashCode(callSuper = true);@Entity;@Data;@NoArgsConstructor;@Table(name = "users", uniqueConstraints = { @UniqueConstraint(columnNames = { "username" }),;		@UniqueConstraint(columnNames = { "email" }) });public |
| Type | class |
| Name | User |
| Description | User entity class, including basic information, unique constraints, association relationships, and immutable collection management. |


### UML Class Diagram

```mermaid
classDiagram
    class DateAudit {
        <<Abstract>>
    }

    class User {
        -Long id
        -String firstName
        -String lastName
        -String username
        -String password
        -String email
        -String phone
        -String website
        -Address address
        -Company company
        -List~Role~ roles
        -List~Todo~ todos
        -List~Album~ albums
        -List~Post~ posts
        -List~Comment~ comments
        +User(String firstName, String lastName, String username, String email, String password)
        +List~Todo~ getTodos()
        +void setTodos(List~Todo~ todos)
        +List~Album~ getAlbums()
        +void setAlbums(List~Album~ albums)
        +List~Post~ getPosts()
        +void setPosts(List~Post~ posts)
        +List~Role~ getRoles()
        +void setRoles(List~Role~ roles)
        +List~Comment~ getComments()
        +void setComments(List~Comment~ comments)
    }

    class Role {
        <<Entity>>
    }

    class Todo {
        <<Entity>>
    }

    class Album {
        <<Entity>>
    }

    class Post {
        <<Entity>>
    }

    class Comment {
        <<Entity>>
    }

    class Address {
        <<Entity>>
    }

    class Company {
        <<Entity>>
    }

    User --|> DateAudit : Inheritance
    User "1" *-- "1" Address : Has
    User "1" *-- "1" Company : Has
    User "1" *-- "0..*" Role : Associates
    User "1" *-- "0..*" Todo : Owns
    User "1" *-- "0..*" Album : Owns
    User "1" *-- "0..*" Post : Owns
    User "1" *-- "0..*" Comment : Owns
```

This class diagram illustrates the core entity `User` and its relationships in a user management system. `User` inherits from the abstract class `DateAudit`, containing basic personal information and authentication details. It establishes various associations (one-to-one, one-to-many, many-to-many) with entities such as `Address`, `Company`, `Role`, `Todo`, `Album`, `Post`, and `Comment`. All collection properties ensure data security through defensive copying and immutable lists, reflecting a strict encapsulation design.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class User"]
    B["Inheritance: DateAudit"]
    C["Annotations: @Entity @Data @NoArgsConstructor"]
    D["Table constraints: Unique constraints on username/email in users table"]
    E["Field: Long id @Id @GeneratedValue"]
    F["Field: String firstName @NotBlank @Size"]
    G["Field: String lastName @NotBlank @Size"]
    H["Field: String username @NotBlank @Size"]
    I["Field: String password @NotBlank @JsonProperty"]
    J["Field: String email @NotBlank @NaturalId"]
    K["Association: Address address @OneToOne"]
    L["Association: List<Role> roles @ManyToMany"]
    M["Association: List<Todo> todos @OneToMany"]
    N["Association: List<Album> albums @OneToMany"]
    O["Association: List<Post> posts @OneToMany"]
    P["Association: List<Comment> comments @OneToMany"]
    Q["Association: Company company @OneToOne"]
    R["Constructor: User(firstName, lastName, username, email, password)"]
    S["Method: getTodos/setTodos (returns unmodifiable list)"]
    T["Method: getAlbums/setAlbums (returns unmodifiable list)"]
    U["Method: getPosts/setPosts (returns unmodifiable list)"]
    V["Method: getRoles/setRoles (returns unmodifiable list)"]
    W["Method: getComments/setComments (returns unmodifiable list)"]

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
    A --> Q
    A --> R
    A --> S
    A --> T
    A --> U
    A --> V
    A --> W
```

This flowchart illustrates the complete structure of the User class, which is a JPA entity class inheriting from DateAudit. It contains basic user information fields and multiple associated entities. The class utilizes Lombok to simplify getter/setter methods and implements strict null checks and unmodifiable collection protection. All associations (such as roles, todos, etc.) are configured with specific annotations for cascade operations and loading strategies, where one-to-many relationships use @JsonIgnore to prevent serialization circular references. The constructor enforces non-null constraints for critical fields, and all collection access methods return defensive copies or unmodifiable lists to ensure data security.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| comments | List<Comment> | The one-to-many relationship between users and comments in a Java entity class, using JsonIgnore to ignore serialization, with cascade operations and orphan removal. |
| posts | List<Post> | Java entity class fields, using @JsonIgnore to ignore JSON serialization, @OneToMany to define a one-to-many relationship, associating with Post objects, with cascade operations and orphan removal. |
| phone | String | The database table field phone is mapped to the string type phone. |
| serialVersionUID = 1L | long | Declare a private static final serial version ID with a value of 1L. |
| lastName | String | Field lastName, non-null, maximum length 40, database column name last_name. |
| albums | List<Album> | Java entity class field, defining a one-to-many relationship between users and albums, with cascade operations and automatic orphan record deletion, ignoring this field during JSON serialization. |
| roles | List<Role> | Many-to-many association, user role table, associating user ID and role ID. |
| address | Address | One-to-one association, cascade all operations, automatically delete orphaned data, foreign key column is address_id. |
| company | Company | One-to-one association, cascade all operations, automatically delete orphaned entities, foreign key column is company_id. |
| password | String | Field password: Non-empty string, maximum length 100, write-only in JSON, database column name password. |
| todos | List<Todo> | Java entity class field, defining a one-to-many relationship between users and to-do items, with cascade operations and automatic orphan removal, ignoring this field during JSON serialization. |
| email | String | Java entity class field email, using annotations to ensure non-null, unique, length ≤40, compliant with email format, mapped to database column "email". |
| firstName | String | Field firstName, non-null, database column name first_name, maximum length 40. |
| id | Long | Entity class primary key ID, auto-increment strategy, database column name id, type Long. |
| website | String | The field `website` in the entity class is mapped to the `website` column in the database table, with the type being string. |
| username | String | Username field, non-null constraint, database column name username, maximum length 15 characters. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getAlbums | List<Album> | This method returns a copy of the album list, or null if the original list is empty. |
| setTodos | void | Set the to-do list, setting it to null if the input is empty; otherwise, set it to an unmodifiable list. |
| getTodos | List<Todo> | The method `getTodos` returns a list of to-do items. If the list is empty, it returns `null`; otherwise, it returns a copy of the list. |
| setAlbums | void | Set the album list. If the input is empty, set it to null; otherwise, set it to an unmodifiable list. |
| getPosts | List<Post> | This method returns a copy of the post list, or null if the original list is empty. |
| setPosts | void | The method `setPosts` accepts a list of `Post` as a parameter. If the list is empty, it is set to `null`; otherwise, it is set to an unmodifiable list. |
| getRoles | List<Role> | This method returns a copy of the role list, or null if the original list is empty, ensuring that external modifications do not affect internal data. |
| setRoles | void | The method `setRoles` accepts a list of roles. If the list is empty, it is set to null; otherwise, it is set to an unmodifiable list. |
| getComments | List<Comment> | This method returns a copy of the comment list, or null if the original list is empty. |
| setComments | void | This method sets the comment list, which will be cleared if the input is null; otherwise, it will be converted to an unmodifiable list. |




