# Basic Information

|      |      |
|------|------|
| Name | controller |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/controller |
| Package Name | docs.src.main.java.com.sopromadze.blogapi.controller |
| Brief Description | The Comment Controller handles the CRUD operations for post comments and requires permission verification. The Tag Controller manages the CRUD operations for tags and supports pagination. The Todo Controller provides a complete REST API for Todos and requires user permissions. The User Controller manages user information, with certain operations requiring admin privileges. The Auth Controller handles login and registration, integrated with JWT. The Photo Controller manages photos and requires permission verification. The Album Controller handles album operations and supports pagination. The Category Controller manages classifications and requires permission verification. The Article Controller handles the CRUD operations for articles and supports pagination. |

# Description

## Overview  
This module is a Spring Boot-based REST API for a blog system, with core responsibilities including user authentication, content management, and resource operations, similar to the backend core of a CMS system. The interface specifications adhere to RESTful design principles, uniformly encapsulating responses using ResponseEntity, incorporating pagination parameters, permission validation (USER/ADMIN roles), and JWT authentication. Key data structures include paginated response bodies (e.g., PageDTO), user credentials (UserPrincipal), and various entities (Post, Comment, etc.). External dependencies include Spring Security (access control), JPA (data persistence), and JWT (authentication). For example, AuthController implements JWT login, while PostController handles paginated article queries.  

## Key Business Scenarios  
The module supports three typical scenarios: user authentication (registration/login), content management (CRUD operations for articles/albums), and access control (role validation). Business processes uniformly follow the "request-service-response" pattern—for instance, adding a comment requires user permission validation and processing via CommentService. Interaction patterns include paginated queries (e.g., fetching tag lists), conditional filtering (e.g., querying articles by category), and state changes (e.g., marking a Todo as completed). Functional completeness is reflected in full lifecycle management—for example, PhotoController covers photo operations from upload to deletion. API types encompass CRUD and state operations, with integration cases including managing personal albums after JWT authentication.


### Package Internal Structure View

```mermaid
graph TD
    controller --> CommentController.java
    controller --> TagController.java
    controller --> TodoController.java
    controller --> UserController.java
    controller --> AuthController.java
    controller --> PhotoController.java
    controller --> AlbumController.java
    controller --> CategoryController.java
    controller --> PostController.java
```

This flowchart illustrates the controller layer structure of a Spring Boot blog API, comprising 9 specific controller classes that handle requests related to comments, tags, todos, users, authentication, photos, albums, categories, and posts respectively. All controllers reside at the same hierarchical level with no nested relationships, directly belonging to the controller node.

# File List

| Name   | Type  | Description |
|-------|------|-------------|
| [CommentController.java](CommentController.md) | file | The CommentController handles CRUD operations for post comments, including paginated retrieval, addition, querying, updating, and deletion, requiring user or administrator permissions. |
| [TagController.java](TagController.md) | file | The TagController provides APIs for tag management, including paginated querying, adding, retrieving, updating, and deleting tags. Certain operations require user or administrator permissions. |
| [TodoController.java](TodoController.md) | file | The TodoController provides REST APIs that support paginated querying, creation, deletion, modification, and completion/undoing of to-do items, requiring USER permissions. |
| [UserController.java](UserController.md) | file | The UserController provides user-related APIs, including fetching the current user, checking username/email availability, retrieving user profiles, managing user posts/albums, as well as adding, deleting, and modifying users, and setting admin permissions, all of which require role-based authentication. |
| [AuthController.java](AuthController.md) | file | The AuthController handles user authentication and registration. The signin interface validates users and returns a JWT token. The signup interface checks for duplicate usernames and emails, creates users, and assigns roles, with the first user being designated as an administrator. |
| [PhotoController.java](PhotoController.md) | file | The PhotoController provides photo APIs: paginated retrieval, addition (requires user permissions), single photo retrieval, update (requires user or admin permissions), and deletion (requires user or admin permissions). |
| [AlbumController.java](AlbumController.md) | file | The AlbumController handles album-related APIs, including retrieving, adding, updating, and deleting albums, as well as fetching album photos, with support for pagination and permission control. |
| [CategoryController.java](CategoryController.md) | file | This is a Spring Boot CategoryController class that provides CRUD APIs for categories. It includes functionalities for paginated querying, adding (requires USER permission), retrieving a single category, updating (requires USER or ADMIN permission), and deleting (requires USER or ADMIN permission). |
| [PostController.java](PostController.md) | file | The PostController provides APIs for article management, including paginated retrieval of all articles, fetching articles by category/tag, and adding/retrieving/updating/deleting articles. Some operations require user or administrator permissions. |


