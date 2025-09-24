# Basic Information

|      |      |
|------|------|
| Name | Category |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/Category.java |
| Package Name | com.sopromadze.blogapi.model |
| Dependencies | ['com.fasterxml.jackson.annotation.JsonIdentityInfo', 'com.fasterxml.jackson.annotation.ObjectIdGenerators', 'com.sopromadze.blogapi.model.audit.UserDateAudit', 'lombok.Data', 'lombok.EqualsAndHashCode', 'lombok.NoArgsConstructor', 'javax.persistence.CascadeType', 'javax.persistence.Column', 'javax.persistence.Entity', 'javax.persistence.GeneratedValue', 'javax.persistence.GenerationType', 'javax.persistence.Id', 'javax.persistence.OneToMany', 'javax.persistence.Table', 'java.util.ArrayList', 'java.util.Collections', 'java.util.List'] |
| Brief Description | Java entity class Category, extending UserDateAudit, containing id and name fields along with a one-to-many relationship with Post, using JPA and Lombok annotations. |

# Description

This is a Java class named Category, representing a category entity. It extends the UserDateAudit class and is marked as a database entity using JPA annotations, corresponding to the table named categories. The class includes fields for id (auto-incremented primary key) and name, as well as a one-to-many association with the Post entity (with cascade operations and orphan removal). It provides constructors, getter/setter methods, and overrides the equals and hashCode methods. The code is simplified using Lombok while ensuring immutability and null-safety handling of the posts list.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| Category | class | Java entity class Category, inheriting from UserDateAudit, contains id and name fields along with a one-to-many relationship with Post. It utilizes JPA and Lombok annotations to implement database table mapping and basic operations. |



## Class Category

|      |      |
|------|------|
| Access Modifier | @EqualsAndHashCode(callSuper = true);@Entity;@Data;@NoArgsConstructor;@Table(name = "categories");@JsonIdentityInfo(generator = ObjectIdGenerators.PropertyGenerator.class, property = "id");public |
| Type | class |
| Name | Category |
| Description | Java entity class Category, inheriting from UserDateAudit, contains id and name fields along with a one-to-many relationship with Post. It utilizes JPA and Lombok annotations to implement database table mapping and basic operations. |


### UML Class Diagram

```mermaid
classDiagram
    class UserDateAudit {
        <<Interface>>
    }

    class Category {
        -Long id
        -String name
        -List~Post~ posts
        +Category(String name)
        +List~Post~ getPosts()
        +void setPosts(List~Post~ posts)
    }

    class Post {
    }

    UserDateAudit <|-- Category : Inheritance
    Category "1" --> "0..*" Post : Association
```

This code defines a Category class that inherits from the UserDateAudit interface and forms a one-to-many association with the Post class. The Category class contains three private fields: id, name, and posts, where posts is a list of Post objects. The association with Post is established via the @OneToMany annotation, and constructor and getter/setter methods are provided. The class diagram clearly illustrates the inheritance relationship and the association between classes, where a Category can contain multiple Post instances, and each Post instance belongs to one Category.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class Category"]
    B["Inheritance: UserDateAudit"]
    C["Annotations: @Entity @Data etc."]
    D["Attribute: Long id"]
    E["Attribute: String name"]
    F["Attribute: List<Post> posts"]
    G["Constructor: Category(String name)"]
    H["Method: getPosts()"]
    I["Method: setPosts(List<Post>)"]
    J["Serialization ID: serialVersionUID"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    A --> J
    H --> F
    I --> F
```

This flowchart illustrates the complete structure of the Category class, which is a JPA entity inheriting from UserDateAudit. It contains three core attributes: id, name, and posts. The code is simplified using Lombok annotations, implementing constructor, getter/setter methods, and defensive copy control for collections. It specifically demonstrates the immutable characteristic handling logic of the posts collection, while also marking class-level important annotations and serialization identifiers.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| id | Long | The primary key field of an entity class uses an auto-increment strategy to generate unique IDs. |
| serialVersionUID = 1L | long | Declare a static final serial version ID with a value of 1L. |
| name | String | Database field mapping: The name column corresponds to the private string variable name. |
| posts | List<Post> | One-to-many association, mapped by the category field, cascading all operations, automatically removing orphan records. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getPosts | List<Post> | The method returns a copy of the post list, or null if the original list is empty. Ensures external modifications do not affect internal data. |
| setPosts | void | This method is used to set an unmodifiable post list. If the input is null, it will be set to null; otherwise, it will be converted to an immutable list. |




