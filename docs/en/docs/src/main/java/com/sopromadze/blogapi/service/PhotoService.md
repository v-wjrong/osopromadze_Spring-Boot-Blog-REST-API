# Basic Information

|      |      |
|------|------|
| Name | PhotoService |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/PhotoService.java |
| Package Name | com.sopromadze.blogapi.service |
| Dependencies | ['com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.payload.PhotoRequest', 'com.sopromadze.blogapi.payload.PhotoResponse', 'com.sopromadze.blogapi.security.UserPrincipal'] |
| Brief Description | The PhotoService interface provides photo management functionalities, including paginated retrieval of all photos, fetching a single photo, updating photos, adding photos, deleting photos, and paginated retrieval of photos by album. |

# Description

The PhotoService interface defines photo management functionalities, including paginated retrieval of all photos, fetching a single photo by ID, updating photo information, adding new photos, deleting photos, and paginated retrieval of photos by album ID. All operations return a unified response format, with certain methods requiring validation of current user permissions. The interface supports paginated queries (via page/size parameters) and album filtering (via albumId parameter), with core data interactions implemented through PhotoRequest and PhotoResponse objects.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| PhotoService | interface | The PhotoService interface provides photo management functionalities, including paginated retrieval of all photos, querying by ID, updating, adding, deleting photos, and paginated retrieval of photos by album ID. All operations support user permission verification. |



## Class PhotoService

|      |      |
|------|------|
| Access Modifier | public |
| Type | interface |
| Name | PhotoService |
| Description | The PhotoService interface provides photo management functionalities, including paginated retrieval of all photos, querying by ID, updating, adding, deleting photos, and paginated retrieval of photos by album ID. All operations support user permission verification. |


### UML Class Diagram

```mermaid
classDiagram
    class PhotoService {
        <<Interface>>
        +PagedResponse~PhotoResponse~ getAllPhotos(int page, int size)
        +PhotoResponse getPhoto(Long id)
        +PhotoResponse updatePhoto(Long id, PhotoRequest photoRequest, UserPrincipal currentUser)
        +PhotoResponse addPhoto(PhotoRequest photoRequest, UserPrincipal currentUser)
        +ApiResponse deletePhoto(Long id, UserPrincipal currentUser)
        +PagedResponse~PhotoResponse~ getAllPhotosByAlbum(Long albumId, int page, int size)
    }
```

This code defines an interface named PhotoService, which provides functionalities for CRUD operations and paginated queries on photos. The interface includes six methods: retrieving all photos, fetching a single photo, updating a photo, adding a photo, deleting a photo, and retrieving photos by album ID. All methods involve PhotoResponse or PagedResponse<PhotoResponse> as return types, with some requiring PhotoRequest and UserPrincipal as parameters. The interface is designed to handle photo-related business logic, supporting paginated queries and user permission control.


### Internal Method Call Graph

```mermaid
graph TD
    A["Interface PhotoService"]
    B["Method: PagedResponse<PhotoResponse> getAllPhotos(int page, int size)"]
    C["Method: PhotoResponse getPhoto(Long id)"]
    D["Method: PhotoResponse updatePhoto(Long id, PhotoRequest photoRequest, UserPrincipal currentUser)"]
    E["Method: PhotoResponse addPhoto(PhotoRequest photoRequest, UserPrincipal currentUser)"]
    F["Method: ApiResponse deletePhoto(Long id, UserPrincipal currentUser)"]
    G["Method: PagedResponse<PhotoResponse> getAllPhotosByAlbum(Long albumId, int page, int size)"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
```

This flowchart illustrates the complete method structure of the PhotoService interface, comprising six core methods: getAllPhotos for paginated retrieval of all photos, getPhoto for fetching a single photo by ID, updatePhoto and addPhoto handling photo updates and additions respectively, deletePhoto performing deletion operations, and getAllPhotosByAlbum enabling paginated queries by album. All methods are designed around photo management functionality, with four methods involving user permission verification (via UserPrincipal parameter), reflecting the interface's integrity and security design.

### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| updatePhoto | PhotoResponse | Update photo information interface, which accepts ID, request data, and current user, and returns the updated photo response. |
| addPhoto | PhotoResponse | Add photo interface, which receives photo requests and current user parameters, and returns photo responses. |
| getAllPhotos | PagedResponse<PhotoResponse> | Get a paginated list of photos with parameters for page number and items per page, returning a paginated photo response object. |
| deletePhoto | ApiResponse | Photo deletion API: Delete photos by ID, requires verification of current user permissions. |
| getPhoto | PhotoResponse | Get photo information by specified ID. |
| getAllPhotosByAlbum | PagedResponse<PhotoResponse> | Retrieve a paginated list of photos from an album, with parameters including album ID, page number, and items per page, returning paginated photo response data. |




