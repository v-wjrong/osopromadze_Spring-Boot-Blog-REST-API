# Basic Information

|      |      |
|------|------|
| Name | AlbumServiceImpl |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/impl/AlbumServiceImpl.java |
| Package Name | com.sopromadze.blogapi.service.impl |
| Dependencies | ['com.sopromadze.blogapi.exception.BlogapiException', 'com.sopromadze.blogapi.exception.ResourceNotFoundException', 'com.sopromadze.blogapi.model.Album', 'com.sopromadze.blogapi.model.role.RoleName', 'com.sopromadze.blogapi.model.user.User', 'com.sopromadze.blogapi.payload.AlbumResponse', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.payload.request.AlbumRequest', 'com.sopromadze.blogapi.repository.AlbumRepository', 'com.sopromadze.blogapi.repository.UserRepository', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.AlbumService', 'com.sopromadze.blogapi.utils.AppUtils', 'org.modelmapper.ModelMapper', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.data.domain.Page', 'org.springframework.data.domain.PageRequest', 'org.springframework.data.domain.Pageable', 'org.springframework.data.domain.Sort', 'org.springframework.http.HttpStatus', 'org.springframework.http.ResponseEntity', 'org.springframework.security.core.authority.SimpleGrantedAuthority', 'org.springframework.stereotype.Service', 'java.util.Arrays', 'java.util.Collections', 'java.util.List', 'com.sopromadze.blogapi.utils.AppConstants.ID'] |
| Brief Description | AlbumServiceImpl implements the AlbumService interface, providing CRUD functionalities for albums, including paginated queries, user permission validation, and exception handling. |

# Description

AlbumServiceImpl is a service class that implements the AlbumService interface, providing album-related functionalities. It includes methods for retrieving all albums, adding an album, fetching a single album, updating an album, deleting an album, and retrieving user albums. Data operations are performed via AlbumRepository and UserRepository, with object mapping handled by ModelMapper. Permission control ensures that only the album owner or an administrator can execute update and delete operations. Pagination queries support sorting by creation time in descending order, returning an empty list for no results. Exception handling covers cases such as resource not found and insufficient permissions.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| AlbumServiceImpl | class | AlbumServiceImpl implements the AlbumService interface, providing CRUD functionalities for albums, including paginated queries, addition, updates, deletion, and user album queries, with permission control and exception handling. |



## Class AlbumServiceImpl

|      |      |
|------|------|
| Access Modifier | @Service;public |
| Type | class |
| Name | AlbumServiceImpl |
| Description | AlbumServiceImpl implements the AlbumService interface, providing CRUD functionalities for albums, including paginated queries, addition, updates, deletion, and user album queries, with permission control and exception handling. |


### UML Class Diagram

```mermaid
classDiagram
    class AlbumServiceImpl {
        -AlbumRepository albumRepository
        -UserRepository userRepository
        -ModelMapper modelMapper
        +PagedResponse~AlbumResponse~ getAllAlbums(int page, int size)
        +ResponseEntity~Album~ addAlbum(AlbumRequest albumRequest, UserPrincipal currentUser)
        +ResponseEntity~Album~ getAlbum(Long id)
        +ResponseEntity~AlbumResponse~ updateAlbum(Long id, AlbumRequest newAlbum, UserPrincipal currentUser)
        +ResponseEntity~ApiResponse~ deleteAlbum(Long id, UserPrincipal currentUser)
        +PagedResponse~Album~ getUserAlbums(String username, int page, int size)
    }

    class AlbumRepository {
        <<Interface>>
        +findAll(Pageable pageable) Page~Album~
        +findById(Long id) Optional~Album~
        +save(Album entity) Album
        +deleteById(Long id) void
        +findByCreatedBy(Long userId, Pageable pageable) Page~Album~
    }

    class UserRepository {
        <<Interface>>
        +getUser(UserPrincipal principal) User
        +getUserByName(String username) User
    }

    class ModelMapper {
        +map(Object source, Class~R~ destinationType) R
    }

    class Album {
        // Attributes and methods omitted
    }

    class User {
        // Attributes and methods omitted
    }

    class AlbumRequest {
        // Attributes and methods omitted
    }

    class AlbumResponse {
        // Attributes and methods omitted
    }

    class PagedResponse~T~ {
        // Attributes and methods omitted
    }

    class UserPrincipal {
        // Attributes and methods omitted
    }

    class ApiResponse {
        // Attributes and methods omitted
    }

    AlbumServiceImpl --> AlbumRepository : depends on
    AlbumServiceImpl --> UserRepository : depends on
    AlbumServiceImpl --> ModelMapper : depends on
    AlbumServiceImpl --> Album : depends on
    AlbumServiceImpl --> User : depends on
    AlbumServiceImpl --> AlbumRequest : depends on
    AlbumServiceImpl --> AlbumResponse : depends on
    AlbumServiceImpl --> PagedResponse : depends on
    AlbumServiceImpl --> UserPrincipal : depends on
    AlbumServiceImpl --> ApiResponse : depends on
```

This code demonstrates an album service implementation class `AlbumServiceImpl`, which implements the `AlbumService` interface and provides CRUD functionalities for albums. The class interacts with the database through `AlbumRepository` and `UserRepository`, and uses `ModelMapper` for object mapping conversion. Key functionalities include retrieving all albums, adding an album, fetching a single album, updating an album, deleting an album, and retrieving a user's album list. The class diagram clearly illustrates the dependency relationships between `AlbumServiceImpl` and other classes, including data access layer interfaces, model classes, and utility classes.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class AlbumServiceImpl"]
    B["Constants: CREATED_AT, ALBUM_STR, YOU_DON_T_HAVE_PERMISSION..."]
    C["Dependency Injections: AlbumRepository, UserRepository, ModelMapper"]
    D["Method: getAllAlbums(int page, int size)"]
    E["Method: addAlbum(AlbumRequest albumRequest, UserPrincipal currentUser)"]
    F["Method: getAlbum(Long id)"]
    G["Method: updateAlbum(Long id, AlbumRequest newAlbum, UserPrincipal currentUser)"]
    H["Method: deleteAlbum(Long id, UserPrincipal currentUser)"]
    I["Method: getUserAlbums(String username, int page, int size)"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I

    D --> D1["Validate pagination parameters"]
    D --> D2["Create page request"]
    D --> D3["Query paginated album data"]
    D --> D4["Handle empty results"]
    D --> D5["Map response objects"]

    E --> E1["Get user entity"]
    E --> E2["Create new album"]
    E --> E3["Map request data"]
    E --> E4["Save album"]
    E --> E5["Return creation response"]

    G --> G1["Check permissions"]
    G --> G2["Update album attributes"]
    G --> G3["Save updates"]
    G --> G4["Map response objects"]
    G --> G5["Return unauthorized exception"]

    H --> H1["Check permissions"]
    H --> H2["Delete album"]
    H --> H3["Return success response"]
    H --> H4["Return unauthorized exception"]
```

This flowchart illustrates the core structure and main method invocation relationships of the AlbumServiceImpl class. The class contains five key business methods: paginated query for all albums, adding an album, retrieving a single album, updating an album, deleting an album, and querying albums by user. Each method clearly displays internal processing steps, particularly critical flows such as permission validation, data transformation, and exception handling. Arrows between methods indicate invocation sequences, reflecting the complete processing chain from parameter validation to database operations and response construction.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| userRepository | UserRepository | Automatically inject the UserRepository instance. |
| albumRepository | AlbumRepository | Automatically inject the AlbumRepository instance. |
| CREATED_AT = "createdAt" | String | Define the constant string CREATED_AT with the value "createdAt". |
| ALBUM_STR = "Album" | String | Define a private static constant ALBUM_STR with the value "Album". |
| YOU_DON_T_HAVE_PERMISSION_TO_MAKE_THIS_OPERATION = "You don't have permission to make this operation" | String | You do not have permission to perform this operation. |
| modelMapper | ModelMapper | Use @Autowired to automatically inject the ModelMapper object for model conversion. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| addAlbum | ResponseEntity<Album> | This method is used to add an album, which receives an album request and current user information, maps the request data to an album object, sets the user, saves it, and finally returns a response indicating successful creation. |
| getAllAlbums | PagedResponse<AlbumResponse> | This method paginates and queries all albums, retrieves data in descending order of creation time after validating parameters. It returns an empty list if no results are found; otherwise, it maps the data to response objects and returns pagination information. |
| getAlbum | ResponseEntity<Album> | This is a Java method that retrieves album information from the database by ID. If the album does not exist, it throws an exception. Upon success, it returns the album object along with HTTP status code 200. |
| updateAlbum | ResponseEntity<AlbumResponse> | Methods for updating album information: check user permissions, modify the title, and return the update result; throw an exception if no permission is granted. |
| deleteAlbum | ResponseEntity<ApiResponse> | API method for deleting an album. After verifying user permissions, it performs the deletion operation. Returns a confirmation message upon success, or throws an exception if permissions are insufficient. |
| getUserAlbums | PagedResponse<Album> | This method queries user albums by username with pagination, returning a paginated response that includes the album list, page number, page size, total count, total pages, and whether it is the last page. An empty list is returned if no data is found. |




