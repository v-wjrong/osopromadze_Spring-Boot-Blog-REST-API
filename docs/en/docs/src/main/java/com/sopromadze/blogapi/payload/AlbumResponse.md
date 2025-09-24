# Basic Information

|      |      |
|------|------|
| Name | AlbumResponse |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/AlbumResponse.java |
| Package Name | com.sopromadze.blogapi.payload |
| Dependencies | ['com.fasterxml.jackson.annotation.JsonInclude', 'com.fasterxml.jackson.annotation.JsonInclude.Include', 'com.sopromadze.blogapi.model.Photo', 'com.sopromadze.blogapi.model.user.User', 'lombok.Data', 'lombok.EqualsAndHashCode', 'java.util.ArrayList', 'java.util.Collections', 'java.util.List'] |
| Brief Description | The AlbumResponse class inherits from UserDateAuditPayload, containing id, title, user, and photo fields, with photo using an immutable list to protect data. |

# Description

The code defines a Java class named `AlbumResponse`, which extends `UserDateAuditPayload`. The class includes four attributes: `id`, `title`, `user`, and `photo`, representing the album ID, title, owner user, and list of photos, respectively. Lombok annotations are used to implement `equals`, `hashCode`, and getter/setter methods, while Jackson annotations ensure null values are ignored during JSON serialization. The getter method for the `photo` attribute returns a defensively copied list, and the setter method converts the input list into an unmodifiable list to ensure data immutability. The overall class design emphasizes data encapsulation and security.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| AlbumResponse | class | The AlbumResponse class inherits from UserDateAuditPayload, containing id, title, user, and photo attributes, with photo using an immutable list to protect data. |



## Class AlbumResponse

|      |      |
|------|------|
| Access Modifier | @EqualsAndHashCode(callSuper = true);@Data;@JsonInclude(Include.NON_NULL);public |
| Type | class |
| Name | AlbumResponse |
| Description | The AlbumResponse class inherits from UserDateAuditPayload, containing id, title, user, and photo attributes, with photo using an immutable list to protect data. |


### UML Class Diagram

```mermaid
classDiagram
    class UserDateAuditPayload {
        <<Interface>>
    }

    class AlbumResponse {
        -Long id
        -String title
        -User user
        -List~Photo~ photo
        +AlbumResponse()
        +List~Photo~ getPhoto()
        +void setPhoto(List~Photo~ photo)
    }

    class User {
    }

    class Photo {
    }

    AlbumResponse --|> UserDateAuditPayload : Extends
    AlbumResponse --> User : Association
    AlbumResponse --> Photo : Aggregation
```

Class diagram description: The AlbumResponse class extends the UserDateAuditPayload interface, containing private fields such as id and title, along with methods to manage an unmodifiable photo list. It aggregates Photo objects through an aggregation relationship and associates with User objects. Annotations indicate that this class auto-generates equals/hashCode methods and ignores null fields during JSON serialization.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class AlbumResponse"]
    B["Inheritance: UserDateAuditPayload"]
    C["Annotation: @EqualsAndHashCode(callSuper=true)"]
    D["Annotation: @Data"]
    E["Annotation: @JsonInclude(Include.NON_NULL)"]
    F["Property: Long id"]
    G["Property: String title"]
    H["Property: User user"]
    I["Property: List<Photo> photo"]
    J["Method: getPhoto()"]
    K["Method: setPhoto(List<Photo>)"]
    L["Logic: Returns defensive copy of photo"]
    M["Logic: Sets unmodifiable photo list"]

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
    J --> L
    K --> M
```

This flowchart illustrates the complete structure of the AlbumResponse class, including inheritance relationships, class annotations, property declarations, and core method logic. It highlights the defensive copy mechanism in getPhoto() and immutable list handling in setPhoto(), demonstrating data security and immutability design principles. The annotations indicate Lombok and Jackson functionality support, with the overall structure clearly reflecting the encapsulation characteristics of a response object.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| title | String | Declare a private string variable named title. |
| photo | List<Photo> | Private photo list. |
| user | User | Private user object instance variables. |
| id | Long | Private long integer ID field. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getPhoto | List<Photo> | This method returns a list of photos, returning null if the original list is empty, otherwise returning a copy of it. |
| setPhoto | void | The method setPhoto accepts a list parameter of Photo. If the parameter is null, it sets the photo field to null; otherwise, it sets the field to an unmodifiable copy of the list. |




