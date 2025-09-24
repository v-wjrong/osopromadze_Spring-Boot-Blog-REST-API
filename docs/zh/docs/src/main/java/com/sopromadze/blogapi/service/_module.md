# 基础信息

|      |      |
|------|------|
| 名称 | service |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service |
| 包名 | docs.src.main.java.com.sopromadze.blogapi.service |
| 概述说明 | 基于Spring Boot的博客API服务，提供用户、文章、相册等管理功能，支持RESTful接口、权限校验和分页查询，依赖JPA和ModelMapper。 |

# 说明

## 概述  
该模块是基于Spring Boot的博客后端服务，核心职责是统一管理用户、内容（文章/相册/照片）及元数据（标签/分类/评论/待办事项），类似轻量级CMS系统。接口规范采用RESTful设计，统一包含分页（PagedResponse）、权限校验（UserPrincipal）和事务操作，例如PhotoService通过albumId分页查询照片。关键数据结构包括用户认证信息（UserPrincipal）、分页封装（PagedResponse）及实体对象（Post/Album/Tag）。外部依赖主要为Spring Data JPA（数据访问）、ModelMapper（DTO转换）和PasswordEncoder（安全加密）。

## 主要业务场景  
模块支持完整的博客生命周期管理：用户（UserService）注册登录后，可发布文章（PostService关联标签/分类）、管理相册（AlbumService绑定照片）或评论（CommentService）。交互模式遵循"权限校验→业务操作→响应封装"流程，例如TagService更新需创建者权限。功能完整性体现在各服务的CRUD及关联约束，如TodoService确保用户仅操作自身待办项。典型API包括分页查询（如按分类筛选文章）、条件过滤（如相册照片）和权限管理（如角色分配），类似电商后台的权限体系。例如CategoryService支持时间排序分页，PhotoService通过AlbumRepository实现相册关联。


### 包内部结构视图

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

该流程图展示了Spring Boot博客API的服务层结构，顶层是service接口层，包含9个服务接口文件；下层是impl实现层，包含9个对应的服务实现类。这种分层结构清晰地体现了接口与实现分离的设计原则，便于维护和扩展。

# 文件列表

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| [impl](impl/_module.md) | package | PhotoServiceImpl管理照片，含增删改查和权限控制。CustomUserDetailsServiceImpl处理用户认证。AlbumServiceImpl管理相册，含权限和分页。CommentServiceImpl管理评论，含权限验证。PostServiceImpl管理文章，含分页和权限。TagServiceImpl管理标签，含权限控制。UserServiceImpl管理用户，含权限和验证。CategoryServiceImpl管理分类，含权限和分页。TodoServiceImpl管理待办事项，含权限验证。 |
| [UserService.java](UserService.md) | file | UserService接口定义了用户管理功能，包括获取当前用户、检查用户名和邮箱可用性、获取/添加/更新/删除用户、授予/撤销管理员权限及设置用户信息。 |
| [PostService.java](PostService.md) | file | PostService接口提供分页获取所有文章、按用户、分类或标签筛选文章，以及增删改查文章的功能。 |
| [PhotoService.java](PhotoService.md) | file | PhotoService接口提供照片管理功能，包括分页获取所有照片、获取单张照片、更新照片、添加照片、删除照片及按相册分页获取照片。 |
| [CommentService.java](CommentService.md) | file | CommentService接口提供评论管理功能，包括分页获取、添加、查询、更新和删除评论操作，支持指定帖子和用户权限验证。 |
| [TagService.java](TagService.md) | file | TagService接口提供分页获取标签、查询单个标签、添加、更新和删除标签功能，均支持用户权限验证。 |
| [CategoryService.java](CategoryService.md) | file | 分类服务接口，提供分页查询、按ID查询、新增、更新和删除分类功能，部分操作需验证用户权限。 |
| [CustomUserDetailsService.java](CustomUserDetailsService.md) | file | 自定义用户详情服务接口，提供通过用户名或邮箱加载用户详情的方法，以及通过用户ID加载用户详情的方法。 |
| [TodoService.java](TodoService.md) | file | TodoService接口定义了待办事项的增删改查操作，包括完成/取消完成、分页查询、添加、获取、更新和删除功能，均需验证当前用户权限。 |
| [AlbumService.java](AlbumService.md) | file | AlbumService接口提供专辑管理功能，包括分页查询所有专辑、添加、获取、更新、删除专辑，以及分页查询用户专辑。 |


