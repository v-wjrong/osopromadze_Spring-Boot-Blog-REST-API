# Basic Information

|      |      |
|------|------|
| Name | Tag |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/Tag.java |
| Package Name | com.sopromadze.blogapi.model |
| Dependencies | ['com.fasterxml.jackson.annotation.JsonIgnore', 'com.sopromadze.blogapi.model.audit.UserDateAudit', 'com.sopromadze.blogapi.model.Post', 'lombok.Data', 'lombok.EqualsAndHashCode', 'lombok.NoArgsConstructor', 'javax.persistence.Column', 'javax.persistence.Entity', 'javax.persistence.FetchType', 'javax.persistence.GeneratedValue', 'javax.persistence.GenerationType', 'javax.persistence.Id', 'javax.persistence.JoinColumn', 'javax.persistence.JoinTable', 'javax.persistence.ManyToMany', 'javax.persistence.Table', 'java.util.ArrayList', 'java.util.Collections', 'java.util.List'] |
| Brief Description | Java entity class Tag, extending UserDateAudit, includes id and name fields along with a many-to-many relationship with Post. It utilizes JPA and Lombok annotations to simplify the code. |

# Description

This is a Java class named Tag, annotated as an entity class using JPA annotations, corresponding to the database table `tags`. The class extends `UserDateAudit` and includes fields for `id` (auto-incremented primary key) and `name`, as well as a many-to-many association with the `Post` class (implemented via the intermediate table `post_tag`). The class utilizes Lombok annotations to simplify code, including constructors, getters/setters, and ensures immutability of the `posts` collection. During serialization, the `posts` field is ignored to prevent circular references.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| Tag | class | Java entity class Tag, extending UserDateAudit, containing id and name fields with a many-to-many relationship to Post, using JPA and Lombok annotations. |



## Class Tag

|      |      |
|------|------|
| Access Modifier | @EqualsAndHashCode(callSuper = true);@Entity;@Data;@NoArgsConstructor;@Table(name = "tags");//@JsonIdentityInfo(generator = ObjectIdGenerators.PropertyGenerator.class, property = "id");public |
| Type | class |
| Name | Tag |
| Description | Java entity class Tag, extending UserDateAudit, containing id and name fields with a many-to-many relationship to Post, using JPA and Lombok annotations. |


### UML Class Diagram

```mermaid
classDiagram
    class UserDateAudit {
        <<Abstract>>
    }
    
    class Tag {
        -Long id
        -String name
        -List~Post~ posts
        +Tag(String name)
        +List~Post~ getPosts()
        +void setPosts(List~Post~ posts)
    }
    
    class Post {
        <<Entity>>
    }
    
    UserDateAudit <|-- Tag : Inheritance
    Tag "1" --> "0..*" Post : Association
```

Class Diagram Description: The Tag class inherits from the abstract base class UserDateAudit, containing id, name attributes, and a many-to-many association with the Post class. The association with Post is implemented via the @ManyToMany annotation, using @JoinTable to configure the intermediate table post_tag. The Tag class provides immutable collection access methods for posts to ensure collection safety. The diagram overall demonstrates inheritance and association relationships between JPA entities.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class Tag"]
    B["Inheritance: UserDateAudit"]
    C["Annotations: @Entity @Data @NoArgsConstructor"]
    D["Table Mapping: @Table(name='tags')"]
    E["Property: Long id"]
    F["Property: String name"]
    G["Property: List<Post> posts"]
    H["Constructor: Tag(String name)"]
    I["Method: getPosts()"]
    J["Method: setPosts(List<Post>)"]
    K["ID Generation Strategy: @GeneratedValue"]
    L["Many-to-Many Association: @ManyToMany"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    A --> J
    E --> K
    G --> L
```

This flowchart illustrates the complete structure of the Tag class, which is a JPA entity class inheriting from the UserDateAudit base class. It contains three core properties: id, name, and posts. The id is generated using an auto-increment strategy, while posts establish a many-to-many association with the Post class via @ManyToMany. The class provides a constructor and safe collection operation methods, with common methods automatically generated through the @Data annotation. The overall design complies with JPA specifications and emphasizes data security.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| serialVersionUID = -5298707266367331514L | long | Defined a private static final long serialVersionUID with value -5298707266367331514L. |
| id | Long | The primary key field of an entity class uses an auto-increment strategy to generate a unique ID. |
| name | String | Database field mapping: the name column corresponds to the private string variable name. |
| posts | List<Post> | Define a many-to-many relationship with the association table as post_tag, linking to a list of Post entities via tag_id and post_id, ignoring JSON serialization, eager loading. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getPosts | List<Post> | This method returns a copy of the post list, or null if the original list is empty, ensuring external modifications do not affect internal data. |
| setPosts | void | Set the list of unmodifiable posts, set to null if the input is empty. |




