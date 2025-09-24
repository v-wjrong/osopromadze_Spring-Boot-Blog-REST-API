# 基础信息

|      |      |
|------|------|
| 名称 | controller |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/controller |
| 包名 | docs.src.main.java.com.sopromadze.blogapi.controller |
| 概述说明 | 评论控制器处理帖子评论的增删改查，需权限验证。标签控制器管理标签的增删改查，支持分页。Todo控制器提供Todo的完整REST API，需用户权限。用户控制器管理用户信息，部分操作需管理员权限。认证控制器处理登录注册，集成JWT。照片控制器管理照片，需权限验证。相册控制器处理相册操作，支持分页。类别控制器管理分类，需权限验证。文章控制器处理文章增删改查，支持分页。 |

# 说明

## 概述  
该模块是一个基于Spring Boot的博客系统REST API，核心职责是提供用户认证、内容管理和资源操作功能，类似CMS系统的后端核心。接口规范遵循RESTful设计，统一使用ResponseEntity封装响应，包含分页参数、权限校验（USER/ADMIN角色）和JWT认证。关键数据结构包括分页响应体（如PageDTO）、用户凭证（UserPrincipal）和各类实体（Post、Comment等）。外部依赖包括Spring Security（权限控制）、JPA（数据持久化）和JWT（认证）。例如，AuthController实现JWT登录，PostController处理带分页的文章查询。

## 主要业务场景  
模块支持三类典型场景：用户认证（注册/登录）、内容管理（增删改查文章/相册）和权限控制（角色校验）。业务流程统一采用"请求-服务-响应"模式，例如添加评论需验证用户权限并通过CommentService处理。交互模式包含分页查询（如获取标签列表）、条件过滤（如按分类查文章）和状态变更（如标记Todo完成）。功能完整性体现在全生命周期管理，例如PhotoController覆盖从上传到删除的照片操作。API类型涵盖CRUD和状态操作，集成案例包括JWT认证后管理个人相册。


### 包内部结构视图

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

该流程图展示了一个Spring Boot博客API的控制器层结构，包含9个具体的控制器类，分别处理评论、标签、待办事项、用户、认证、照片、相册、分类和文章相关的请求。所有控制器都位于同一层级，没有嵌套关系，直接归属于controller节点。

# 文件列表

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| [CommentController.java](CommentController.md) | file | CommentController处理帖子评论的CRUD操作，包括分页获取、添加、查询、更新和删除，需用户或管理员权限。 |
| [TagController.java](TagController.md) | file | TagController提供标签管理API，包括分页查询、新增、获取、更新和删除标签功能，部分操作需用户或管理员权限。 |
| [TodoController.java](TodoController.md) | file | TodoController提供REST API，支持用户分页查询、增删改查待办事项及标记完成/未完成，需USER权限。 |
| [UserController.java](UserController.md) | file | UserController提供用户相关API，包括获取当前用户、检查用户名/邮箱可用性、获取用户资料、管理用户帖子/相册，以及增删改用户、设置管理员权限等功能，需角色权限验证。 |
| [AuthController.java](AuthController.md) | file | AuthController处理用户认证和注册。signin接口验证用户并返回JWT令牌。signup接口检查用户名和邮箱是否重复，创建用户并分配角色，首个用户为管理员。 |
| [PhotoController.java](PhotoController.md) | file | PhotoController提供照片API：分页获取、添加（需用户权限）、获取单张、更新（需用户或管理员权限）、删除（需用户或管理员权限）。 |
| [AlbumController.java](AlbumController.md) | file | AlbumController处理相册相关API，包括获取、添加、更新、删除相册及获取相册照片，支持分页和权限控制。 |
| [CategoryController.java](CategoryController.md) | file | 这是一个Spring Boot的CategoryController类，提供分类的增删改查API。包含分页查询、添加（需USER权限）、获取单个分类、更新（需USER或ADMIN权限）和删除（需USER或ADMIN权限）功能。 |
| [PostController.java](PostController.md) | file | PostController提供文章管理API，包括分页获取所有文章、按分类/标签获取文章、新增/获取/更新/删除文章，部分操作需用户或管理员权限。 |


