# Basic Information

|      |      |
|------|------|
| Name | CommentController |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/controller/CommentController.java |
| Package Name | com.sopromadze.blogapi.controller |
| Dependencies | ['com.sopromadze.blogapi.model.Comment', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.CommentRequest', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.security.CurrentUser', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.CommentService', 'com.sopromadze.blogapi.utils.AppConstants', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.http.HttpStatus', 'org.springframework.http.ResponseEntity', 'org.springframework.security.access.prepost.PreAuthorize', 'org.springframework.web.bind.annotation.DeleteMapping', 'org.springframework.web.bind.annotation.GetMapping', 'org.springframework.web.bind.annotation.PathVariable', 'org.springframework.web.bind.annotation.PostMapping', 'org.springframework.web.bind.annotation.PutMapping', 'org.springframework.web.bind.annotation.RequestBody', 'org.springframework.web.bind.annotation.RequestMapping', 'org.springframework.web.bind.annotation.RequestParam', 'org.springframework.web.bind.annotation.RestController', 'javax.validation.Valid'] |
| Brief Description | The CommentController handles CRUD operations for post comments, including paginated retrieval, addition, querying, updating, and deletion, requiring user or administrator permissions. |

# Description

The code defines a comment controller that handles REST API requests related to post comments. The controller includes five main methods: retrieving all comments (paginated), adding a comment (requires user permissions), retrieving a single comment, updating a comment (requires user or admin permissions), and deleting a comment (requires user or admin permissions). All methods are associated with a specific post ID and return corresponding HTTP status codes and response data. Adding and updating operations require request body validation, and some operations require authentication.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| CommentController | class | Comment controller class, providing API interfaces for retrieving, adding, updating, and deleting comments, supporting paginated queries and user permission verification. |



## Class CommentController

|      |      |
|------|------|
| Access Modifier | @RestController;@RequestMapping("/api/posts/{postId}/comments");public |
| Type | class |
| Name | CommentController |
| Description | Comment controller class, providing API interfaces for retrieving, adding, updating, and deleting comments, supporting paginated queries and user permission verification. |


### UML Class Diagram

```mermaid
classDiagram
    class CommentController {
        -CommentService commentService
        +getAllComments(Long postId, Integer page, Integer size) ResponseEntity~PagedResponse~Comment~~
        +addComment(CommentRequest commentRequest, Long postId, UserPrincipal currentUser) ResponseEntity~Comment~
        +getComment(Long postId, Long id) ResponseEntity~Comment~
        +updateComment(Long postId, Long id, CommentRequest commentRequest, UserPrincipal currentUser) ResponseEntity~Comment~
        +deleteComment(Long postId, Long id, UserPrincipal currentUser) ResponseEntity~ApiResponse~
    }

    class CommentService {
        <<Interface>>
        +getAllComments(Long postId, Integer page, Integer size) PagedResponse~Comment~
        +addComment(CommentRequest commentRequest, Long postId, UserPrincipal currentUser) Comment
        +getComment(Long postId, Long id) Comment
        +updateComment(Long postId, Long id, CommentRequest commentRequest, UserPrincipal currentUser) Comment
        +deleteComment(Long postId, Long id, UserPrincipal currentUser) ApiResponse
    }

    class Comment {
        // Comment entity class
    }

    class CommentRequest {
        // Comment request DTO
    }

    class PagedResponse~T~ {
        // Generic paginated response class
    }

    class ApiResponse {
        -boolean success
        +getSuccess() boolean
    }

    class UserPrincipal {
        // Current user information
    }

    CommentController --> CommentService : Dependency
    CommentController --> PagedResponse~Comment~ : Returns
    CommentController --> Comment : Returns
    CommentController --> ApiResponse : Returns
    CommentService ..|> Comment : Operates
    CommentService ..|> CommentRequest : Processes
    CommentService ..|> ApiResponse : Generates
```

This diagram illustrates the class structure of a comment controller in Spring Boot. The CommentController utilizes the CommentService interface through dependency injection to perform CRUD operations on comments. The controller receives path parameters and request bodies, returning unified response entities involving the pagination wrapper class PagedResponse and generic response ApiResponse. Permission control is implemented via @PreAuthorize, with core business logic delegated to the CommentService.


### Internal Method Call Graph

```mermaid
graph TD
    A["CommentController"]
    B["Attribute: CommentService commentService"]
    C["Method: getAllComments"]
    D["Method: addComment"]
    E["Method: getComment"]
    F["Method: updateComment"]
    G["Method: deleteComment"]
    H["Invocation: commentService.getAllComments"]
    I["Invocation: commentService.addComment"]
    J["Invocation: commentService.getComment"]
    K["Invocation: commentService.updateComment"]
    L["Invocation: commentService.deleteComment"]
    M["Return: ResponseEntity<PagedResponse<Comment>>"]
    N["Return: ResponseEntity<Comment>"]
    O["Return: ResponseEntity<ApiResponse>"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    C --> H --> M
    D --> I --> N
    E --> J --> N
    F --> K --> N
    G --> L --> O
```

This code represents a Spring Boot REST controller designed to handle HTTP requests related to comments. It includes five main methods corresponding to operations for retrieving all comments, adding a comment, fetching a single comment, updating a comment, and deleting a comment. Each method delegates business logic processing to CommentService and returns an appropriate HTTP response. Among these, the add, update, and delete operations require users to have corresponding permissions. The entire workflow is clear, with each method having well-defined input parameters and return types, ensuring code readability and maintainability.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| commentService | CommentService | Automatically inject the CommentService instance. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getComment | ResponseEntity<Comment> | This is a Spring Boot GET interface that retrieves comment details by postId and id, returning a Comment object with HTTP status 200. |
| updateComment | ResponseEntity<Comment> | This is a Spring Boot PUT interface designed for updating comments. It requires USER or ADMIN permissions, accepts postId, id, and comment request, and returns the updated comment. |
| addComment | ResponseEntity<Comment> | This is a Spring Boot POST endpoint that requires USER role authorization for adding comments. It accepts a comment request, article ID, and current user information, then returns the newly created comment with a 201 status code. |
| getAllComments | ResponseEntity<PagedResponse<Comment>> | Retrieve a paginated list of comments for a specified post, with default page number and size, returning a paginated response and status code. |
| deleteComment | ResponseEntity<ApiResponse> | Delete comment interface, requires USER or ADMIN permissions, accepts postId and comment id, returns operation result and status code. |




