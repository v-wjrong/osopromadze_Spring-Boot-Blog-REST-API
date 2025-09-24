# Basic Information

|      |      |
|------|------|
| Name | AlbumService |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/AlbumService.java |
| Package Name | com.sopromadze.blogapi.service |
| Dependencies | ['com.sopromadze.blogapi.model.Album', 'com.sopromadze.blogapi.payload.AlbumResponse', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.payload.request.AlbumRequest', 'com.sopromadze.blogapi.security.UserPrincipal', 'org.springframework.http.ResponseEntity'] |
| Brief Description | The AlbumService interface provides album management functionalities, including paginated query of all albums, adding, retrieving, updating, and deleting albums, as well as paginated query of user albums. |

# Description

The AlbumService interface defines album management functionalities, including methods for paginated retrieval of all albums, adding an album, retrieving a single album, updating an album, deleting an album, and fetching a user's album list. All operations support user permission validation and return responses in a unified format, with paginated queries encapsulated in PagedResponse. Key parameters include page number, items per page, album ID, user information, and request data models.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| AlbumService | interface | The AlbumService interface provides album management functionalities, including paginated querying of all albums, adding, retrieving, updating, and deleting albums, as well as paginated querying of user albums. |



## Class AlbumService

|      |      |
|------|------|
| Access Modifier | public |
| Type | interface |
| Name | AlbumService |
| Description | The AlbumService interface provides album management functionalities, including paginated querying of all albums, adding, retrieving, updating, and deleting albums, as well as paginated querying of user albums. |


### UML Class Diagram

```mermaid
classDiagram
    class AlbumService {
        <<Interface>>
        +PagedResponse~AlbumResponse~ getAllAlbums(int page, int size)
        +ResponseEntity~Album~ addAlbum(AlbumRequest albumRequest, UserPrincipal currentUser)
        +ResponseEntity~Album~ getAlbum(Long id)
        +ResponseEntity~AlbumResponse~ updateAlbum(Long id, AlbumRequest newAlbum, UserPrincipal currentUser)
        +ResponseEntity~ApiResponse~ deleteAlbum(Long id, UserPrincipal currentUser)
        +PagedResponse~Album~ getUserAlbums(String username, int page, int size)
    }

    class PagedResponse~T~ {
        <<GenericType>>
    }
    class ResponseEntity~T~ {
        <<GenericType>>
    }
    class Album {
    }
    class AlbumResponse {
    }
    class AlbumRequest {
    }
    class UserPrincipal {
    }
    class ApiResponse {
    }

    AlbumService --> PagedResponse : Uses generic for paginated results
    AlbumService --> ResponseEntity : Uses generic to encapsulate response entity
    AlbumService --> Album : Operates on album entity
    AlbumService --> AlbumResponse : Returns album response DTO
    AlbumService --> AlbumRequest : Accepts album request DTO
    AlbumService --> UserPrincipal : Depends on current user context
    AlbumService --> ApiResponse : Returns generic API response
```

This class diagram illustrates the `AlbumService` interface and its associated generic types and data transfer objects. The interface defines methods for CRUD operations and paginated queries on albums, utilizing `PagedResponse` and `ResponseEntity` generic classes for pagination and response encapsulation. It relies on entity classes such as `Album` and `AlbumRequest` for data transfer and obtains the current user context through `UserPrincipal`. All methods return standardized response structures, reflecting clear business boundaries and layered design.


### Internal Method Call Graph

```mermaid
graph TD
    A["Interface AlbumService"]
    B["Method: PagedResponse<AlbumResponse> getAllAlbums(int page, int size)"]
    C["Method: ResponseEntity<Album> addAlbum(AlbumRequest albumRequest, UserPrincipal currentUser)"]
    D["Method: ResponseEntity<Album> getAlbum(Long id)"]
    E["Method: ResponseEntity<AlbumResponse> updateAlbum(Long id, AlbumRequest newAlbum, UserPrincipal currentUser)"]
    F["Method: ResponseEntity<ApiResponse> deleteAlbum(Long id, UserPrincipal currentUser)"]
    G["Method: PagedResponse<Album> getUserAlbums(String username, int page, int size)"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
```

This flowchart illustrates the complete method structure of the AlbumService interface. The interface defines six core methods: getAllAlbums for paginated retrieval of all albums, addAlbum for adding an album, getAlbum for fetching a single album by ID, updateAlbum for updating album information, deleteAlbum for deleting an album, and getUserAlbums for retrieving a paginated list of albums for a specified user. All methods explicitly specify return types and parameter types, reflecting the core CRUD operations and paginated query functionality of the album management system.

### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| deleteAlbum | ResponseEntity<ApiResponse> | Delete the album with the specified ID, requiring current user authentication, and return the operation result. |
| addAlbum | ResponseEntity<Album> | Add album interface, which receives album request and current user, and returns album response entity. |
| updateAlbum | ResponseEntity<AlbumResponse> | Update Album Interface: Returns the updated album response entity based on the ID, new album data, and current user information. |
| getAllAlbums | PagedResponse<AlbumResponse> | Retrieve all album information with pagination, using page number and items per page as parameters, returning a paginated response object containing album data. |
| getAlbum | ResponseEntity<Album> | Retrieve album information by specified ID, returning a response entity containing the album. |
| getUserAlbums | PagedResponse<Album> | Get the paginated interface for the user's album list, with parameters including username, page number, and items per page, returning the paginated results of the albums. |




