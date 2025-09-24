# Basic Information

|      |      |
|------|------|
| Name | request |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/request |
| Package Name | docs.src.main.java.com.sopromadze.blogapi.payload.request |
| Brief Description | The AlbumRequest class includes ID, title, user, and a list of photos, providing methods to get and set photos while ensuring the photo list is immutable. |

# Description

The `AlbumRequest` class is a data transfer object that inherits from `UserDateAuditPayload`, designed to handle album-related requests. This class contains four primary fields: `id` represents the unique identifier of the album, `title` stores the album title, `user` associates the owning user, and `photo` holds the list of photos. When retrieving the photo list via the `getPhoto` method, it returns a newly created `ArrayList` copy to ensure the original list remains unmodified. The `setPhoto` method converts the input photo list into an unmodifiable list to guarantee data security when setting the photo list. The entire class uses the `@Data` annotation to automatically generate common methods.


### Package Internal Structure View

```mermaid
graph TD
    request --> AlbumRequest.java
```

This flowchart illustrates the simple structure of the request payload module in a Spring Boot blog API project. The root node "request" represents the package path for request payloads, under which resides a specific request class file "AlbumRequest.java". This structure exemplifies the typical organization of a request payload handling module in Spring Boot projects, where request classes are used to encapsulate JSON data passed from the frontend.

# File List

| Name   | Type  | Description |
|-------|------|-------------|
| [AlbumRequest.java](AlbumRequest.md) | file | The `AlbumRequest` class contains ID, title, user, and a list of photos, providing methods to get and set photos while ensuring the photo list is immutable. |


