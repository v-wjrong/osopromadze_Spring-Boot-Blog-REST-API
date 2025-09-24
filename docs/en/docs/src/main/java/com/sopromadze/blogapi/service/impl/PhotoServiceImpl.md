# Basic Information

|      |      |
|------|------|
| Name | PhotoServiceImpl |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/impl/PhotoServiceImpl.java |
| Package Name | com.sopromadze.blogapi.service.impl |
| Dependencies | ['com.sopromadze.blogapi.exception.ResourceNotFoundException', 'com.sopromadze.blogapi.exception.UnauthorizedException', 'com.sopromadze.blogapi.model.Album', 'com.sopromadze.blogapi.model.Photo', 'com.sopromadze.blogapi.model.role.RoleName', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.payload.PhotoRequest', 'com.sopromadze.blogapi.payload.PhotoResponse', 'com.sopromadze.blogapi.repository.AlbumRepository', 'com.sopromadze.blogapi.repository.PhotoRepository', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.PhotoService', 'com.sopromadze.blogapi.utils.AppConstants', 'com.sopromadze.blogapi.utils.AppUtils', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.data.domain.Page', 'org.springframework.data.domain.PageRequest', 'org.springframework.data.domain.Pageable', 'org.springframework.data.domain.Sort', 'org.springframework.security.core.authority.SimpleGrantedAuthority', 'org.springframework.stereotype.Service', 'java.util.ArrayList', 'java.util.Collections', 'java.util.List', 'com.sopromadze.blogapi.utils.AppConstants.ALBUM', 'com.sopromadze.blogapi.utils.AppConstants.CREATED_AT', 'com.sopromadze.blogapi.utils.AppConstants.ID', 'com.sopromadze.blogapi.utils.AppConstants.PHOTO'] |
| Brief Description | PhotoServiceImpl implements the PhotoService interface, providing functionalities for paginated querying, retrieving, updating, adding, and deleting photos. It supports filtering by albums and checks user permissions. |

# Description

PhotoServiceImpl is a Spring service class that implements the PhotoService interface, providing photo management functionalities. It performs data operations by injecting PhotoRepository and AlbumRepository. Key features include retrieving all photos with pagination, fetching a single photo by ID, updating photo information, adding new photos, deleting photos, and retrieving photos by album ID with pagination. All operations incorporate permission validation, allowing only the photo owner or an administrator to modify or delete photos. Paginated query results are encapsulated in PagedResponse, containing information such as photo ID, title, URL, thumbnail URL, and associated album ID. Exception handling covers scenarios like resource not found and unauthorized access.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| PhotoServiceImpl | class | PhotoService implementation class, providing paginated query, retrieval, update, addition, and deletion functionalities for photos, supporting album-based filtering, and including permission validation. |



## Class PhotoServiceImpl

|      |      |
|------|------|
| Access Modifier | @Service;public |
| Type | class |
| Name | PhotoServiceImpl |
| Description | PhotoService implementation class, providing paginated query, retrieval, update, addition, and deletion functionalities for photos, supporting album-based filtering, and including permission validation. |


### UML Class Diagram

```mermaid
classDiagram
    class PhotoServiceImpl {
        -PhotoRepository photoRepository
        -AlbumRepository albumRepository
        +PagedResponse~PhotoResponse~ getAllPhotos(int page, int size)
        +PhotoResponse getPhoto(Long id)
        +PhotoResponse updatePhoto(Long id, PhotoRequest photoRequest, UserPrincipal currentUser)
        +PhotoResponse addPhoto(PhotoRequest photoRequest, UserPrincipal currentUser)
        +ApiResponse deletePhoto(Long id, UserPrincipal currentUser)
        +PagedResponse~PhotoResponse~ getAllPhotosByAlbum(Long albumId, int page, int size)
    }
    <<Interface>> PhotoService {
        <<Interface>>
        +PagedResponse~PhotoResponse~ getAllPhotos(int page, int size)
        +PhotoResponse getPhoto(Long id)
        +PhotoResponse updatePhoto(Long id, PhotoRequest photoRequest, UserPrincipal currentUser)
        +PhotoResponse addPhoto(PhotoRequest photoRequest, UserPrincipal currentUser)
        +ApiResponse deletePhoto(Long id, UserPrincipal currentUser)
        +PagedResponse~PhotoResponse~ getAllPhotosByAlbum(Long albumId, int page, int size)
    }
    class PhotoRepository {
        <<Repository>>
        +Page~Photo~ findAll(Pageable pageable)
        +Optional~Photo~ findById(Long id)
        +Photo save(Photo photo)
        +void deleteById(Long id)
        +Page~Photo~ findByAlbumId(Long albumId, Pageable pageable)
    }
    class AlbumRepository {
        <<Repository>>
        +Optional~Album~ findById(Long id)
    }
    class Photo {
        +Long id
        +String title
        +String url
        +String thumbnailUrl
        +Album album
    }
    class Album {
        +Long id
        +User user
    }
    class User {
        +Long id
    }
    class UserPrincipal {
        +Long id
        +Set~GrantedAuthority~ authorities
    }
    class PhotoRequest {
        +String title
        +String url
        +String thumbnailUrl
        +Long albumId
    }
    class PhotoResponse {
        +Long id
        +String title
        +String url
        +String thumbnailUrl
        +Long albumId
    }
    class PagedResponse~T~ {
        +List~T~ content
        +int page
        +int size
        +long totalElements
        +int totalPages
        +boolean last
    }
    class ApiResponse {
        +Boolean success
        +String message
    }

    PhotoServiceImpl --> PhotoRepository : depends on
    PhotoServiceImpl --> AlbumRepository : depends on
    PhotoServiceImpl ..|> PhotoService : implements
    PhotoRepository --> Photo : operates
    AlbumRepository --> Album : operates
    Photo --> Album : associates with
    Album --> User : associates with
    PhotoServiceImpl --> PhotoRequest : uses
    PhotoServiceImpl --> PhotoResponse : returns
    PhotoServiceImpl --> PagedResponse~PhotoResponse~ : returns
    PhotoServiceImpl --> ApiResponse : returns
    PhotoServiceImpl --> UserPrincipal : uses
```

This code demonstrates a photo service implementation class (PhotoServiceImpl) and its related components. PhotoServiceImpl implements the PhotoService interface, providing CRUD operations and paginated query functionality for photos. It relies on PhotoRepository and AlbumRepository for data access, operating on Photo and Album entity classes. The class diagram clearly illustrates the relationships between components, including the inheritance relationship between service implementation and interface, dependency relationships with repositories, and interaction with data transfer objects (such as PhotoRequest, PhotoResponse). The overall architecture follows layered design principles, where the service layer accesses data through the repository layer and returns well-encapsulated response objects.


### Internal Method Call Graph

```mermaid
graph TD
    A["PhotoServiceImpl Class"]
    B["Dependency Injection: PhotoRepository"]
    C["Dependency Injection: AlbumRepository"]
    D["Method: getAllPhotos(int page, int size)"]
    E["Method: getPhoto(Long id)"]
    F["Method: updatePhoto(Long id, PhotoRequest, UserPrincipal)"]
    G["Method: addPhoto(PhotoRequest, UserPrincipal)"]
    H["Method: deletePhoto(Long id, UserPrincipal)"]
    I["Method: getAllPhotosByAlbum(Long albumId, int page, int size)"]
    J["Subprocess: validatePageNumberAndSize"]
    K["Subprocess: PageRequest.of"]
    L["Subprocess: photoRepository.findAll"]
    M["Subprocess: Build PhotoResponse List"]
    N["Subprocess: Check Empty Results"]
    O["Subprocess: photoRepository.findById"]
    P["Subprocess: Permission Check"]
    Q["Subprocess: photoRepository.save"]
    R["Subprocess: photoRepository.deleteById"]
    S["Subprocess: photoRepository.findByAlbumId"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    D --> J
    D --> K
    D --> L
    D --> M
    D --> N
    E --> O
    F --> O
    F --> P
    F --> Q
    G --> P
    G --> Q
    H --> O
    H --> P
    H --> R
    I --> J
    I --> K
    I --> S
    I --> M
```

This flowchart illustrates the complete structure of the PhotoServiceImpl class, comprising 6 main methods and 12 subprocesses. The class injects two dependencies, PhotoRepository and AlbumRepository, via @Autowired. Core methods involve CRUD operations for photos and paginated queries. Each method includes subprocesses such as data validation, permission checks, and database operations, with updatePhoto/addPhoto/deletePhoto methods containing strict user permission verification logic. Pagination query methods (getAllPhotos/getAllPhotosByAlbum) follow a unified process for page parameter validation and response format construction.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| photoRepository | PhotoRepository | Using @Autowired to automatically inject an instance of PhotoRepository. |
| albumRepository | AlbumRepository | Automatically inject the album repository instance. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getAllPhotos | PagedResponse<PhotoResponse> | Retrieve the photo list with pagination, validate the parameters, query in descending order of creation time, convert to response objects, and return the paginated results. |
| getPhoto | PhotoResponse | This method retrieves a photo from the library by ID, throws an exception if it does not exist, and returns a response object containing the photo ID, title, URL, thumbnail URL, and album ID. |
| updatePhoto | PhotoResponse | Method for updating photo information: Check user permissions, verify the existence of the album and photo, update the photo title, thumbnail, and associated album, then return the updated photo information or an insufficient permissions error. |
| addPhoto | PhotoResponse | The method `addPhoto` receives an album ID and user information, verifies permissions, then saves the photo data. It returns the photo information upon success and throws an exception if permissions are insufficient. |
| deletePhoto | ApiResponse | Method to delete photos: Check user permissions. Administrators or album owners can delete; otherwise, an unauthorized exception is thrown. A success message is returned upon successful deletion. |
| getAllPhotosByAlbum | PagedResponse<PhotoResponse> | This method queries photos by page based on the album ID and returns a response object containing the photo list and pagination information. It first validates the pagination parameters, then queries in descending order of creation time, and finally encapsulates the response data. |




