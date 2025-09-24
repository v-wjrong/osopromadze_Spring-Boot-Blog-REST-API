# Basic Information

|      |      |
|------|------|
| Name | AlbumRequest |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/request/AlbumRequest.java |
| Package Name | com.sopromadze.blogapi.payload.request |
| Dependencies | ['com.sopromadze.blogapi.model.Photo', 'com.sopromadze.blogapi.model.user.User', 'com.sopromadze.blogapi.payload.UserDateAuditPayload', 'lombok.Data', 'java.util.ArrayList', 'java.util.Collections', 'java.util.List'] |
| Brief Description | The AlbumRequest class includes ID, title, user, and a list of photos, providing methods to get and set photos while ensuring the photo list is immutable. |

# Description

The `AlbumRequest` class is a data transfer object that inherits from `UserDateAuditPayload`, designed to handle album-related requests. This class contains four primary fields: `id` represents the unique identifier of the album, `title` stores the album title, `user` associates the owning user, and `photo` holds the list of photos. When retrieving the photo list via the `getPhoto` method, it returns a newly created `ArrayList` copy to ensure the original list remains unmodified. The `setPhoto` method converts the photo list into an unmodifiable list when setting it to guarantee data security. The entire class uses the `@Data` annotation to automatically generate common methods.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| AlbumRequest | class | The AlbumRequest class extends UserDateAuditPayload, containing id, title, user, and photo fields, providing get/set methods for an immutable photo list. |



## Class AlbumRequest

|      |      |
|------|------|
| Access Modifier | @Data;public |
| Type | class |
| Name | AlbumRequest |
| Description | The AlbumRequest class extends UserDateAuditPayload, containing id, title, user, and photo fields, providing get/set methods for an immutable photo list. |


### UML Class Diagram

```mermaid
classDiagram
    class UserDateAuditPayload {
        <<Interface>>
    }
    
    class AlbumRequest {
        -Long id
        -String title
        -User user
        -List~Photo~ photo
        +List~Photo~ getPhoto()
        +void setPhoto(List~Photo~ photo)
    }
    
    class User {
    }
    
    class Photo {
    }
    
    AlbumRequest --|> UserDateAuditPayload : Extends
    AlbumRequest --> User : Association
    AlbumRequest --> Photo : Association
```

This class diagram illustrates that the AlbumRequest class extends the UserDateAuditPayload interface and maintains association relationships with User and Photo classes. AlbumRequest contains private attributes such as id and title, along with public methods for handling photo lists. The setPhoto method converts the input list into an unmodifiable list, while the getPhoto method returns a copy of the list. The class structure embodies data encapsulation and immutability design principles.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class AlbumRequest"]
    B["Inherits: UserDateAuditPayload"]
    C["Property: Long id"]
    D["Property: String title"]
    E["Property: User user"]
    F["Property: List<Photo> photo"]
    G["Method: getPhoto()"]
    H["Method: setPhoto(List<Photo>)"]
    I["Logic: Returns unmodifiable copy"]
    J["Logic: Handles null values"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    G --> I
    H --> J
```

This code defines an `AlbumRequest` class that inherits from `UserDateAuditPayload` and contains four properties: `id`, `title`, `user`, and `photo`. The getter method for the `photo` property returns an unmodifiable copy, while the setter method handles null values and sets the list to be unmodifiable. The class uses the `@Data` annotation to automatically generate common methods such as `equals`, `hashCode`, and `toString`. The flowchart illustrates the class inheritance, property structure, and key method logic, particularly highlighting the protective copy and immutable handling mechanisms for the `photo` property.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| user | User | Private user object variables. |
| id | Long | Private long integer ID field. |
| title | String | Declare a private string-type variable named title. |
| photo | List<Photo> | Private photo list. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getPhoto | List<Photo> | The method returns a list of photos, returning null if the original list is empty, otherwise returning a copy of it. |
| setPhoto | void | The method `setPhoto` accepts a list of `Photo` as a parameter. If the list is empty, it sets it to `null`; otherwise, it sets it to an unmodifiable list. |




