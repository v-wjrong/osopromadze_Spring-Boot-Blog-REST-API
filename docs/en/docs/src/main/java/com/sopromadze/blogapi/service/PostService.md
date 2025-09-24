# Basic Information

|      |      |
|------|------|
| Name | PostService |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/PostService.java |
| Package Name | com.sopromadze.blogapi.service |
| Dependencies | ['com.sopromadze.blogapi.model.Post', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.payload.PostRequest', 'com.sopromadze.blogapi.payload.PostResponse', 'com.sopromadze.blogapi.security.UserPrincipal'] |
| Brief Description | The PostService interface provides functionality for paginated retrieval of all articles, filtering articles by user, category, or tag, as well as CRUD operations on articles. |

# Description

The PostService interface defines article management functionalities, including paginated retrieval of all articles, filtering articles by user, category, or tag, as well as CRUD operations for articles. Specific methods include: fetching all articles, querying by author, querying by category, querying by tag (all supporting pagination), updating an article (requires user permission validation), deleting an article (requires permission validation), adding a new article (requires user information), and fetching a single article by ID. All paginated queries return a PagedResponse object, while update and add operations involve PostRequest parameters and user validation.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| PostService | interface | The PostService interface provides functionality for paginated retrieval of all articles, filtering articles by user, category, or tag, as well as CRUD operations on articles. |



## Class PostService

|      |      |
|------|------|
| Access Modifier | public |
| Type | interface |
| Name | PostService |
| Description | The PostService interface provides functionality for paginated retrieval of all articles, filtering articles by user, category, or tag, as well as CRUD operations on articles. |


### UML Class Diagram

```mermaid
classDiagram
    class PostService {
        <<Interface>>
        +PagedResponse~Post~ getAllPosts(int page, int size)
        +PagedResponse~Post~ getPostsByCreatedBy(String username, int page, int size)
        +PagedResponse~Post~ getPostsByCategory(Long id, int page, int size)
        +PagedResponse~Post~ getPostsByTag(Long id, int page, int size)
        +Post updatePost(Long id, PostRequest newPostRequest, UserPrincipal currentUser)
        +ApiResponse deletePost(Long id, UserPrincipal currentUser)
        +PostResponse addPost(PostRequest postRequest, UserPrincipal currentUser)
        +Post getPost(Long id)
    }

    class PagedResponse~T~ {
        <<Generic>>
    }
    class Post {
    }
    class PostRequest {
    }
    class UserPrincipal {
    }
    class ApiResponse {
    }
    class PostResponse {
    }

    PostService --> PagedResponse~Post~ : Returns paginated results
    PostService --> Post : Operates on post entity
    PostService --> PostRequest : Receives request data
    PostService --> UserPrincipal : Validates user permissions
    PostService --> ApiResponse : Returns operation status
    PostService --> PostResponse : Returns creation result
```

This code defines a `PostService` interface that primarily provides CRUD operations and paginated queries for posts (Post). The interface includes methods for retrieving all posts, filtering by user/category/tag, and updating/deleting/adding posts, all involving the generic paginated response `PagedResponse` and user permission validation `UserPrincipal`. The class diagram illustrates the interface's dependencies with various data entities (such as `PostRequest`, `ApiResponse`), reflecting the service layer's invocation logic of data objects and response models in a layered architecture design.


### Internal Method Call Graph

```mermaid
graph TD
    A["Interface PostService"]
    B["Method: PagedResponse<Post> getAllPosts(int page, int size)"]
    C["Method: PagedResponse<Post> getPostsByCreatedBy(String username, int page, int size)"]
    D["Method: PagedResponse<Post> getPostsByCategory(Long id, int page, int size)"]
    E["Method: PagedResponse<Post> getPostsByTag(Long id, int page, int size)"]
    F["Method: Post updatePost(Long id, PostRequest newPostRequest, UserPrincipal currentUser)"]
    G["Method: ApiResponse deletePost(Long id, UserPrincipal currentUser)"]
    H["Method: PostResponse addPost(PostRequest postRequest, UserPrincipal currentUser)"]
    I["Method: Post getPost(Long id)"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
```

This flowchart illustrates the 8 core methods of the PostService interface, including paginated queries (by user/category/tag) and CRUD operations. All methods directly belong to the interface node, with arrows indicating the hierarchical relationship between the interface and its methods. The method signatures fully preserve generics, parameter types, and return types, accurately reflecting the contractual capabilities of the interface definition. Notably, paginated queries uniformly use PagedResponse<Post> as the return type, while modification operations involve business objects such as PostRequest and UserPrincipal.

### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getPostsByCreatedBy | PagedResponse<Post> | Get a paginated list of posts created by the specified user, with parameters including username, page number, and items per page. |
| getAllPosts | PagedResponse<Post> | Retrieve a paginated list of posts with parameters for page number and items per page, returning a paginated response object. |
| getPostsByCategory | PagedResponse<Post> | Get a paginated list of posts under the specified category, with parameters including category ID, page number, and items per page, returning a paginated response object. |
| getPostsByTag | PagedResponse<Post> | Get posts by tag ID with pagination, returning a paginated response object. Parameters: tag ID, page number, items per page. |
| updatePost | Post | Update the content of the post with the specified ID, requiring user permission verification. |
| deletePost | ApiResponse | Delete the post with the specified ID, subject to verification of the current user's permissions. |
| addPost | PostResponse | Interface method for adding a post, which accepts a post request and current user parameters, and returns a post response. |
| getPost | Post | Get post information by ID. |




