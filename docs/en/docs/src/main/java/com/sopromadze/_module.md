# Basic Information

|      |      |
|------|------|
| Name | sopromadze |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze |
| Package Name | docs.src.main.java.com.sopromadze |
| Brief Description | This is a Spring Boot-based blog system REST API, featuring user authentication, content management, and permission control. It employs JWT authentication, Spring Security permission validation, and JPA data persistence. Modules include controllers, service layer, data access layer, exception handling, and DTO transfer objects. It supports paginated queries, conditional filtering, CRUD operations, and implements frontend-backend separation and full lifecycle management. |

# Description

## Overview  
This module is a Spring Boot-based backend for a blog system, with core responsibilities including user authentication, content management, and data persistence, functioning as a lightweight CMS system. The interface specifications adhere to RESTful design, uniformly employing JWT authentication, pagination parameters, and permission validation (USER/ADMIN roles). Key data structures include the paginated response body (PageDTO), user credentials (UserPrincipal), entity classes (Post/Comment, etc.), and DTOs (e.g., AlbumRequest). External dependencies include Spring Security, JPA, JWT, Lombok, and ModelMapper. For example, AuthController implements JWT login, and PostRepository supports derived queries.  

The module adopts a layered architecture: Controllers handle HTTP requests, Services execute business logic, and Repositories manage data access. The security layer implements token validation via JwtAuthenticationFilter, while the exception handling layer uniformly encapsulates error responses. The configuration layer manages CORS and audit trails, and the DTO layer standardizes data interaction formats. For instance, album management involves the AlbumController → AlbumService → AlbumRepository call chain.  

## Core Business Scenarios  
The module supports three core scenarios: 1) User authentication (registration/login/JWT issuance), such as LoginRequest triggering token generation; 2) Content management (CRUD for articles/albums/comments), e.g., PostService's paginated queries with associated tags; 3) Permission control (role validation/operation auditing), similar to a gateway authentication pattern. Business processes follow the "validate → execute business → encapsulate response" model, such as adding a comment requiring permission validation and processing via CommentService.  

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

This flowchart presents the complete directory structure of a Spring Boot blog REST API project, starting from the root directory 'blogapi' and expanding into major modules such as controllers, repositories, utility classes, security configurations, exception handling, service layers, data transfer objects, model classes, and configuration classes. Each module is further subdivided into specific functional components. For instance, the controller module includes sub-controllers for comments, tags, users, etc., while the model layer contains sub-modules like audit, roles, and users. The entire structure clearly demonstrates the layered design of the MVC architecture, comprising 9 top-level modules and over 60 concrete implementation classes.

# File List

| Name   | Type  | Description |
|-------|------|-------------|
| [blogapi](blogapi/_module.md) | package | This is a REST API for a blog system based on Spring Boot, featuring user authentication, content management, and permission control. It employs JWT authentication, Spring Security permission validation, and JPA data persistence. The modules include controllers, service layer, data access layer, exception handling, and DTO transfer objects. It supports paginated queries, conditional filtering, CRUD operations, and enables frontend-backend separation as well as full lifecycle management. |


