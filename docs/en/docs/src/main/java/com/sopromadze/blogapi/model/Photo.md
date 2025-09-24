# Basic Information

|      |      |
|------|------|
| Name | Photo |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/Photo.java |
| Package Name | com.sopromadze.blogapi.model |
| Dependencies | ['com.fasterxml.jackson.annotation.JsonIgnore', 'com.sopromadze.blogapi.model.audit.UserDateAudit', 'lombok.Data', 'lombok.EqualsAndHashCode', 'lombok.NoArgsConstructor', 'javax.persistence.Column', 'javax.persistence.Entity', 'javax.persistence.FetchType', 'javax.persistence.GeneratedValue', 'javax.persistence.GenerationType', 'javax.persistence.Id', 'javax.persistence.JoinColumn', 'javax.persistence.ManyToOne', 'javax.persistence.Table', 'javax.persistence.UniqueConstraint', 'javax.validation.constraints.NotBlank'] |
| Brief Description | The Photo entity class inherits from UserDateAudit, containing fields: id, title, url, and thumbnailUrl. It has a many-to-one relationship with Album and a unique constraint on the title field. |

# Description

This is a Java entity class named Photo, mapped to the database table `photos`. It inherits from the `UserDateAudit` class and uses Lombok annotations to generate common methods. It includes fields such as `id` (auto-incremented primary key), `title` (non-null and unique), `url` (non-null), `thumbnailUrl` (non-null), and associates with the `Album` entity via a foreign key. The class provides a full-parameter constructor and uses the `@JsonIgnore` annotation to prevent the `album` property from being exposed during serialization.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| Photo | class | The Photo entity class inherits from UserDateAudit, containing fields id, title, url, and thumbnailUrl, with a many-to-one relationship to Album and a unique constraint on title. |



## Class Photo

|      |      |
|------|------|
| Access Modifier | @EqualsAndHashCode(callSuper = true);@Entity;@Data;@NoArgsConstructor;@Table(name = "photos", uniqueConstraints = { @UniqueConstraint(columnNames = { "title" }) });public |
| Type | class |
| Name | Photo |
| Description | The Photo entity class inherits from UserDateAudit, containing fields id, title, url, and thumbnailUrl, with a many-to-one relationship to Album and a unique constraint on title. |


### UML Class Diagram

```mermaid
classDiagram
    class UserDateAudit {
        <<Abstract>>
    }
    
    class Photo {
        -Long id
        -String title
        -String url
        -String thumbnailUrl
        -Album album
        +Photo(String title, String url, String thumbnailUrl, Album album)
        +Album getAlbum()$@JsonIgnore
    }
    
    class Album {
        // Associated entity class
    }
    
    UserDateAudit <|-- Photo : Inheritance
    Photo "1" --> "0..1" Album : Association
```

Class Diagram Description: This diagram illustrates the structure and relationships of a JPA entity class Photo. Photo inherits from the abstract base class UserDateAudit and contains private fields such as id, title, and url, which are initialized via a constructor. It has a many-to-one association (FetchType.LAZY) with the Album class, where the getAlbum() method is marked with the @JsonIgnore annotation to prevent circular references during JSON serialization. The annotations @EqualsAndHashCode and @Data indicate that the class automatically generates methods like equals, hashCode, and toString.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class Photo"]
    B["Inherits from: UserDateAudit"]
    C["Annotations: @Entity @Data @NoArgsConstructor"]
    D["Table constraints: @Table(name='photos', uniqueConstraints=@UniqueConstraint(columnNames='title'))"]
    E["Serialization ID: serialVersionUID = 1L"]
    F["Primary key: @Id @GeneratedValue Long id"]
    G["Non-null field: @NotBlank String title"]
    H["Non-null field: @NotBlank String url"]
    I["Non-null field: @NotBlank String thumbnailUrl"]
    J["Association field: @ManyToOne Album album"]
    K["Constructor: Photo(String title, String url, String thumbnailUrl, Album album)"]
    L["@JsonIgnore method: Album getAlbum()"]

    A -->|inherits| B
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

This code defines a JPA entity class Photo, which inherits from the UserDateAudit class and includes basic fields such as id, title, url, as well as a many-to-one association with Album. The class uses Lombok annotations to simplify the code, defines database table constraints through the @Table annotation, and employs the @JsonIgnore annotation to prevent circular references during serialization. The flowchart clearly illustrates the class structure, inheritance relationship, field definitions, and method composition, with particular emphasis on the key JPA and Lombok annotation configurations.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| url | String | The field url cannot be empty, corresponding to the database column name url, with the type String. |
| id | Long | The primary key field of an entity class uses an auto-increment strategy to generate a unique ID. |
| thumbnailUrl | String | The field thumbnailUrl cannot be empty, the database column name is thumbnail_url, which stores the thumbnail URL. |
| title | String | Non-empty database field title, of type String. |
| serialVersionUID = 1L | long | Declare a private static final serial version ID with an initial value of 1L. |
| album | Album | This code defines a many-to-one relationship, lazily loaded and associated with the Album entity, connected via the album_id field. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getAlbum | Album | Methods for obtaining Album objects ignoring JSON serialization. |




