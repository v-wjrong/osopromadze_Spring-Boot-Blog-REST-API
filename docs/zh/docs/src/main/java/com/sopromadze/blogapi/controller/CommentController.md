# 基础信息

|      |      |
|------|------|
| 名称 | CommentController |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/controller/CommentController.java |
| 包名 | com.sopromadze.blogapi.controller |
| 依赖项 | ['com.sopromadze.blogapi.model.Comment', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.CommentRequest', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.security.CurrentUser', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.CommentService', 'com.sopromadze.blogapi.utils.AppConstants', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.http.HttpStatus', 'org.springframework.http.ResponseEntity', 'org.springframework.security.access.prepost.PreAuthorize', 'org.springframework.web.bind.annotation.DeleteMapping', 'org.springframework.web.bind.annotation.GetMapping', 'org.springframework.web.bind.annotation.PathVariable', 'org.springframework.web.bind.annotation.PostMapping', 'org.springframework.web.bind.annotation.PutMapping', 'org.springframework.web.bind.annotation.RequestBody', 'org.springframework.web.bind.annotation.RequestMapping', 'org.springframework.web.bind.annotation.RequestParam', 'org.springframework.web.bind.annotation.RestController', 'javax.validation.Valid'] |
| 概述说明 | CommentController处理帖子评论的CRUD操作，包括分页获取、添加、查询、更新和删除，需用户或管理员权限。 |

# 说明

该代码定义了一个评论控制器，处理与帖子评论相关的REST API请求。控制器包含五个主要方法：获取所有评论（分页）、添加评论（需用户权限）、获取单个评论、更新评论（需用户或管理员权限）和删除评论（需用户或管理员权限）。所有方法都关联到特定帖子ID，并返回相应的HTTP状态码和响应数据。添加和更新操作需要验证请求体，部分操作需要身份验证。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| CommentController | class | 评论控制器类，提供获取、添加、更新和删除评论的API接口，支持分页查询和用户权限验证。 |



## 类 CommentController

|      |      |
|------|------|
| 访问范围 | @RestController;@RequestMapping("/api/posts/{postId}/comments");public |
| 类型 | class |
| 名称 | CommentController |
| 说明 | 评论控制器类，提供获取、添加、更新和删除评论的API接口，支持分页查询和用户权限验证。 |


### UML类图

```mermaid
classDiagram
    class CommentController {
        -CommentService commentService
        +getAllComments(Long postId, Integer page, Integer size) ResponseEntity~PagedResponse~Comment~~
        +addComment(CommentRequest commentRequest, Long postId, UserPrincipal currentUser) ResponseEntity~Comment~
        +getComment(Long postId, Long id) ResponseEntity~Comment~
        +updateComment(Long postId, Long id, CommentRequest commentRequest, UserPrincipal currentUser) ResponseEntity~Comment~
        +deleteComment(Long postId, Long id, UserPrincipal currentUser) ResponseEntity~ApiResponse~
    }

    class CommentService {
        <<Interface>>
        +getAllComments(Long postId, Integer page, Integer size) PagedResponse~Comment~
        +addComment(CommentRequest commentRequest, Long postId, UserPrincipal currentUser) Comment
        +getComment(Long postId, Long id) Comment
        +updateComment(Long postId, Long id, CommentRequest commentRequest, UserPrincipal currentUser) Comment
        +deleteComment(Long postId, Long id, UserPrincipal currentUser) ApiResponse
    }

    class Comment {
        // 评论实体类
    }

    class CommentRequest {
        // 评论请求DTO
    }

    class PagedResponse~T~ {
        // 分页响应泛型类
    }

    class ApiResponse {
        -boolean success
        +getSuccess() boolean
    }

    class UserPrincipal {
        // 当前用户信息
    }

    CommentController --> CommentService : 依赖
    CommentController --> PagedResponse~Comment~ : 返回
    CommentController --> Comment : 返回
    CommentController --> ApiResponse : 返回
    CommentService ..|> Comment : 操作
    CommentService ..|> CommentRequest : 处理
    CommentService ..|> ApiResponse : 生成
```

该图展示了Spring Boot中评论控制器的类结构，CommentController通过依赖注入使用CommentService接口实现评论的CRUD操作。控制器接收路径参数和请求体，返回统一响应实体，涉及分页包装类PagedResponse和通用响应ApiResponse。权限控制通过@PreAuthorize实现，核心业务逻辑委托给CommentService处理。


### 内部方法调用关系图

```mermaid
graph TD
    A["CommentController"]
    B["属性: CommentService commentService"]
    C["方法: getAllComments"]
    D["方法: addComment"]
    E["方法: getComment"]
    F["方法: updateComment"]
    G["方法: deleteComment"]
    H["调用: commentService.getAllComments"]
    I["调用: commentService.addComment"]
    J["调用: commentService.getComment"]
    K["调用: commentService.updateComment"]
    L["调用: commentService.deleteComment"]
    M["返回: ResponseEntity<PagedResponse<Comment>>"]
    N["返回: ResponseEntity<Comment>"]
    O["返回: ResponseEntity<ApiResponse>"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    C --> H --> M
    D --> I --> N
    E --> J --> N
    F --> K --> N
    G --> L --> O
```

这段代码是一个Spring Boot的REST控制器，用于处理与评论相关的HTTP请求。它包含了五个主要方法，分别对应获取所有评论、添加评论、获取单个评论、更新评论和删除评论的操作。每个方法都通过CommentService来处理业务逻辑，并返回相应的HTTP响应。其中，添加、更新和删除操作需要用户具有相应的权限。整个流程清晰，每个方法都有明确的输入参数和返回类型，确保了代码的可读性和可维护性。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| commentService | CommentService | 自动注入CommentService实例。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getComment | ResponseEntity<Comment> | 这是一个Spring Boot的GET接口，通过postId和id获取评论详情，返回Comment对象和HTTP状态200。 |
| updateComment | ResponseEntity<Comment> | 这是一个Spring Boot的PUT接口，用于更新评论。需要USER或ADMIN权限，接收postId、id和评论请求，返回更新后的评论。 |
| addComment | ResponseEntity<Comment> | 这是一个Spring Boot的POST接口，需要USER角色权限，用于添加评论。接收评论请求、文章ID和当前用户信息，返回新创建的评论及201状态码。 |
| getAllComments | ResponseEntity<PagedResponse<Comment>> | 获取指定帖子的分页评论列表，默认页码和大小，返回分页响应和状态码。 |
| deleteComment | ResponseEntity<ApiResponse> | 删除评论接口，需USER或ADMIN权限，接收postId和评论id，返回操作结果及状态码。 |




