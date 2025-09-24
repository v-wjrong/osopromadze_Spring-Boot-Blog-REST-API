# Basic Information

|      |      |
|------|------|
| Name | blogapi |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi |
| Package Name | docs.src.main.java.com.sopromadze.blogapi |
| Brief Description | This is a REST API for a blog system based on Spring Boot, featuring user authentication, content management, and permission control. It employs JWT authentication, Spring Security permission validation, and JPA data persistence. The modules include controllers, service layer, data access layer, exception handling, and DTO transfer objects. It supports paginated queries, conditional filtering, CRUD operations, and enables frontend-backend separation as well as full lifecycle management. |

# Description

## Overview  
This module is a Spring Boot-based backend for a blog system, with core responsibilities including user authentication, content management, and data persistence, functioning as a lightweight CMS system. The interface specifications adhere to RESTful design, uniformly employing JWT authentication, pagination parameters, and permission validation (USER/ADMIN roles). Key data structures include the paginated response body (PageDTO), user credentials (UserPrincipal), entity classes (Post/Comment, etc.), and DTOs (e.g., AlbumRequest). External dependencies include Spring Security, JPA, JWT, Lombok, and ModelMapper. For example, AuthController implements JWT login, while PostRepository supports derived queries.  

The module adopts a layered architecture: Controller handles HTTP requests, Service executes business logic, and Repository manages data access. The security layer implements token validation via JwtAuthenticationFilter, and the exception handling layer uniformly encapsulates error responses. The configuration layer manages CORS and audit tracking, while the DTO layer standardizes data interaction formats. For instance, album management involves the AlbumController→AlbumService→AlbumRepository call chain.  

## Core Business Scenarios  
The module supports three core scenarios: 1) User authentication (registration/login/JWT issuance), such as LoginRequest triggering token generation; 2) Content management (CRUD for articles/albums/comments), e.g., PostService's paginated query with associated tags; 3) Permission control (role validation/operation auditing), similar to the gateway authentication pattern. Business processes follow the "validate → execute business → encapsulate response" model, such as adding a comment requiring permission validation and processing via CommentService.  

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

This flowchart illustrates the complete directory structure of a Spring Boot blog REST API project, including modules such as controllers, repositories, utility classes, security configurations, exception handling, service layers, data transfer objects, and model classes. The project adopts a standard layered architecture: controllers handle HTTP requests, repositories manage data access, services implement business logic, models define data entities, payloads contain request/response objects, and config stores configuration classes. The modules are clearly organized in hierarchical layers, adhering to RESTful API best practices.

# File List

| Name   | Type  | Description |
|-------|------|-------------|
| [service](service/_module.md) | package | A Spring Boot-based blog API service that provides management functions for users, articles, photo albums, etc. It supports RESTful interfaces, permission verification, and pagination queries, relying on JPA and ModelMapper. |
| [controller](controller/_module.md) | package | The Comment Controller handles the CRUD operations for post comments and requires permission verification. The Tag Controller manages the CRUD operations for tags and supports pagination. The Todo Controller provides a complete REST API for Todos and requires user permissions. The User Controller manages user information, with certain operations requiring admin privileges. The Auth Controller handles login and registration, integrated with JWT. The Photo Controller manages photos and requires permission verification. The Album Controller handles album operations and supports pagination. The Category Controller manages classifications and requires permission verification. The Article Controller handles the CRUD operations for articles and supports pagination. |
| [BlogApiApplication.java](BlogApiApplication.md) | file | SpringBoot application main class, configuring entity scanning, JWT filter, ModelMapper, and initializing UTC timezone. |
| [model](model/_module.md) | package | This module provides JPA entity auditing functionality, supporting time and user operation recording, suitable for data change tracking scenarios. It includes role management, user information and associated entity (company, address, etc.) management, as well as blog system-related entities (articles, comments, albums, etc.). All entities inherit from the audit base class, with automatic field population and relationship mapping achieved through annotations. |
| [config](config/_module.md) | package | The Spring MVC configuration class sets global CORS rules, allowing specified source addresses and methods. The auditing configuration class enables JPA auditing, retrieving user IDs from the security context. The security configuration class implements JWT authentication, defines public API paths and authentication rules, disables CSRF, and registers a password encoder. |
| [payload](payload/_module.md) | package | AlbumRequest handles album requests, including id, title, user, and photo fields, ensuring data security. ApiResponse encapsulates API responses, containing success, message, and status fields. DateAuditPayload records creation and update times. PagedResponse encapsulates paginated results. LoginRequest processes login data. UserSummary stores basic user information. PhotoResponse represents photo data. InfoRequest stores address and other details. UserIdentityAvailability checks user identity availability. PhotoRequest processes photo requests. UserProfile represents user profiles. PostResponse and PostRequest handle post data. CommentRequest processes comments. SignUpRequest handles registration. ExceptionResponse encapsulates exception information. JwtAuthenticationResponse handles JWT responses. UserDateAuditPayload extends time audit functionality. |
| [exception](exception/_module.md) | package | Describe multiple custom exception classes, including ResponseEntityErrorException, BlogapiException, BadRequestException, UnauthorizedException, AccessDeniedException, AppException, and ResourceNotFoundException, all inheriting from RuntimeException, used to handle API exceptions with different HTTP status codes. RestControllerExceptionHandler serves as a global exception handler to uniformly manage these exceptions. |
| [security](security/_module.md) | package | JwtTokenProvider handles JWT token generation, parsing, and validation. UserPrincipal represents user authentication information. JwtAuthenticationEntryPoint manages unauthorized errors. JwtAuthenticationFilter validates JWT tokens. The CurrentUser annotation retrieves current user information. |
| [utils](utils/_module.md) | package | The AppUtils class validates the effectiveness of pagination parameters and throws exceptions when invalid. The AppConstants class defines static constants such as pagination parameters and entity names, providing centralized configuration management. |
| [repository](repository/_module.md) | package | Multiple Spring Data JPA repository interfaces: TodoRepository (pagination query), RoleRepository (query by name), UserRepository (multi-condition query), PhotoRepository (album query), AlbumRepository (user albums), CategoryRepository (basic CRUD), TagRepository (query by name), CommentRepository (post comments), PostRepository (multi-condition pagination query). |


