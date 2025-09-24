# Basic Information

|      |      |
|------|------|
| Name | CommentServiceImpl |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/impl/CommentServiceImpl.java |
| Package Name | com.sopromadze.blogapi.service.impl |
| Dependencies | ['com.sopromadze.blogapi.exception.BlogapiException', 'com.sopromadze.blogapi.exception.ResourceNotFoundException', 'com.sopromadze.blogapi.model.Comment', 'com.sopromadze.blogapi.model.Post', 'com.sopromadze.blogapi.model.role.RoleName', 'com.sopromadze.blogapi.model.user.User', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.CommentRequest', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.repository.CommentRepository', 'com.sopromadze.blogapi.repository.PostRepository', 'com.sopromadze.blogapi.repository.UserRepository', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.CommentService', 'com.sopromadze.blogapi.utils.AppUtils', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.data.domain.Page', 'org.springframework.data.domain.PageRequest', 'org.springframework.data.domain.Pageable', 'org.springframework.data.domain.Sort', 'org.springframework.http.HttpStatus', 'org.springframework.security.core.authority.SimpleGrantedAuthority', 'org.springframework.stereotype.Service'] |
| Brief Description | Comment service implementation class, providing CRUD operations for comments, including permission validation and paginated queries. |

# Description

The code implements a comment service class that includes functionalities for retrieving, adding, updating, and deleting comments. It utilizes comment, post, and user repositories through dependency injection. The methods include paginated retrieval of post comments, adding a new comment (with user and post validation), fetching a single comment (with ownership validation), updating a comment (with permission and ownership validation), and deleting a comment (with permission and ownership validation). All operations enforce strict permission and validity checks, with unauthorized or invalid operations throwing corresponding exceptions.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| CommentServiceImpl | class | Comment service implementation class, providing functionalities for paginated querying, adding, retrieving, updating, and deleting comments, including permission validation and exception handling. |



## Class CommentServiceImpl

|      |      |
|------|------|
| Access Modifier | @Service;public |
| Type | class |
| Name | CommentServiceImpl |
| Description | Comment service implementation class, providing functionalities for paginated querying, adding, retrieving, updating, and deleting comments, including permission validation and exception handling. |


### UML Class Diagram

```mermaid
classDiagram
    class CommentServiceImpl {
        -CommentRepository commentRepository
        -PostRepository postRepository
        -UserRepository userRepository
        +PagedResponse~Comment~ getAllComments(Long postId, int page, int size)
        +Comment addComment(CommentRequest commentRequest, Long postId, UserPrincipal currentUser)
        +Comment getComment(Long postId, Long id)
        +Comment updateComment(Long postId, Long id, CommentRequest commentRequest, UserPrincipal currentUser)
        +ApiResponse deleteComment(Long postId, Long id, UserPrincipal currentUser)
    }

    class CommentRepository {
        <<Interface>>
        +Page~Comment~ findByPostId(Long postId, Pageable pageable)
        +Optional~Comment~ findById(Long id)
        +Comment save(Comment comment)
        +void deleteById(Long id)
    }

    class PostRepository {
        <<Interface>>
        +Optional~Post~ findById(Long id)
    }

    class UserRepository {
        <<Interface>>
        +User getUser(UserPrincipal currentUser)
    }

    class Comment {
        +Long id
        +String body
        +User user
        +Post post
        +String name
        +String email
    }

    class Post {
        +Long id
    }

    class User {
        +Long id
        +String username
        +String email
    }

    class UserPrincipal {
        +Long getId()
        +String getUsername()
        +String getEmail()
        +Collection~GrantedAuthority~ getAuthorities()
    }

    class CommentRequest {
        +String body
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

    CommentServiceImpl --> CommentRepository : depends
    CommentServiceImpl --> PostRepository : depends
    CommentServiceImpl --> UserRepository : depends
    CommentServiceImpl --> Comment : creates/returns
    CommentServiceImpl --> PagedResponse~Comment~ : returns
    CommentServiceImpl --> ApiResponse : returns
    Comment --> Post : associates
    Comment --> User : associates
    UserRepository --> User : returns
    PostRepository --> Post : returns
```

