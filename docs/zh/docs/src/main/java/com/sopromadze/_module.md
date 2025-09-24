# 基础信息

|      |      |
|------|------|
| 名称 | sopromadze |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze |
| 包名 | docs.src.main.java.com.sopromadze |
| 概述说明 | 这是一个基于Spring Boot的博客系统REST API，包含用户认证、内容管理、权限控制等功能。采用JWT认证、Spring Security权限校验、JPA数据持久化。模块包括控制器、服务层、数据访问层、异常处理、DTO传输对象等。支持分页查询、条件过滤、CRUD操作，实现前后端分离和全生命周期管理。 |

# 说明

## 概述  
该模块是一个基于Spring Boot的博客系统后端，核心职责是提供用户认证、内容管理和数据持久化功能，类似轻量级CMS系统。接口规范遵循RESTful设计，统一采用JWT认证、分页参数和权限校验（USER/ADMIN角色）。关键数据结构包括分页响应体（PageDTO）、用户凭证（UserPrincipal）、实体类（Post/Comment等）和DTO（如AlbumRequest）。外部依赖包括Spring Security、JPA、JWT、Lombok和ModelMapper。例如AuthController实现JWT登录，PostRepository支持派生查询。

模块采用分层架构：Controller处理HTTP请求，Service执行业务逻辑，Repository管理数据访问。安全层通过JwtAuthenticationFilter实现令牌验证，异常处理层统一封装错误响应。配置层管理CORS和审计追踪，DTO层标准化数据交互格式。例如相册管理涉及AlbumController→AlbumService→AlbumRepository调用链。

## 主要业务场景  
模块支持三类核心场景：1）用户认证（注册/登录/JWT签发），例如LoginRequest触发令牌生成；2）内容管理（文章/相册/评论CRUD），如PostService关联标签分页查询；3）权限控制（角色校验/操作审计），类似网关鉴权模式。业务流程遵循"校验→执行业务→封装响应"模式，例如添加评论需验证权限并通过CommentService处理。

交互模式包含分页查询（如按分类筛选文章）、条件过滤（如UserRepository.findByEmail）和状态变更（如标记Todo完成）。功能完整性体现在全生命周期管理，例如PhotoService覆盖上传到删除操作。典型API包括CRUD基础操作（如PostController）、关联查询（如相册照片）和权限管理（如角色分配）。集成案例包括JWT认证后管理个人相册，异常时返回标准化错误响应。


### 包内部结构视图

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

该流程图展示了一个Spring Boot博客REST API项目的完整目录结构，从根目录blogapi开始，向下展开为控制器、仓库、工具类、安全配置、异常处理、服务层、数据传输对象、模型类以及配置类等主要模块。每个模块进一步细分为具体的功能组件，如控制器包含评论、标签、用户等子控制器，模型层包含审计、角色、用户等子模块。整个结构清晰展示了MVC架构的分层设计，共包含9个一级模块和超过60个具体实现类。

# 文件列表

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| [blogapi](blogapi/_module.md) | package | 这是一个基于Spring Boot的博客系统REST API，包含用户认证、内容管理、权限控制等功能。采用JWT认证、Spring Security权限校验、JPA数据持久化。模块包括控制器、服务层、数据访问层、异常处理、DTO传输对象等。支持分页查询、条件过滤、CRUD操作，实现前后端分离和全生命周期管理。 |


