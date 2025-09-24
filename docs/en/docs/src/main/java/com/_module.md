# Basic Information

|      |      |
|------|------|
| Name | com |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com |
| Package Name | docs.src.main.java.com |
| Brief Description | This is a Spring Boot-based blog system REST API, featuring user authentication, content management, and permission control. It employs JWT authentication, Spring Security permission validation, and JPA for data persistence. Modules include controllers, service layer, data access layer, exception handling, and DTO transfer objects. It supports paginated queries, conditional filtering, CRUD operations, and implements frontend-backend separation with full lifecycle management. |

# Description

## Overview  
This module is a Spring Boot-based backend for a blog system, with core responsibilities including user authentication, content management, and data persistence, functioning as a lightweight CMS system. The interface specifications adhere to RESTful design, uniformly employing JWT authentication, pagination parameters, and permission validation (USER/ADMIN roles). Key data structures include the paginated response body (PageDTO), user credentials (UserPrincipal), entity classes (Post/Comment, etc.), and DTOs (e.g., AlbumRequest). External dependencies include Spring Security, JPA, JWT, Lombok, and ModelMapper. For example, AuthController implements JWT login, while PostRepository supports derived queries.  

The module adopts a layered architecture: Controllers handle HTTP requests, Services execute business logic, and Repositories manage data access. The security layer implements token validation via JwtAuthenticationFilter, and the exception handling layer uniformly encapsulates error responses. The configuration layer manages CORS and audit tracking, while the DTO layer standardizes data interaction formats. For instance, album management involves the call chain AlbumController → AlbumService → AlbumRepository.  

## Core Business Scenarios  
The module supports three types of core scenarios: 1) User authentication (registration/login/JWT issuance), such as LoginRequest triggering token generation; 2) Content management (CRUD for articles/albums/comments), such as PostService's paginated query with associated tags; 3) Permission control (role validation/operation auditing), similar to the gateway authentication pattern. Business processes follow the "validate → execute business → encapsulate response" model. For example, adding a comment requires permission validation and processing via CommentService.  

Interaction patterns include paginated queries (e.g., filtering articles by category), conditional filtering (e.g., UserRepository.findByEmail), and state changes (e.g., marking a Todo as completed). Functional completeness is reflected in full lifecycle management, such as PhotoService covering operations from upload to deletion. Typical APIs include basic CRUD operations (e.g., PostController), associated queries (e.g., album photos), and permission management (e.g., role assignment). Integration examples include managing personal albums after JWT authentication, with standardized error responses returned in case of exceptions.


### Package Internal Structure View

```mermaid
graph TD
    blogapi --> BlogApiApplication.java
    blogapi --> controller
    blogapi --> repository
    blogapi --> utils
    blogapi --> security
    blogapi --> exception
    blogapi --> service
    blogapi --> payload
    blogapi --> model
    blogapi --> config
    controller --> CommentController.java
    controller --> TagController.java
    controller --> TodoController.java
    controller --> UserController.java
    controller --> AuthController.java
    controller --> PhotoController.java
    controller --> AlbumController.java
    controller --> CategoryController.java
    controller --> PostController.java
    repository --> TodoRepository.java
    repository --> RoleRepository.java
    repository --> UserRepository.java
    repository --> PhotoRepository.java
    repository --> AlbumRepository.java
    repository --> CategoryRepository.java
    repository --> TagRepository.java
    repository --> CommentRepository.java
    repository --> PostRepository.java
    utils --> AppUtils.java
    utils --> AppConstants.java
    security --> JwtTokenProvider.java
    security --> UserPrincipal.java
    security --> JwtAuthenticationEntryPoint.java
    security --> JwtAuthenticationFilter.java
    security --> CurrentUser.java
    exception --> ResponseEntityErrorException.java
    exception --> BlogapiException.java
    exception --> BadRequestException.java
    exception --> UnauthorizedException.java
    exception --> AccessDeniedException.java
    exception --> AppException.java
    exception --> RestControllerExceptionHandler.java
    exception --> ResourceNotFoundException.java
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
    payload --> request
    payload --> ApiResponse.java
    payload --> DateAuditPayload.java
    payload --> PagedResponse.java
    payload --> LoginRequest.java
    payload --> UserSummary.java
    payload --> PhotoResponse.java
    payload --> InfoRequest.java
    payload --> UserIdentityAvailability.java
    payload --> PhotoRequest.java
    payload --> UserProfile.java
    payload --> PostResponse.java
    payload --> AlbumResponse.java
    payload --> PostRequest.java
    payload --> CommentRequest.java
    payload --> SignUpRequest.java
    payload --> ExceptionResponse.java
    payload --> JwtAuthenticationResponse.java
    payload --> UserDateAuditPayload.java
    request --> AlbumRequest.java
    model --> audit
    model --> role
    model --> user
    model --> Todo.java
    model --> Post.java
    model --> Album.java
    model --> Tag.java
    model --> Category.java
    model --> Photo.java
    model --> Comment.java
    audit --> DateAudit.java
    audit --> UserDateAudit.java
    role --> RoleName.java
    role --> Role.java
    user --> Company.java
    user --> User.java
    user --> Address.java
    user --> Geo.java
    config --> WebMvcConfig.java
    config --> AuditingConfig.java
    config --> SecutiryConfig.java
```

This flowchart presents the complete directory structure of a Spring Boot blog REST API project, starting from the root directory 'blogapi' and expanding into major modules such as controllers, repositories, utilities, security, exception handling, service layer, data transfer objects, model layer, and configuration classes. Each module further subdivides into specific functional implementation classes, including 8 distinct Controllers in the controller module, an interface-implementation separation structure in the service layer, and core entity classes like user, role, and auditing in the model layer. The entire structure clearly demonstrates the layered design of the MVC architecture.

# File List

| Name   | Type  | Description |
|-------|------|-------------|
| [sopromadze](sopromadze/_module.md) | package | This is a Spring Boot-based blog system REST API, featuring user authentication, content management, and permission control. It employs JWT authentication, Spring Security permission validation, and JPA data persistence. Modules include controllers, service layer, data access layer, exception handling, and DTO transfer objects. It supports paginated queries, conditional filtering, CRUD operations, and implements frontend-backend separation and full lifecycle management. |


