# 基础信息

|      |      |
|------|------|
| 名称 | UserController |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/controller/UserController.java |
| 包名 | com.sopromadze.blogapi.controller |
| 依赖项 | ['com.sopromadze.blogapi.model.Album', 'com.sopromadze.blogapi.model.Post', 'com.sopromadze.blogapi.model.user.User', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.InfoRequest', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.payload.UserIdentityAvailability', 'com.sopromadze.blogapi.payload.UserProfile', 'com.sopromadze.blogapi.payload.UserSummary', 'com.sopromadze.blogapi.security.CurrentUser', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.AlbumService', 'com.sopromadze.blogapi.service.PostService', 'com.sopromadze.blogapi.service.UserService', 'com.sopromadze.blogapi.utils.AppConstants', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.http.HttpStatus', 'org.springframework.http.ResponseEntity', 'org.springframework.security.access.prepost.PreAuthorize', 'org.springframework.web.bind.annotation.DeleteMapping', 'org.springframework.web.bind.annotation.GetMapping', 'org.springframework.web.bind.annotation.PathVariable', 'org.springframework.web.bind.annotation.PostMapping', 'org.springframework.web.bind.annotation.PutMapping', 'org.springframework.web.bind.annotation.RequestBody', 'org.springframework.web.bind.annotation.RequestMapping', 'org.springframework.web.bind.annotation.RequestParam', 'org.springframework.web.bind.annotation.RestController', 'javax.validation.Valid'] |
| 概述说明 | UserController提供用户相关API，包括获取当前用户、检查用户名/邮箱可用性、获取用户资料、管理用户帖子/相册，以及增删改用户、设置管理员权限等功能，需角色权限验证。 |

# 说明

这是一个基于Spring框架的用户管理控制器类，定义了处理用户相关操作的REST API端点。主要功能包括获取当前用户信息、检查用户名和邮箱可用性、获取用户资料、管理用户发布的帖子和相册、添加/更新/删除用户、授予或撤销管理员权限以及设置或更新用户信息。所有端点都通过注解进行了权限控制，部分操作需要管理员权限，部分允许普通用户操作。返回结果统一使用ResponseEntity封装，包含HTTP状态码和响应数据。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| UserController | class | 用户控制器类，提供用户相关API，包括获取当前用户、检查用户名和邮箱可用性、获取用户资料、管理用户帖子和相册、增删改用户、设置管理员权限及更新用户信息等功能。 |



## 类 UserController

|      |      |
|------|------|
| 访问范围 | @RestController;@RequestMapping("/api/users");public |
| 类型 | class |
| 名称 | UserController |
| 说明 | 用户控制器类，提供用户相关API，包括获取当前用户、检查用户名和邮箱可用性、获取用户资料、管理用户帖子和相册、增删改用户、设置管理员权限及更新用户信息等功能。 |


### UML类图

```mermaid
classDiagram
    class UserController {
        -UserService userService
        -PostService postService
        -AlbumService albumService
        +getCurrentUser(UserPrincipal currentUser) ResponseEntity~UserSummary~
        +checkUsernameAvailability(String username) ResponseEntity~UserIdentityAvailability~
        +checkEmailAvailability(String email) ResponseEntity~UserIdentityAvailability~
        +getUSerProfile(String username) ResponseEntity~UserProfile~
        +getPostsCreatedBy(String username, Integer page, Integer size) ResponseEntity~PagedResponse~Post~~
        +getUserAlbums(String username, Integer page, Integer size) ResponseEntity~PagedResponse~Album~~
        +addUser(User user) ResponseEntity~User~
        +updateUser(User newUser, String username, UserPrincipal currentUser) ResponseEntity~User~
        +deleteUser(String username, UserPrincipal currentUser) ResponseEntity~ApiResponse~
        +giveAdmin(String username) ResponseEntity~ApiResponse~
        +takeAdmin(String username) ResponseEntity~ApiResponse~
        +setAddress(UserPrincipal currentUser, InfoRequest infoRequest) ResponseEntity~UserProfile~
    }

    class UserService {
        <<Interface>>
        +getCurrentUser(UserPrincipal currentUser) UserSummary
        +checkUsernameAvailability(String username) UserIdentityAvailability
        +checkEmailAvailability(String email) UserIdentityAvailability
        +getUserProfile(String username) UserProfile
        +addUser(User user) User
        +updateUser(User newUser, String username, UserPrincipal currentUser) User
        +deleteUser(String username, UserPrincipal currentUser) ApiResponse
        +giveAdmin(String username) ApiResponse
        +removeAdmin(String username) ApiResponse
        +setOrUpdateInfo(UserPrincipal currentUser, InfoRequest infoRequest) UserProfile
    }

    class PostService {
        <<Interface>>
        +getPostsByCreatedBy(String username, Integer page, Integer size) PagedResponse~Post~
    }

    class AlbumService {
        <<Interface>>
        +getUserAlbums(String username, Integer page, Integer size) PagedResponse~Album~
    }

    UserController --> UserService : 依赖
    UserController --> PostService : 依赖
    UserController --> AlbumService : 依赖
```

