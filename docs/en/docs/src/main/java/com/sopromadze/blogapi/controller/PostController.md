# Basic Information

|      |      |
|------|------|
| Name | PostController |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/controller/PostController.java |
| Package Name | com.sopromadze.blogapi.controller |
| Dependencies | ['com.sopromadze.blogapi.model.Post', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.payload.PostRequest', 'com.sopromadze.blogapi.payload.PostResponse', 'com.sopromadze.blogapi.security.CurrentUser', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.PostService', 'com.sopromadze.blogapi.utils.AppConstants', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.http.HttpStatus', 'org.springframework.http.ResponseEntity', 'org.springframework.security.access.prepost.PreAuthorize', 'org.springframework.web.bind.annotation.DeleteMapping', 'org.springframework.web.bind.annotation.GetMapping', 'org.springframework.web.bind.annotation.PathVariable', 'org.springframework.web.bind.annotation.PostMapping', 'org.springframework.web.bind.annotation.PutMapping', 'org.springframework.web.bind.annotation.RequestBody', 'org.springframework.web.bind.annotation.RequestMapping', 'org.springframework.web.bind.annotation.RequestParam', 'org.springframework.web.bind.annotation.RestController', 'javax.validation.Valid'] |
| Brief Description | The PostController provides APIs for article management, including paginated retrieval of all articles, fetching articles by category/tag, and adding/retrieving/updating/deleting articles. Some operations require user or administrator permissions. |

# Description

This is a controller class for handling article-related requests, containing multiple endpoints. It provides functionalities to retrieve all articles, fetch articles by category or tag, obtain a single article, add an article, update an article, and delete an article. Article retrieval supports pagination parameters, defaulting to the values defined in application constants. Adding an article requires user role permissions, while updating and deleting articles require user or admin permissions. All operations are processed through the PostService and return corresponding response entities.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| PostController | class | The PostController provides APIs for article management, including paginated retrieval of all articles, fetching articles by category or tag, adding new articles (requires user permissions), retrieving a single article, updating articles (requires user or admin permissions), and deleting articles (requires user or admin permissions). |



## Class PostController

|      |      |
|------|------|
| Access Modifier | @RestController;@RequestMapping("/api/posts");public |
| Type | class |
| Name | PostController |
| Description | The PostController provides APIs for article management, including paginated retrieval of all articles, fetching articles by category or tag, adding new articles (requires user permissions), retrieving a single article, updating articles (requires user or admin permissions), and deleting articles (requires user or admin permissions). |


### UML Class Diagram

```mermaid
classDiagram
    class PostController {
        -PostService postService
        +getAllPosts(Integer page, Integer size) ResponseEntity~PagedResponse~Post~~
        +getPostsByCategory(Integer page, Integer size, Long id) ResponseEntity~PagedResponse~Post~~
        +getPostsByTag(Integer page, Integer size, Long id) ResponseEntity~PagedResponse~Post~~
        +addPost(PostRequest postRequest, UserPrincipal currentUser) ResponseEntity~PostResponse~
        +getPost(Long id) ResponseEntity~Post~
        +updatePost(Long id, PostRequest newPostRequest, UserPrincipal currentUser) ResponseEntity~Post~
        +deletePost(Long id, UserPrincipal currentUser) ResponseEntity~ApiResponse~
    }

    class PostService {
        <<Interface>>
        +getAllPosts(Integer page, Integer size) PagedResponse~Post~
        +getPostsByCategory(Long id, Integer page, Integer size) PagedResponse~Post~
        +getPostsByTag(Long id, Integer page, Integer size) PagedResponse~Post~
        +addPost(PostRequest postRequest, UserPrincipal currentUser) PostResponse
        +getPost(Long id) Post
        +updatePost(Long id, PostRequest newPostRequest, UserPrincipal currentUser) Post
        +deletePost(Long id, UserPrincipal currentUser) ApiResponse
    }

    PostController --> PostService : depends on
```

This class diagram illustrates the interaction between PostController and PostService in Spring MVC. As a REST controller, PostController handles CRUD operations for posts through six endpoint methods, including paginated queries, filtering by category/tag, and create/read/update/delete operations. All business logic is delegated to the PostService interface implementation, demonstrating clear separation of responsibilities. The diagram specifically marks PostService as an interface and shows the controller's unidirectional dependency on the service layer, aligning with Spring's dependency injection pattern.


### Internal Method Call Graph

```mermaid
graph TD
    A["PostController"]
    B["Field: PostService postService"]
    C["Method: getAllPosts"]
    D["Method: getPostsByCategory"]
    E["Method: getPostsByTag"]
    F["Method: addPost"]
    G["Method: getPost"]
    H["Method: updatePost"]
    I["Method: deletePost"]
    J["Invokes: postService.getAllPosts"]
    K["Invokes: postService.getPostsByCategory"]
    L["Invokes: postService.getPostsByTag"]
    M["Invokes: postService.addPost"]
    N["Invokes: postService.getPost"]
    O["Invokes: postService.updatePost"]
    P["Invokes: postService.deletePost"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    C --> J
    D --> K
    E --> L
    F --> M
    G --> N
    H --> O
    I --> P
```

This code represents a Spring Boot REST controller for managing blog posts. It provides functionalities to retrieve all posts, fetch posts by category/tag, and add/update/delete posts. The controller delegates business logic to PostService and returns appropriate HTTP responses. Each method corresponds to different HTTP request paths and methods (GET/POST/PUT/DELETE), with some requiring user authentication. The flowchart illustrates the controller's class structure and its invocation relationships with PostService.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| postService | PostService | Automatically inject the PostService service instance. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getPostsByTag | ResponseEntity<PagedResponse<Post>> | Get a paginated list of articles with specified tags, including parameters such as page number, page size, and tag ID, returning paginated results and success status. |
| getPost | ResponseEntity<Post> | This is a Spring Boot GET interface that retrieves post information by ID, returning HTTP status code 200 along with the post data. |
| addPost | ResponseEntity<PostResponse> | This is a Spring Boot controller method that allows users with the USER role to create posts. The method accepts a valid post request and current user information, invokes the service layer to add the post, and returns a 201 status code along with the post response. |
| getAllPosts | ResponseEntity<PagedResponse<Post>> | This is a Spring MVC GET request handling method designed to retrieve all posts with pagination. The method accepts page number and page size parameters, with default values defined by constants, and returns a paginated response along with an HTTP 200 status code. |
| getPostsByCategory | ResponseEntity<PagedResponse<Post>> | Get paginated article list by category ID, supports custom page number and items per page (defaults to preset values), returns paginated results and success status. |
| updatePost | ResponseEntity<Post> | This is a Spring Boot PUT interface for updating a post. It requires USER or ADMIN permissions, accepts an ID, new post content, and current user information, and returns the updated post with a 200 status code. |
| deletePost | ResponseEntity<ApiResponse> | This is an API endpoint for deleting a post, requiring USER or ADMIN permissions. It accepts the post ID and current user information, and returns the operation result. |




