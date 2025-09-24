# 基础信息

|      |      |
|------|------|
| 名称 | blogapi |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi |
| 包名 | docs.src.main.java.com.sopromadze.blogapi |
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

该流程图展示了一个Spring Boot博客REST API项目的完整目录结构，包含控制器、仓库、工具类、安全配置、异常处理、服务层、数据传输对象、模型类等模块。项目采用标准的分层架构，controller处理HTTP请求，repository负责数据访问，service实现业务逻辑，model定义数据实体，payload包含请求响应对象，config存放配置类。各模块间层次清晰，符合RESTful API的最佳实践。

# 文件列表

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| [service](service/_module.md) | package | 基于Spring Boot的博客API服务，提供用户、文章、相册等管理功能，支持RESTful接口、权限校验和分页查询，依赖JPA和ModelMapper。 |
| [controller](controller/_module.md) | package | 评论控制器处理帖子评论的增删改查，需权限验证。标签控制器管理标签的增删改查，支持分页。Todo控制器提供Todo的完整REST API，需用户权限。用户控制器管理用户信息，部分操作需管理员权限。认证控制器处理登录注册，集成JWT。照片控制器管理照片，需权限验证。相册控制器处理相册操作，支持分页。类别控制器管理分类，需权限验证。文章控制器处理文章增删改查，支持分页。 |
| [BlogApiApplication.java](BlogApiApplication.md) | file | SpringBoot应用主类，配置实体扫描、JWT过滤器、ModelMapper，初始化UTC时区。 |
| [model](model/_module.md) | package | 该模块提供JPA实体审计功能，支持时间和用户操作记录，适用于数据变更追踪场景。包含角色管理、用户信息及关联实体（公司、地址等）管理，以及博客系统相关实体（文章、评论、相册等）。所有实体继承审计基类，通过注解实现自动字段填充和关系映射。 |
| [config](config/_module.md) | package | Spring MVC配置类设置全局CORS规则，允许指定源地址和方法。审计配置类启用JPA审计，从安全上下文获取用户ID。安全配置类实现JWT认证，定义公开API路径和认证规则，禁用CSRF并注册密码编码器。 |
| [payload](payload/_module.md) | package | AlbumRequest处理相册请求，含id、title、user、photo字段，确保数据安全。ApiResponse封装API响应，含success、message、status字段。DateAuditPayload记录创建和更新时间。PagedResponse封装分页结果。LoginRequest处理登录数据。UserSummary存储用户基本信息。PhotoResponse表示照片数据。InfoRequest存储地址等信息。UserIdentityAvailability检查用户身份可用性。PhotoRequest处理照片请求。UserProfile表示用户资料。PostResponse和PostRequest处理帖子数据。CommentRequest处理评论。SignUpRequest处理注册。ExceptionResponse封装异常信息。JwtAuthenticationResponse处理JWT响应。UserDateAuditPayload扩展时间审计功能。 |
| [exception](exception/_module.md) | package | 描述多个自定义异常类，包括ResponseEntityErrorException、BlogapiException、BadRequestException、UnauthorizedException、AccessDeniedException、AppException和ResourceNotFoundException，均继承RuntimeException，用于处理不同HTTP状态码的API异常。RestControllerExceptionHandler作为全局异常处理器统一处理这些异常。 |
| [security](security/_module.md) | package | JwtTokenProvider处理JWT令牌生成、解析和验证。UserPrincipal表示用户认证信息。JwtAuthenticationEntryPoint处理未授权错误。JwtAuthenticationFilter验证JWT令牌。CurrentUser注解获取当前用户信息。 |
| [utils](utils/_module.md) | package | AppUtils类验证分页参数有效性，无效时抛出异常。AppConstants类定义分页参数、实体名等静态常量，统一管理配置。 |
| [repository](repository/_module.md) | package | 多个Spring Data JPA仓库接口：TodoRepository（分页查询）、RoleRepository（按名查询）、UserRepository（多条件查询）、PhotoRepository（相册查询）、AlbumRepository（用户专辑）、CategoryRepository（基础CRUD）、TagRepository（按名查询）、CommentRepository（帖子评论）、PostRepository（多条件分页查询）。 |


