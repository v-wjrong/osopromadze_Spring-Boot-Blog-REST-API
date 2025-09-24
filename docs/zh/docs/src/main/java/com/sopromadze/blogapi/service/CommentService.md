# 基础信息

|      |      |
|------|------|
| 名称 | CommentService |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/CommentService.java |
| 包名 | com.sopromadze.blogapi.service |
| 依赖项 | ['com.sopromadze.blogapi.model.Comment', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.CommentRequest', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.security.UserPrincipal'] |
| 概述说明 | CommentService接口提供评论管理功能，包括分页获取、添加、查询、更新和删除评论操作，支持指定帖子和用户权限验证。 |

# 说明

该接口定义了评论服务的基本功能，包括分页获取指定帖子的所有评论、添加新评论、获取单个评论、更新评论内容以及删除评论。所有操作均需指定帖子ID，部分操作需要验证用户权限。返回类型包括分页评论列表、单个评论对象及通用API响应。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| CommentService | interface | CommentService接口提供评论管理功能，包括分页获取、添加、查询、更新和删除评论操作，支持指定帖子和用户权限验证。 |



## 类 CommentService

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | interface |
| 名称 | CommentService |
| 说明 | CommentService接口提供评论管理功能，包括分页获取、添加、查询、更新和删除评论操作，支持指定帖子和用户权限验证。 |


### UML类图

```mermaid
classDiagram
    class CommentService {
        <<Interface>>
        +PagedResponse~Comment~ getAllComments(Long postId, int page, int size)
        +Comment addComment(CommentRequest commentRequest, Long postId, UserPrincipal currentUser)
        +Comment getComment(Long postId, Long id)
        +Comment updateComment(Long postId, Long id, CommentRequest commentRequest, UserPrincipal currentUser)
        +ApiResponse deleteComment(Long postId, Long id, UserPrincipal currentUser)
    }

    class PagedResponse~T~ {
        <<Generic>>
    }
    class Comment {
    }
    class CommentRequest {
    }
    class UserPrincipal {
    }
    class ApiResponse {
    }

    CommentService --> PagedResponse : 使用
    CommentService --> Comment : 返回
    CommentService --> CommentRequest : 参数
    CommentService --> UserPrincipal : 参数
    CommentService --> ApiResponse : 返回
```

该类图展示了`CommentService`接口及其关联的泛型与实体类。接口定义了评论的增删改查功能，使用`PagedResponse`分页返回评论列表，操作涉及`CommentRequest`请求体和`UserPrincipal`用户凭证，返回类型包括`Comment`和`ApiResponse`。箭头表示接口方法参数与返回值的依赖关系，体现了评论模块的核心交互逻辑。


### 内部方法调用关系图

```mermaid
graph TD
    A["接口CommentService"]
    B["方法: PagedResponse<Comment> getAllComments(Long postId, int page, int size)"]
    C["方法: Comment addComment(CommentRequest commentRequest, Long postId, UserPrincipal currentUser)"]
    D["方法: Comment getComment(Long postId, Long id)"]
    E["方法: Comment updateComment(Long postId, Long id, CommentRequest commentRequest, UserPrincipal currentUser)"]
    F["方法: ApiResponse deleteComment(Long postId, Long id, UserPrincipal currentUser)"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
```

该流程图展示了`CommentService`接口的五个核心方法。接口定义了评论相关的CRUD操作，包括分页获取评论、添加评论、获取单个评论、更新评论和删除评论。每个方法都明确标注了参数类型和返回类型，体现了对评论数据的完整管理能力，其中三个方法需要验证用户权限（`UserPrincipal`参数）。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| updateComment | Comment | 更新指定帖子下的评论，需提供帖子ID、评论ID、新评论内容及当前用户信息。 |
| addComment | Comment | 添加评论方法：接收评论请求、帖子ID和当前用户，返回评论对象。 |
| getAllComments | PagedResponse<Comment> | 获取指定帖子的分页评论列表，参数包括帖子ID、页码和每页大小，返回分页的评论数据。 |
| deleteComment | ApiResponse | 删除评论接口：根据帖子ID和评论ID，验证当前用户权限后执行删除操作。 |
| getComment | Comment | 获取指定帖子ID和评论ID的评论信息。 |




