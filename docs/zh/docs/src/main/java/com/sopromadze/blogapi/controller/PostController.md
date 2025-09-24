# 基础信息

|      |      |
|------|------|
| 名称 | PostController |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/controller/PostController.java |
| 包名 | com.sopromadze.blogapi.controller |
| 依赖项 | ['com.sopromadze.blogapi.model.Post', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.payload.PostRequest', 'com.sopromadze.blogapi.payload.PostResponse', 'com.sopromadze.blogapi.security.CurrentUser', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.PostService', 'com.sopromadze.blogapi.utils.AppConstants', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.http.HttpStatus', 'org.springframework.http.ResponseEntity', 'org.springframework.security.access.prepost.PreAuthorize', 'org.springframework.web.bind.annotation.DeleteMapping', 'org.springframework.web.bind.annotation.GetMapping', 'org.springframework.web.bind.annotation.PathVariable', 'org.springframework.web.bind.annotation.PostMapping', 'org.springframework.web.bind.annotation.PutMapping', 'org.springframework.web.bind.annotation.RequestBody', 'org.springframework.web.bind.annotation.RequestMapping', 'org.springframework.web.bind.annotation.RequestParam', 'org.springframework.web.bind.annotation.RestController', 'javax.validation.Valid'] |
| 概述说明 | PostController提供文章管理API，包括分页获取所有文章、按分类/标签获取文章、新增/获取/更新/删除文章，部分操作需用户或管理员权限。 |

# 说明

这是一个处理文章相关请求的控制器类，包含多个端点。它提供获取所有文章、按分类或标签获取文章、获取单篇文章、添加文章、更新文章和删除文章的功能。获取文章支持分页参数，默认使用应用常量中的默认值。添加文章需要用户角色权限，更新和删除文章需要用户或管理员权限。所有操作都通过PostService处理并返回相应的响应实体。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| PostController | class | PostController提供文章管理API，包括分页获取所有文章、按分类或标签获取文章、新增文章（需用户权限）、获取单篇文章、更新文章（需用户或管理员权限）和删除文章（需用户或管理员权限）。 |



## 类 PostController

|      |      |
|------|------|
| 访问范围 | @RestController;@RequestMapping("/api/posts");public |
| 类型 | class |
| 名称 | PostController |
| 说明 | PostController提供文章管理API，包括分页获取所有文章、按分类或标签获取文章、新增文章（需用户权限）、获取单篇文章、更新文章（需用户或管理员权限）和删除文章（需用户或管理员权限）。 |


### UML类图

```mermaid
classDiagram
    class PostController {
        -PostService postService
        +getAllPosts(Integer page, Integer size) ResponseEntity~PagedResponse~Post~~
        +getPostsByCategory(Integer page, Integer size, Long id) ResponseEntity~PagedResponse~Post~~
        +getPostsByTag(Integer page, Integer size, Long id) ResponseEntity~PagedResponse~Post~~
        +addPost(PostRequest postRequest, UserPrincipal currentUser) ResponseEntity~PostResponse~
        +getPost(Long id) ResponseEntity~Post~
        +updatePost(Long id, PostRequest newPostRequest, UserPrincipal currentUser) ResponseEntity~Post~
        +deletePost(Long id, UserPrincipal currentUser) ResponseEntity~ApiResponse~
    }

    class PostService {
        <<Interface>>
        +getAllPosts(Integer page, Integer size) PagedResponse~Post~
        +getPostsByCategory(Long id, Integer page, Integer size) PagedResponse~Post~
        +getPostsByTag(Long id, Integer page, Integer size) PagedResponse~Post~
        +addPost(PostRequest postRequest, UserPrincipal currentUser) PostResponse
        +getPost(Long id) Post
        +updatePost(Long id, PostRequest newPostRequest, UserPrincipal currentUser) Post
        +deletePost(Long id, UserPrincipal currentUser) ApiResponse
    }

    PostController --> PostService : 依赖
```

这段类图展示了Spring MVC中PostController与PostService的交互关系。PostController作为REST控制器，通过6个端点方法处理帖子相关的CRUD操作，包括分页查询、按分类/标签筛选、增删改查等。所有业务逻辑委托给PostService接口实现，体现了清晰的职责分离。类图特别标注了PostService为接口，并展示了控制器对服务层的单向依赖关系，符合Spring的依赖注入模式。


### 内部方法调用关系图

```mermaid
graph TD
    A["PostController"]
    B["属性: PostService postService"]
    C["方法: getAllPosts"]
    D["方法: getPostsByCategory"]
    E["方法: getPostsByTag"]
    F["方法: addPost"]
    G["方法: getPost"]
    H["方法: updatePost"]
    I["方法: deletePost"]
    J["调用: postService.getAllPosts"]
    K["调用: postService.getPostsByCategory"]
    L["调用: postService.getPostsByTag"]
    M["调用: postService.addPost"]
    N["调用: postService.getPost"]
    O["调用: postService.updatePost"]
    P["调用: postService.deletePost"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    C --> J
    D --> K
    E --> L
    F --> M
    G --> N
    H --> O
    I --> P
```

这段代码是一个Spring Boot的REST控制器，用于管理博客文章。它提供了获取所有文章、按分类/标签获取文章、添加、更新和删除文章的功能。控制器通过PostService处理业务逻辑，并返回适当的HTTP响应。每个方法对应不同的HTTP请求路径和请求方法（GET/POST/PUT/DELETE），部分方法需要用户认证。流程图展示了控制器类结构及其与PostService的调用关系。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| postService | PostService | 自动注入PostService服务实例。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getPostsByTag | ResponseEntity<PagedResponse<Post>> | 获取指定标签的分页文章列表，参数包括页码、每页大小和标签ID，返回分页结果和成功状态。 |
| getPost | ResponseEntity<Post> | 这是一个Spring Boot的GET接口，通过ID获取帖子信息，返回HTTP状态码200和帖子数据。 |
| addPost | ResponseEntity<PostResponse> | 这是一个Spring Boot控制器方法，允许具有USER角色的用户创建帖子。方法接收有效的帖子请求和当前用户信息，调用服务层添加帖子，并返回201状态码及帖子响应。 |
| getAllPosts | ResponseEntity<PagedResponse<Post>> | 这是一个Spring MVC的GET请求处理方法，用于分页获取所有帖子。方法接收页码和每页大小参数，默认值由常量定义，返回分页响应结果和HTTP 200状态码。 |
| getPostsByCategory | ResponseEntity<PagedResponse<Post>> | 通过分类ID获取分页文章列表，支持自定义页码和每页数量，默认使用预设值，返回分页结果和成功状态。 |
| updatePost | ResponseEntity<Post> | 这是一个Spring Boot的PUT接口，用于更新帖子。需要USER或ADMIN权限，接收ID、新帖子内容和当前用户信息，返回更新后的帖子及200状态码。 |
| deletePost | ResponseEntity<ApiResponse> | 这是一个删除帖子的API端点，需要USER或ADMIN权限，接收帖子ID和当前用户信息，返回操作结果。 |