这段代码展示了一个Spring Boot的REST控制器`UserController`，它通过依赖注入的方式使用`UserService`、`PostService`和`AlbumService`三个服务接口来处理用户相关的HTTP请求。控制器提供了多种端点，包括获取当前用户信息、检查用户名/邮箱可用性、获取用户资料、管理用户帖子/相册、添加/更新/删除用户、管理员权限管理等。所有方法都返回`ResponseEntity`包装的响应对象，并遵循RESTful设计风格。类图清晰地展示了控制器与三个服务接口之间的依赖关系。


### 内部方法调用关系图

```mermaid
graph TD
    A["UserController类"]
    B["依赖注入: UserService userService"]
    C["依赖注入: PostService postService"]
    D["依赖注入: AlbumService albumService"]
    E["方法: getCurrentUser<br>路径: /api/users/me<br>权限: USER"]
    F["方法: checkUsernameAvailability<br>路径: /api/users/checkUsernameAvailability"]
    G["方法: checkEmailAvailability<br>路径: /api/users/checkEmailAvailability"]
    H["方法: getUSerProfile<br>路径: /api/users/{username}/profile"]
    I["方法: getPostsCreatedBy<br>路径: /api/users/{username}/posts"]
    J["方法: getUserAlbums<br>路径: /api/users/{username}/albums"]
    K["方法: addUser<br>路径: /api/users<br>权限: ADMIN"]
    L["方法: updateUser<br>路径: /api/users/{username}<br>权限: USER或ADMIN"]
    M["方法: deleteUser<br>路径: /api/users/{username}<br>权限: USER或ADMIN"]
    N["方法: giveAdmin<br>路径: /api/users/{username}/giveAdmin<br>权限: ADMIN"]
    O["方法: takeAdmin<br>路径: /api/users/{username}/takeAdmin<br>权限: ADMIN"]
    P["方法: setOrUpdateInfo<br>路径: /api/users/setOrUpdateInfo<br>权限: USER或ADMIN"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    A --> J
    A --> K
    A --> L
    A --> M
    A --> N
    A --> O
    A --> P
```

该流程图展示了UserController类的结构和功能，包含13个主要方法，每个方法都有特定的路径和权限要求。类通过依赖注入使用UserService、PostService和AlbumService三个服务类，实现了用户信息管理、权限控制、数据查询等功能。方法按功能可分为用户信息获取类（如getCurrentUser）、数据校验类（如checkUsernameAvailability）、CRUD操作类（如addUser）和权限管理类（如giveAdmin）。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| userService | UserService | 使用@Autowired自动注入UserService实例。 |
| postService | PostService | 使用@Autowired自动注入PostService实例。 |
| albumService | AlbumService | 使用@Autowired自动注入AlbumService实例。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getUSerProfile | ResponseEntity<UserProfile> | 这是一个Spring Boot的GET接口，通过用户名获取用户资料，返回HTTP 200状态码和用户资料数据。 |
| getPostsCreatedBy | ResponseEntity<PagedResponse<Post>> | 获取指定用户名的分页帖子列表，支持自定义页码和每页大小，默认使用预设值，返回分页响应及HTTP状态200。 |
| checkEmailAvailability | ResponseEntity<UserIdentityAvailability> | 检查邮箱可用性的API接口，通过用户服务验证邮箱是否可用，返回状态和结果。 |
| checkUsernameAvailability | ResponseEntity<UserIdentityAvailability> | 检查用户名可用性的API接口，通过GET请求传入用户名参数，返回用户身份可用性状态及HTTP状态码200。 |
| giveAdmin | ResponseEntity<ApiResponse> | 这是一个Spring Boot的PUT接口，路径为"/{username}/giveAdmin"，需要ADMIN权限。它调用userService.giveAdmin方法授予用户管理员权限，并返回ApiResponse和HTTP 200状态码。 |
| deleteUser | ResponseEntity<ApiResponse> | 删除用户接口，需USER或ADMIN权限，接收用户名参数，返回操作结果。 |
| addUser | ResponseEntity<User> | 这是一个Spring Boot的POST接口，需要ADMIN权限，用于添加用户并返回创建成功的响应。 |
| getUserAlbums | ResponseEntity<PagedResponse<Album>> | 获取用户相册的分页列表接口，路径参数为用户名，可选查询参数为页码和每页大小，默认值由常量定义，返回分页响应和状态码200。 |
| takeAdmin | ResponseEntity<ApiResponse> | 这是一个Spring Boot的PUT接口，路径为"/{username}/takeAdmin"，需要ADMIN角色权限。功能是移除指定用户名的管理员权限，返回操作结果和HTTP状态码200。 |
| updateUser | ResponseEntity<User> | 这是一个Spring Boot的PUT接口，路径包含用户名参数，需要USER或ADMIN权限。它接收有效的用户数据，更新指定用户信息，返回更新后的用户数据和201状态码。 |
| getCurrentUser | ResponseEntity<UserSummary> | 获取当前用户信息接口，需USER权限，返回用户摘要及200状态码。 |
| setAddress | ResponseEntity<UserProfile> | 这是一个Spring Boot的PUT接口，路径为"/setOrUpdateInfo"，允许USER或ADMIN角色的用户更新个人信息。接收当前用户和验证后的请求体，返回更新后的用户资料和200状态码。 |