This code implements a comment service with core functionalities including retrieving comment lists, adding comments, fetching single comments, updating comments, and deleting comments. The service utilizes comment repository, post repository, and user repository through dependency injection for data operations, while implementing permission validation and business logic processing. The class diagram illustrates the relationships between the service and various repositories/entity classes, as well as the structure of data transfer objects.


### Internal Method Call Graph

```mermaid
graph TD
    A["CommentServiceImpl"]
    B["Constant Definitions"]
    C["Repository Dependency Injection"]
    D["Method: getAllComments"]
    E["Method: addComment"]
    F["Method: getComment"]
    G["Method: updateComment"]
    H["Method: deleteComment"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H

    D --> D1["Validate Pagination Parameters"]
    D --> D2["Create Pagination Object"]
    D --> D3["Query Comments"]
    D --> D4["Return Paginated Results"]

    E --> E1["Find Post"]
    E --> E2["Get User"]
    E --> E3["Create Comment"]
    E --> E4["Set Attributes"]
    E --> E5["Save Comment"]

    F --> F1["Find Post"]
    F --> F2["Find Comment"]
    F --> F3["Verify Ownership"]
    F --> F4["Return Comment or Exception"]

    G --> G1["Find Post"]
    G --> G2["Find Comment"]
    G --> G3["Verify Ownership"]
    G --> G4["Verify Permissions"]
    G --> G5["Update Comment or Exception"]

    H --> H1["Find Post"]
    H --> H2["Find Comment"]
    H --> H3["Verify Ownership"]
    H --> H4["Verify Permissions"]
    H --> H5["Delete Comment or Exception"]
```

This flowchart illustrates the core structure and method invocation relationships of the CommentServiceImpl class. The class contains five main methods: get paginated comments, add comment, get single comment, update comment, and delete comment. Each method follows a "query-validate-operate" logical flow, involving interactions with PostRepository and CommentRepository, along with strict permission and ownership verification. Exception handling runs throughout to ensure data consistency and security.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| postRepository | PostRepository | Using @Autowired to automatically inject an instance of PostRepository. |
| COMMENT_DOES_NOT_BELONG_TO_POST = "Comment does not belong to post" | String | Constant definition: Error message indicating that a comment does not belong to a post. |
| commentRepository | CommentRepository | Using @Autowired to automatically inject the CommentRepository instance. |
| userRepository | UserRepository | Automatically inject the UserRepository instance. |
| POST_STR = "Post" | String | Define a static constant string POST_STR with the value "Post". |
| COMMENT_STR = "Comment" | String | Define a constant string COMMENT_STR with the value "Comment". |
| ID_STR = "id" | String | Define a private static constant string ID_STR with the value "id". |
| THIS_COMMENT = " this comment" | String | Define a private static constant THIS_COMMENT with the value " this comment". |
| YOU_DON_T_HAVE_PERMISSION_TO = "You don't have permission to " | String | Define constant strings to prompt users that they do not have permission to perform the operation. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| addComment | Comment | This method adds a comment to the specified post, verifies the post's existence, associates user information, and saves the comment. |
| getComment | Comment | This method retrieves the comments of a specified article by ID, verifies if the comments belong to the matching article, and returns the comments; otherwise, it throws an exception. |
| updateComment | Comment | Update comment method: Verify the ownership of the post and comment, validate user permissions (owner or administrator), update the comment content and save it; otherwise, throw a permission exception. |
| deleteComment | ApiResponse | This method deletes the specified comment, first verifying the comment's associated article and user permissions. Only the comment author or an administrator is permitted to delete it; otherwise, an exception is thrown. |
| getAllComments | PagedResponse<Comment> | This method retrieves comments paginated by post ID, validates the pagination parameters, sorts them in descending order by creation time, and returns a response object containing the comment list and pagination information. |




