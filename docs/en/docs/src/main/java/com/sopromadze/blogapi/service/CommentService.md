# Basic Information

|      |      |
|------|------|
| Name | CommentService |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/CommentService.java |
| Package Name | com.sopromadze.blogapi.service |
| Dependencies | ['com.sopromadze.blogapi.model.Comment', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.CommentRequest', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.security.UserPrincipal'] |
| Brief Description | The CommentService interface provides comment management functionalities, including paginated retrieval, addition, querying, updating, and deletion of comments, with support for specifying posts and user permission verification. |

# Description

This interface defines the basic functionalities of a comment service, including paginated retrieval of all comments for a specified post, adding new comments, fetching a single comment, updating comment content, and deleting comments. All operations require specifying a post ID, and some operations require user permission verification. Return types include paginated comment lists, single comment objects, and generic API responses.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| CommentService | interface | The CommentService interface provides comment management functionalities, including paginated retrieval, addition, querying, updating, and deletion of comments, with support for specifying posts and user permission verification. |



## Class CommentService

|      |      |
|------|------|
| Access Modifier | public |
| Type | interface |
| Name | CommentService |
| Description | The CommentService interface provides comment management functionalities, including paginated retrieval, addition, querying, updating, and deletion of comments, with support for specifying posts and user permission verification. |


### UML Class Diagram

```mermaid
classDiagram
    class CommentService {
        <<Interface>>
        +PagedResponse~Comment~ getAllComments(Long postId, int page, int size)
        +Comment addComment(CommentRequest commentRequest, Long postId, UserPrincipal currentUser)
        +Comment getComment(Long postId, Long id)
        +Comment updateComment(Long postId, Long id, CommentRequest commentRequest, UserPrincipal currentUser)
        +ApiResponse deleteComment(Long postId, Long id, UserPrincipal currentUser)
    }

    class PagedResponse~T~ {
        <<Generic>>
    }
    class Comment {
    }
    class CommentRequest {
    }
    class UserPrincipal {
    }
    class ApiResponse {
    }

    CommentService --> PagedResponse : uses
    CommentService --> Comment : returns
    CommentService --> CommentRequest : parameter
    CommentService --> UserPrincipal : parameter
    CommentService --> ApiResponse : returns
```

This class diagram illustrates the `CommentService` interface and its associated generic and entity classes. The interface defines CRUD operations for comments, utilizing `PagedResponse` for paginated comment lists. Operations involve the `CommentRequest` request body and `UserPrincipal` user credentials, with return types including `Comment` and `ApiResponse`. Arrows indicate dependencies between interface method parameters and return values, reflecting the core interaction logic of the comment module.


### Internal Method Call Graph

```mermaid
graph TD
    A["Interface CommentService"]
    B["Method: PagedResponse<Comment> getAllComments(Long postId, int page, int size)"]
    C["Method: Comment addComment(CommentRequest commentRequest, Long postId, UserPrincipal currentUser)"]
    D["Method: Comment getComment(Long postId, Long id)"]
    E["Method: Comment updateComment(Long postId, Long id, CommentRequest commentRequest, UserPrincipal currentUser)"]
    F["Method: ApiResponse deleteComment(Long postId, Long id, UserPrincipal currentUser)"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
```

This flowchart illustrates the five core methods of the `CommentService` interface. The interface defines CRUD operations related to comments, including paginated comment retrieval, comment addition, single comment retrieval, comment update, and comment deletion. Each method explicitly specifies parameter types and return types, demonstrating comprehensive management capabilities for comment data, with three methods requiring user authorization validation (via the `UserPrincipal` parameter).

### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| updateComment | Comment | Update the comment under the specified post, requiring the post ID, comment ID, new comment content, and current user information. |
| addComment | Comment | Method for adding comments: Receives a comment request, post ID, and current user, then returns the comment object. |
| getAllComments | PagedResponse<Comment> | Retrieve a paginated list of comments for a specified post, with parameters including the post ID, page number, and page size, returning the paginated comment data. |
| deleteComment | ApiResponse | Delete Comment API: After verifying the current user's permissions based on the post ID and comment ID, execute the deletion operation. |
| getComment | Comment | Get the comment information for a specified post ID and comment ID. |




