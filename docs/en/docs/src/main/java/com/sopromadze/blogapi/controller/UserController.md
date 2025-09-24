# Basic Information

|      |      |
|------|------|
| Name | UserController |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/controller/UserController.java |
| Package Name | com.sopromadze.blogapi.controller |
| Dependencies | ['com.sopromadze.blogapi.model.Album', 'com.sopromadze.blogapi.model.Post', 'com.sopromadze.blogapi.model.user.User', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.InfoRequest', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.payload.UserIdentityAvailability', 'com.sopromadze.blogapi.payload.UserProfile', 'com.sopromadze.blogapi.payload.UserSummary', 'com.sopromadze.blogapi.security.CurrentUser', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.AlbumService', 'com.sopromadze.blogapi.service.PostService', 'com.sopromadze.blogapi.service.UserService', 'com.sopromadze.blogapi.utils.AppConstants', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.http.HttpStatus', 'org.springframework.http.ResponseEntity', 'org.springframework.security.access.prepost.PreAuthorize', 'org.springframework.web.bind.annotation.DeleteMapping', 'org.springframework.web.bind.annotation.GetMapping', 'org.springframework.web.bind.annotation.PathVariable', 'org.springframework.web.bind.annotation.PostMapping', 'org.springframework.web.bind.annotation.PutMapping', 'org.springframework.web.bind.annotation.RequestBody', 'org.springframework.web.bind.annotation.RequestMapping', 'org.springframework.web.bind.annotation.RequestParam', 'org.springframework.web.bind.annotation.RestController', 'javax.validation.Valid'] |
| Brief Description | The UserController provides user-related APIs, including fetching the current user, checking username/email availability, retrieving user profiles, managing user posts/albums, as well as adding, deleting, and modifying users, and setting admin permissions, all of which require role-based access control. |

# Description

This is a user management controller class based on the Spring framework, which defines REST API endpoints for handling user-related operations. The main functionalities include retrieving current user information, checking username and email availability, fetching user profiles, managing posts and albums published by users, adding/updating/deleting users, granting or revoking administrator privileges, and setting or updating user information. All endpoints are secured with permission control through annotations, where some operations require administrator privileges while others allow regular user access. The results are uniformly encapsulated in ResponseEntity, including HTTP status codes and response data.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| UserController | class | User controller class, providing user-related APIs, including fetching the current user, checking username and email availability, retrieving user profiles, managing user posts and albums, adding/deleting/modifying users, setting admin permissions, and updating user information. |



## Class UserController

|      |      |
|------|------|
| Access Modifier | @RestController;@RequestMapping("/api/users");public |
| Type | class |
| Name | UserController |
| Description | User controller class, providing user-related APIs, including fetching the current user, checking username and email availability, retrieving user profiles, managing user posts and albums, adding/deleting/modifying users, setting admin permissions, and updating user information. |


### UML Class Diagram

```mermaid
classDiagram
    class UserController {
        -UserService userService
        -PostService postService
        -AlbumService albumService
        +getCurrentUser(UserPrincipal currentUser) ResponseEntity~UserSummary~
        +checkUsernameAvailability(String username) ResponseEntity~UserIdentityAvailability~
        +checkEmailAvailability(String email) ResponseEntity~UserIdentityAvailability~
        +getUSerProfile(String username) ResponseEntity~UserProfile~
        +getPostsCreatedBy(String username, Integer page, Integer size) ResponseEntity~PagedResponse~Post~~
        +getUserAlbums(String username, Integer page, Integer size) ResponseEntity~PagedResponse~Album~~
        +addUser(User user) ResponseEntity~User~
        +updateUser(User newUser, String username, UserPrincipal currentUser) ResponseEntity~User~
        +deleteUser(String username, UserPrincipal currentUser) ResponseEntity~ApiResponse~
        +giveAdmin(String username) ResponseEntity~ApiResponse~
        +takeAdmin(String username) ResponseEntity~ApiResponse~
        +setAddress(UserPrincipal currentUser, InfoRequest infoRequest) ResponseEntity~UserProfile~
    }

    class UserService {
        <<Interface>>
        +getCurrentUser(UserPrincipal currentUser) UserSummary
        +checkUsernameAvailability(String username) UserIdentityAvailability
        +checkEmailAvailability(String email) UserIdentityAvailability
        +getUserProfile(String username) UserProfile
        +addUser(User user) User
        +updateUser(User newUser, String username, UserPrincipal currentUser) User
        +deleteUser(String username, UserPrincipal currentUser) ApiResponse
        +giveAdmin(String username) ApiResponse
        +removeAdmin(String username) ApiResponse
        +setOrUpdateInfo(UserPrincipal currentUser, InfoRequest infoRequest) UserProfile
    }

    class PostService {
        <<Interface>>
        +getPostsByCreatedBy(String username, Integer page, Integer size) PagedResponse~Post~
    }

    class AlbumService {
        <<Interface>>
        +getUserAlbums(String username, Integer page, Integer size) PagedResponse~Album~
    }

    UserController --> UserService : depends on
    UserController --> PostService : depends on
    UserController --> AlbumService : depends on
```

