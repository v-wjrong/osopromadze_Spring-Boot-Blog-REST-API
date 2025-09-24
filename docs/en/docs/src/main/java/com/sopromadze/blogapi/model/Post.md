# Basic Information

|      |      |
|------|------|
| Name | Post |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/Post.java |
| Package Name | com.sopromadze.blogapi.model |
| Dependencies | ['com.fasterxml.jackson.annotation.JsonIdentityInfo', 'com.fasterxml.jackson.annotation.JsonIgnore', 'com.fasterxml.jackson.annotation.ObjectIdGenerators', 'com.sopromadze.blogapi.model.audit.UserDateAudit', 'com.sopromadze.blogapi.model.user.User', 'lombok.Data', 'lombok.EqualsAndHashCode', 'javax.persistence.CascadeType', 'javax.persistence.Column', 'javax.persistence.Entity', 'javax.persistence.FetchType', 'javax.persistence.GeneratedValue', 'javax.persistence.GenerationType', 'javax.persistence.Id', 'javax.persistence.JoinColumn', 'javax.persistence.JoinTable', 'javax.persistence.ManyToMany', 'javax.persistence.ManyToOne', 'javax.persistence.OneToMany', 'javax.persistence.Table', 'javax.persistence.UniqueConstraint', 'java.util.ArrayList', 'java.util.Collections', 'java.util.List'] |
| Brief Description | Post entity class, containing id, title, and body fields, associated with User, Category, Comment, and Tag, using JPA annotations to define table relationships and constraints. |

# Description

This is a Java entity class named Post, which extends the UserDateAudit class and maps to the database table posts. The class includes fields such as id, title, and body, with the title field having a unique constraint. Post has association relationships with User, Category, Comment, and Tag: a many-to-one relationship with User and Category, a one-to-many relationship with Comment, and a many-to-many relationship with Tag. The class utilizes Lombok annotations to simplify the code and implements JSON serialization control. All getter methods for collection types return unmodifiable copies, while setter methods set the input collections to be unmodifiable.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| Post | class | The Post entity class extends UserDateAudit, containing id, title, and body fields, associated with User, Category, Comment, and Tag. It utilizes JPA and Lombok annotations, ensuring the uniqueness of the title. |



## Class Post

|      |      |
|------|------|
| Access Modifier | @EqualsAndHashCode(callSuper = true);@Entity;@Data;@Table(name = "posts", uniqueConstraints = { @UniqueConstraint(columnNames = { "title" }) });@JsonIdentityInfo(generator = ObjectIdGenerators.PropertyGenerator.class, property = "id");public |
| Type | class |
| Name | Post |
| Description | The Post entity class extends UserDateAudit, containing id, title, and body fields, associated with User, Category, Comment, and Tag. It utilizes JPA and Lombok annotations, ensuring the uniqueness of the title. |


### UML Class Diagram

```mermaid
classDiagram
    class UserDateAudit {
        <<Abstract>>
    }

    class Post {
        -Long id
        -String title
        -String body
        -User user
        -Category category
        -List~Comment~ comments
        -List~Tag~ tags
        +getUser() User
        +setUser(User user) void
        +getComments() List~Comment~
        +setComments(List~Comment~ comments) void
        +getTags() List~Tag~
        +setTags(List~Tag~ tags) void
    }

    class User {
    }

    class Category {
    }

    class Comment {
    }

    class Tag {
    }

    Post --|> UserDateAudit : Inheritance
    Post --> User : Many-to-One Association\n(user_id)
    Post --> Category : Many-to-One Association\n(category_id)
    Post --> Comment : One-to-Many Association\n(comments)
    Post --> Tag : Many-to-Many Association\n(post_tag)
```

This code defines a JPA entity class named Post, which inherits from the abstract class UserDateAudit. The Post class includes basic fields such as id, title, and body, and establishes associations with entities like User, Category, Comment, and Tag. It has many-to-one relationships with User and Category, a one-to-many relationship with Comment, and a many-to-many relationship with Tag (implemented via the intermediate table post_tag). The class provides getter/setter methods and includes null checks and immutable list encapsulation for collection fields.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class Post"]
    B["Inheritance: UserDateAudit"]
    C["Annotations: @Entity, @Data, etc."]
    D["Attribute: Long id"]
    E["Attribute: String title"]
    F["Attribute: String body"]
    G["Association: User user"]
    H["Association: Category category"]
    I["Association: List<Comment> comments"]
    J["Association: List<Tag> tags"]
    K["Method: getUser()"]
    L["Method: setUser(User)"]
    M["Method: getComments()"]
    N["Method: setComments(List<Comment>)"]
    O["Method: getTags()"]
    P["Method: setTags(List<Tag>)"]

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

This code defines a JPA entity class named Post, which inherits from UserDateAudit and includes basic attributes such as id, title, and body. It establishes associations with entities like User, Category, Comment, and Tag through annotations. The class provides getter and setter methods, along with null handling and immutable encapsulation for collection-type attributes. This entity maps to the posts table in the database, featuring uniqueness constraints and JSON serialization configuration.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| tags | List<Tag> | Many-to-many lazy loading association, connecting post_id and tag_id through the intermediate table post_tag. |
| title | String | Database field mapping: title corresponds to the private string variable title. |
| category | Category | Many-to-one lazy loading association, with the foreign key column as `category_id`, pointing to the `Category` entity. |
| body | String | Database field mapping: the body column corresponds to the String-type body attribute. |
| id | Long | The primary key field of an entity class uses an auto-increment strategy to generate unique IDs. |
| serialVersionUID = 1L | long | Defined a private static constant serialVersionUID with a value of 1L for serial version control. |
| user | User | Many-to-one association, lazy loading, foreign key column named user_id, associated with User entity. |
| comments | List<Comment> | The code defines a one-to-many relationship with the Comment entity, mapped through the post field, cascading all operations and automatically removing orphaned data. JsonIgnore is used to prevent serialization. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getTags | List<Tag> | This method returns a copy of the tag list, or null if the original list is null. |
| setUser | void | This is a Java method used to set the user attribute of the current object. The method takes a parameter of type User and assigns it to the user field of the current object. |
| getComments | List<Comment> | This method returns a copy of the comment list, or null if the original list is null, ensuring external modifications do not affect internal data. |
| getUser | User | Methods to retrieve User objects ignoring JSON serialization. |
| setTags | void | The method `setTags` accepts a list of tags. If the list is empty, it sets the tags to null; otherwise, it converts the list into an unmodifiable list and assigns it to the member variable `tags`. |
| setComments | void | Set the comment list. If the input is empty, clear it; otherwise, convert it into an unmodifiable list. |




