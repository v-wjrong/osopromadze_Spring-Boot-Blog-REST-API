# Basic Information

|      |      |
|------|------|
| Name | AlbumController |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/controller/AlbumController.java |
| Package Name | com.sopromadze.blogapi.controller |
| Dependencies | ['com.sopromadze.blogapi.exception.ResponseEntityErrorException', 'com.sopromadze.blogapi.model.Album', 'com.sopromadze.blogapi.payload.AlbumResponse', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.payload.PhotoResponse', 'com.sopromadze.blogapi.payload.request.AlbumRequest', 'com.sopromadze.blogapi.security.CurrentUser', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.AlbumService', 'com.sopromadze.blogapi.service.PhotoService', 'com.sopromadze.blogapi.utils.AppConstants', 'com.sopromadze.blogapi.utils.AppUtils', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.http.HttpStatus', 'org.springframework.http.ResponseEntity', 'org.springframework.security.access.prepost.PreAuthorize', 'org.springframework.web.bind.annotation.DeleteMapping', 'org.springframework.web.bind.annotation.ExceptionHandler', 'org.springframework.web.bind.annotation.GetMapping', 'org.springframework.web.bind.annotation.PathVariable', 'org.springframework.web.bind.annotation.PostMapping', 'org.springframework.web.bind.annotation.PutMapping', 'org.springframework.web.bind.annotation.RequestBody', 'org.springframework.web.bind.annotation.RequestMapping', 'org.springframework.web.bind.annotation.RequestParam', 'org.springframework.web.bind.annotation.RestController', 'javax.validation.Valid'] |
| Brief Description | The AlbumController handles album-related APIs, including retrieving, adding, updating, and deleting albums, as well as fetching album photos, with support for pagination and permission control. |

# Description

The code defines a REST controller named `AlbumController` that handles HTTP requests related to albums. It includes functionalities such as retrieving all albums (paginated), adding an album (requires user permissions), fetching a single album, updating an album (requires user or admin permissions), deleting an album (requires user or admin permissions), and retrieving photos within an album (paginated). All endpoints are based on the `/api/albums` path and uniformly handle `ResponseEntityErrorException` exceptions.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| AlbumController | class | The AlbumController handles album-related APIs, including retrieving, adding, updating, and deleting albums, as well as fetching album photos, with support for pagination and user permission control. |



## Class AlbumController

|      |      |
|------|------|
| Access Modifier | @RestController;@RequestMapping("/api/albums");public |
| Type | class |
| Name | AlbumController |
| Description | The AlbumController handles album-related APIs, including retrieving, adding, updating, and deleting albums, as well as fetching album photos, with support for pagination and user permission control. |


### UML Class Diagram

```mermaid
classDiagram
    class AlbumController {
        -AlbumService albumService
        -PhotoService photoService
        +handleExceptions(ResponseEntityErrorException exception) ResponseEntity~ApiResponse~
        +getAllAlbums(Integer page, Integer size) PagedResponse~AlbumResponse~
        +addAlbum(AlbumRequest albumRequest, UserPrincipal currentUser) ResponseEntity~Album~
        +getAlbum(Long id) ResponseEntity~Album~
        +updateAlbum(Long id, AlbumRequest newAlbum, UserPrincipal currentUser) ResponseEntity~AlbumResponse~
        +deleteAlbum(Long id, UserPrincipal currentUser) ResponseEntity~ApiResponse~
        +getAllPhotosByAlbum(Long id, Integer page, Integer size) ResponseEntity~PagedResponse~PhotoResponse~~
    }

    class AlbumService {
        <<Interface>>
        +getAllAlbums(Integer page, Integer size) PagedResponse~AlbumResponse~
        +addAlbum(AlbumRequest albumRequest, UserPrincipal currentUser) ResponseEntity~Album~
        +getAlbum(Long id) ResponseEntity~Album~
        +updateAlbum(Long id, AlbumRequest newAlbum, UserPrincipal currentUser) ResponseEntity~AlbumResponse~
        +deleteAlbum(Long id, UserPrincipal currentUser) ResponseEntity~ApiResponse~
    }

    class PhotoService {
        <<Interface>>
        +getAllPhotosByAlbum(Long id, Integer page, Integer size) PagedResponse~PhotoResponse~
    }

    AlbumController --> AlbumService : Dependency
    AlbumController --> PhotoService : Dependency
```

This code demonstrates a Spring Boot REST controller AlbumController that handles HTTP requests related to albums. The class depends on two interfaces, AlbumService and PhotoService, to implement business logic. It includes functionalities such as retrieving all albums, adding an album, retrieving a single album, updating an album, deleting an album, and fetching photos within an album. All methods return either ResponseEntity or PagedResponse and support pagination. Some methods also implement role-based permission control via @PreAuthorize.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class AlbumController"]
    B["Dependency Injection: AlbumService albumService"]
    C["Dependency Injection: PhotoService photoService"]
    D["Exception Handling: handleExceptions(ResponseEntityErrorException)"]
    E["GET /api/albums: getAllAlbums(page, size)"]
    F["POST /api/albums: addAlbum(AlbumRequest, UserPrincipal)"]
    G["GET /api/albums/{id}: getAlbum(id)"]
    H["PUT /api/albums/{id}: updateAlbum(id, AlbumRequest, UserPrincipal)"]
    I["DELETE /api/albums/{id}: deleteAlbum(id, UserPrincipal)"]
    J["GET /api/albums/{id}/photos: getAllPhotosByAlbum(id, page, size)"]
    K["Call: AppUtils.validatePageNumberAndSize"]
    L["Return: albumService.getAllAlbums"]
    M["Return: albumService.addAlbum"]
    N["Return: albumService.getAlbum"]
    O["Return: albumService.updateAlbum"]
    P["Return: albumService.deleteAlbum"]
    Q["Return: photoService.getAllPhotosByAlbum"]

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
    E --> L
    F --> M
    G --> N
    H --> O
    I --> P
    J --> Q
```

This code represents a Spring Boot REST controller for managing album and photo operations. The controller provides functionalities to retrieve all albums, add an album, get a single album, update an album, delete an album, and retrieve all photos within an album. Some operations require user authentication, implemented via @PreAuthorize annotation for permission control. Exception handling is unified through @ExceptionHandler for ResponseEntityErrorException. The controller utilizes AlbumService and PhotoService via dependency injection to execute specific business logic.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| photoService | PhotoService | Using @Autowired to automatically inject an instance of PhotoService. |
| albumService | AlbumService | Automatically inject the AlbumService instance. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| handleExceptions | ResponseEntity<ApiResponse> | Handle the ResponseEntityErrorException and directly return the ApiResponse response entity it contains. |
| addAlbum | ResponseEntity<Album> | This is a Spring Boot POST interface that requires USER role permissions. It accepts a valid AlbumRequest request body and current user information, invokes the albumService to add an album, and returns the response entity. |
| getAllAlbums | PagedResponse<AlbumResponse> | Retrieve paginated data for all albums, supporting custom page numbers and page sizes, with default values used if not specified, and return the paginated response result. |
| getAlbum | ResponseEntity<Album> | This is a Spring Boot GET interface that retrieves album information by ID and returns an album object. |
| deleteAlbum | ResponseEntity<ApiResponse> | API endpoint for deleting an album, requiring USER or ADMIN permissions. It accepts an album ID and current user information, and returns the operation result. |
| getAllPhotosByAlbum | ResponseEntity<PagedResponse<PhotoResponse>> | Retrieve a paginated list of photos from the specified album, supporting custom page numbers and items per page, with default values used if not specified. Returns a paginated response with HTTP status code 200. |
| updateAlbum | ResponseEntity<AlbumResponse> | This is a Spring Boot PUT interface for updating album information. It requires USER or ADMIN permissions, accepts the album ID and new data, and returns the updated album information. |




