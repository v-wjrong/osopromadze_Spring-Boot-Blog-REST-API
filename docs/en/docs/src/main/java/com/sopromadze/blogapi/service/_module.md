# Basic Information

|      |      |
|------|------|
| Name | service |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service |
| Package Name | docs.src.main.java.com.sopromadze.blogapi.service |
| Brief Description | A Spring Boot-based blog API service that provides management functions for users, articles, photo albums, etc. It supports RESTful interfaces, permission verification, and pagination queries, relying on JPA and ModelMapper. |

# Description

## Overview  
This module is a blog backend service based on Spring Boot, with its core responsibility being the unified management of users, content (articles/albums/photos), and metadata (tags/categories/comments/todos), similar to a lightweight CMS system. The interface specification follows RESTful design, uniformly incorporating pagination (PagedResponse), permission validation (UserPrincipal), and transactional operations. For example, PhotoService queries photos by albumId with pagination. Key data structures include user authentication information (UserPrincipal), pagination encapsulation (PagedResponse), and entity objects (Post/Album/Tag). External dependencies primarily include Spring Data JPA (data access), ModelMapper (DTO conversion), and PasswordEncoder (security encryption).

## Core Business Scenarios  
The module supports comprehensive blog lifecycle management: after registering and logging in via UserService, users can publish articles (PostService associating tags/categories), manage albums (AlbumService binding photos), or comment (CommentService). The interaction pattern follows the "permission validation → business operation → response encapsulation" workflow. For instance, TagService updates require creator permissions. Functional completeness is reflected in the CRUD operations and association constraints of each service, such as TodoService ensuring users only manipulate their own todo items. Typical APIs include paginated queries (e.g., filtering articles by category), conditional filtering (e.g., album photos), and permission management (e.g., role assignment), resembling the permission system of an e-commerce backend. For example, CategoryService supports time-sorted pagination, while PhotoService implements album associations via AlbumRepository.


### Package Internal Structure View

```mermaid
graph TD
    service --> impl
    service --> UserService.java
    service --> PostService.java
    service --> PhotoService.java
    service --> CommentService.java
    service --> TagService.java
    service --> CategoryService.java
    service --> CustomUserDetailsService.java
    service --> TodoService.java
    service --> AlbumService.java
    impl --> PhotoServiceImpl.java
    impl --> CustomUserDetailsServiceImpl.java
    impl --> AlbumServiceImpl.java
    impl --> CommentServiceImpl.java
    impl --> PostServiceImpl.java
    impl --> TagServiceImpl.java
    impl --> UserServiceImpl.java
    impl --> CategoryServiceImpl.java
    impl --> TodoServiceImpl.java
```

This flowchart illustrates the service layer structure of a Spring Boot blog API. The top level is the service interface layer, containing 9 service interface files; the lower level is the implementation layer, comprising 9 corresponding service implementation classes. This layered architecture clearly demonstrates the design principle of separating interfaces from implementations, facilitating maintenance and extensibility.

# File List

| Name   | Type  | Description |
|-------|------|-------------|
| [impl](impl/_module.md) | package | PhotoServiceImpl manages photos, including CRUD operations and permission control. CustomUserDetailsServiceImpl handles user authentication. AlbumServiceImpl manages albums, including permissions and pagination. CommentServiceImpl manages comments, including permission validation. PostServiceImpl manages posts, including pagination and permissions. TagServiceImpl manages tags, including permission control. UserServiceImpl manages users, including permissions and validation. CategoryServiceImpl manages categories, including permissions and pagination. TodoServiceImpl manages to-do items, including permission validation. |
| [UserService.java](UserService.md) | file | The UserService interface defines user management functionalities, including retrieving the current user, checking username and email availability, getting/adding/updating/deleting users, granting/revoking admin privileges, and setting user information. |
| [PostService.java](PostService.md) | file | The PostService interface provides functionality for paginated retrieval of all articles, filtering articles by user, category, or tag, as well as CRUD operations on articles. |
| [PhotoService.java](PhotoService.md) | file | The PhotoService interface provides photo management functionalities, including paginated retrieval of all photos, fetching a single photo, updating photos, adding photos, deleting photos, and paginated retrieval of photos by album. |
| [CommentService.java](CommentService.md) | file | The CommentService interface provides comment management functionalities, including paginated retrieval, addition, querying, updating, and deletion of comments, with support for specifying posts and user permission verification. |
| [TagService.java](TagService.md) | file | The TagService interface provides functionalities for paginated tag retrieval, single tag query, tag addition, update, and deletion, all supporting user permission verification. |
| [CategoryService.java](CategoryService.md) | file | Classification service interface, providing paginated query, query by ID, add, update, and delete classification functions. Some operations require user permission verification. |
| [CustomUserDetailsService.java](CustomUserDetailsService.md) | file | Custom User Details Service Interface, providing methods to load user details by username or email, and to load user details by user ID. |
| [TodoService.java](TodoService.md) | file | The TodoService interface defines CRUD operations for to-do items, including marking as complete/canceling completion, paginated queries, adding, retrieving, updating, and deleting functionalities, all requiring validation of current user permissions. |
| [AlbumService.java](AlbumService.md) | file | The AlbumService interface provides album management functionalities, including paginated querying of all albums, adding, retrieving, updating, and deleting albums, as well as paginated querying of user albums. |