This code demonstrates a Spring Boot REST controller `UserController` that utilizes three service interfaces (`UserService`, `PostService`, and `AlbumService`) through dependency injection to handle user-related HTTP requests. The controller provides various endpoints including retrieving current user information, checking username/email availability, fetching user profiles, managing user posts/albums, adding/updating/deleting users, and administrator privilege management. All methods return `ResponseEntity` wrapped response objects and adhere to RESTful design principles. The class diagram clearly illustrates the dependency relationships between the controller and the three service interfaces.


### Internal Method Call Graph

```mermaid
graph TD
    A["UserController Class"]
    B["Dependency Injection: UserService userService"]
    C["Dependency Injection: PostService postService"]
    D["Dependency Injection: AlbumService albumService"]
    E["Method: getCurrentUser<br>Path: /api/users/me<br>Permission: USER"]
    F["Method: checkUsernameAvailability<br>Path: /api/users/checkUsernameAvailability"]
    G["Method: checkEmailAvailability<br>Path: /api/users/checkEmailAvailability"]
    H["Method: getUSerProfile<br>Path: /api/users/{username}/profile"]
    I["Method: getPostsCreatedBy<br>Path: /api/users/{username}/posts"]
    J["Method: getUserAlbums<br>Path: /api/users/{username}/albums"]
    K["Method: addUser<br>Path: /api/users<br>Permission: ADMIN"]
    L["Method: updateUser<br>Path: /api/users/{username}<br>Permission: USER or ADMIN"]
    M["Method: deleteUser<br>Path: /api/users/{username}<br>Permission: USER or ADMIN"]
    N["Method: giveAdmin<br>Path: /api/users/{username}/giveAdmin<br>Permission: ADMIN"]
    O["Method: takeAdmin<br>Path: /api/users/{username}/takeAdmin<br>Permission: ADMIN"]
    P["Method: setOrUpdateInfo<br>Path: /api/users/setOrUpdateInfo<br>Permission: USER or ADMIN"]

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
    A --> L
    A --> M
    A --> N
    A --> O
    A --> P
```

This flowchart illustrates the structure and functionality of the UserController class, which includes 13 main methods, each with specific paths and permission requirements. The class utilizes three service classes (UserService, PostService, and AlbumService) through dependency injection to implement user information management, permission control, data querying, and other functionalities. The methods can be categorized into user information retrieval (e.g., getCurrentUser), data validation (e.g., checkUsernameAvailability), CRUD operations (e.g., addUser), and permission management (e.g., giveAdmin).

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| userService | UserService | Using @Autowired to automatically inject an instance of UserService. |
| postService | PostService | Using @Autowired to automatically inject an instance of PostService. |
| albumService | AlbumService | Using @Autowired to automatically inject an instance of AlbumService. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getUSerProfile | ResponseEntity<UserProfile> | This is a Spring Boot GET interface that retrieves user profile by username, returning HTTP status code 200 along with the user profile data. |
| getPostsCreatedBy | ResponseEntity<PagedResponse<Post>> | Retrieve a paginated list of posts for a specified username, supporting custom page number and page size with default preset values, returning a paginated response with HTTP status 200. |
| checkEmailAvailability | ResponseEntity<UserIdentityAvailability> | API interface for checking email availability, which verifies whether an email is available through the user service, returning the status and result. |
| checkUsernameAvailability | ResponseEntity<UserIdentityAvailability> | API endpoint for checking username availability. Pass the username parameter via a GET request, which returns the user identity availability status along with HTTP status code 200. |
| giveAdmin | ResponseEntity<ApiResponse> | This is a Spring Boot PUT endpoint with the path "/{username}/giveAdmin", requiring ADMIN authority. It invokes the userService.giveAdmin method to grant admin privileges to a user and returns an ApiResponse with HTTP status code 200. |
| deleteUser | ResponseEntity<ApiResponse> | Delete user interface, requires USER or ADMIN permissions, accepts username parameter, returns operation result. |
| addUser | ResponseEntity<User> | This is a Spring Boot POST interface that requires ADMIN privileges, used to add a user and return a response upon successful creation. |
| getUserAlbums | ResponseEntity<PagedResponse<Album>> | Get a paginated list of user albums interface, with the path parameter as the username, optional query parameters as page number and page size (default values defined by constants), returning a paginated response and status code 200. |
| takeAdmin | ResponseEntity<ApiResponse> | This is a Spring Boot PUT endpoint with the path "/{username}/takeAdmin", requiring ADMIN role permission. Its functionality is to revoke admin privileges from the specified username, returning the operation result with HTTP status code 200. |
| updateUser | ResponseEntity<User> | This is a Spring Boot PUT endpoint with a username parameter in the path, requiring USER or ADMIN permissions. It accepts valid user data, updates the specified user information, and returns the updated user data with a 201 status code. |
| getCurrentUser | ResponseEntity<UserSummary> | Get current user information interface, requires USER permission, returns user summary and 200 status code. |
| setAddress | ResponseEntity<UserProfile> | This is a Spring Boot PUT endpoint with the path "/setOrUpdateInfo", which allows users with USER or ADMIN roles to update their personal information. It accepts the current user and a validated request body, then returns the updated user profile along with a 200 status code. |




