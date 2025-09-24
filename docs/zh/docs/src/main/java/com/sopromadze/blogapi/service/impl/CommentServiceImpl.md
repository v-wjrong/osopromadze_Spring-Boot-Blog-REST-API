# 基础信息

|      |      |
|------|------|
| 名称 | CommentServiceImpl |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/impl/CommentServiceImpl.java |
| 包名 | com.sopromadze.blogapi.service.impl |
| 依赖项 | ['com.sopromadze.blogapi.exception.BlogapiException', 'com.sopromadze.blogapi.exception.ResourceNotFoundException', 'com.sopromadze.blogapi.model.Comment', 'com.sopromadze.blogapi.model.Post', 'com.sopromadze.blogapi.model.role.RoleName', 'com.sopromadze.blogapi.model.user.User', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.CommentRequest', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.repository.CommentRepository', 'com.sopromadze.blogapi.repository.PostRepository', 'com.sopromadze.blogapi.repository.UserRepository', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.CommentService', 'com.sopromadze.blogapi.utils.AppUtils', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.data.domain.Page', 'org.springframework.data.domain.PageRequest', 'org.springframework.data.domain.Pageable', 'org.springframework.data.domain.Sort', 'org.springframework.http.HttpStatus', 'org.springframework.security.core.authority.SimpleGrantedAuthority', 'org.springframework.stereotype.Service'] |
| 概述说明 | 评论服务实现类，提供评论的增删改查功能，包含权限校验和分页查询。 |

# 说明

该代码实现了一个评论服务类，包含获取、添加、更新和删除评论的功能。通过依赖注入使用评论、帖子和用户仓库。方法包括分页获取帖子评论、添加新评论（需验证用户和帖子）、获取单个评论（需验证所属关系）、更新评论（需验证权限和所属关系）以及删除评论（需验证权限和所属关系）。所有操作都进行了严格的权限和有效性检查，未授权或无效操作会抛出相应异常。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| CommentServiceImpl | class | 评论服务实现类，提供分页查询、添加、获取、更新和删除评论功能，包含权限校验和异常处理。 |



## 类 CommentServiceImpl

|      |      |
|------|------|
| 访问范围 | @Service;public |
| 类型 | class |
| 名称 | CommentServiceImpl |
| 说明 | 评论服务实现类，提供分页查询、添加、获取、更新和删除评论功能，包含权限校验和异常处理。 |


### UML类图

```mermaid
classDiagram
    class CommentServiceImpl {
        -CommentRepository commentRepository
        -PostRepository postRepository
        -UserRepository userRepository
        +PagedResponse~Comment~ getAllComments(Long postId, int page, int size)
        +Comment addComment(CommentRequest commentRequest, Long postId, UserPrincipal currentUser)
        +Comment getComment(Long postId, Long id)
        +Comment updateComment(Long postId, Long id, CommentRequest commentRequest, UserPrincipal currentUser)
        +ApiResponse deleteComment(Long postId, Long id, UserPrincipal currentUser)
    }

    class CommentRepository {
        <<Interface>>
        +Page~Comment~ findByPostId(Long postId, Pageable pageable)
        +Optional~Comment~ findById(Long id)
        +Comment save(Comment comment)
        +void deleteById(Long id)
    }

    class PostRepository {
        <<Interface>>
        +Optional~Post~ findById(Long id)
    }

    class UserRepository {
        <<Interface>>
        +User getUser(UserPrincipal currentUser)
    }

    class Comment {
        +Long id
        +String body
        +User user
        +Post post
        +String name
        +String email
    }

    class Post {
        +Long id
    }

    class User {
        +Long id
        +String username
        +String email
    }

    class UserPrincipal {
        +Long getId()
        +String getUsername()
        +String getEmail()
        +Collection~GrantedAuthority~ getAuthorities()
    }

    class CommentRequest {
        +String body
    }

    class PagedResponse~T~ {
        +List~T~ content
        +int page
        +int size
        +long totalElements
        +int totalPages
        +boolean last
    }

    class ApiResponse {
        +Boolean success
        +String message
    }

    CommentServiceImpl --> CommentRepository : 依赖
    CommentServiceImpl --> PostRepository : 依赖
    CommentServiceImpl --> UserRepository : 依赖
    CommentServiceImpl --> Comment : 创建/返回
    CommentServiceImpl --> PagedResponse~Comment~ : 返回
    CommentServiceImpl --> ApiResponse : 返回
    Comment --> Post : 关联
    Comment --> User : 关联
    UserRepository --> User : 返回
    PostRepository --> Post : 返回
```

这段代码实现了一个评论服务，主要功能包括获取评论列表、添加评论、获取单个评论、更新评论和删除评论。服务通过依赖注入的方式使用评论仓库、帖子仓库和用户仓库进行数据操作，并实现了权限验证和业务逻辑处理。类图展示了服务与各个仓库、实体类之间的关系，以及数据传输对象的结构。


### 内部方法调用关系图

```mermaid
graph TD
    A["CommentServiceImpl"]
    B["常量定义"]
    C["Repository依赖注入"]
    D["方法: getAllComments"]
    E["方法: addComment"]
    F["方法: getComment"]
    G["方法: updateComment"]
    H["方法: deleteComment"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H

    D --> D1["验证分页参数"]
    D --> D2["创建分页对象"]
    D --> D3["查询评论"]
    D --> D4["返回分页结果"]

    E --> E1["查找帖子"]
    E --> E2["获取用户"]
    E --> E3["创建评论"]
    E --> E4["设置属性"]
    E --> E5["保存评论"]

    F --> F1["查找帖子"]
    F --> F2["查找评论"]
    F --> F3["验证归属"]
    F --> F4["返回评论或异常"]

    G --> G1["查找帖子"]
    G --> G2["查找评论"]
    G --> G3["验证归属"]
    G --> G4["验证权限"]
    G --> G5["更新评论或异常"]

    H --> H1["查找帖子"]
    H --> H2["查找评论"]
    H --> H3["验证归属"]
    H --> H4["验证权限"]
    H --> H5["删除评论或异常"]
```

该流程图展示了CommentServiceImpl类的核心结构和主要方法调用关系。类包含5个主要方法：获取分页评论、添加评论、获取单个评论、更新评论和删除评论。每个方法都遵循"查询-验证-操作"的逻辑流程，其中涉及与PostRepository和CommentRepository的交互，以及严格的权限和归属验证。异常处理贯穿始终，确保数据一致性和安全性。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| postRepository | PostRepository | 使用@Autowired自动注入PostRepository实例。 |
| COMMENT_DOES_NOT_BELONG_TO_POST = "Comment does not belong to post" | String | 常量定义：评论不属于帖子的错误提示信息。 |
| commentRepository | CommentRepository | 使用@Autowired自动注入CommentRepository实例。 |
| userRepository | UserRepository | 自动注入UserRepository实例。 |
| POST_STR = "Post" | String | 定义静态常量字符串POST_STR，值为"Post"。 |
| COMMENT_STR = "Comment" | String | 定义常量字符串COMMENT_STR，值为"Comment"。 |
| ID_STR = "id" | String | 定义私有静态常量字符串ID_STR，值为"id"。 |
| THIS_COMMENT = " this comment" | String | 定义私有静态常量THIS_COMMENT，值为" this comment"。 |
| YOU_DON_T_HAVE_PERMISSION_TO = "You don't have permission to " | String | 定义常量字符串，提示用户无权限执行操作。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| addComment | Comment | 该方法为指定帖子添加评论，验证帖子存在后关联用户信息并保存评论。 |
| getComment | Comment | 该方法通过ID获取指定文章的评论，验证评论所属文章匹配后返回评论，否则抛出异常。 |
| updateComment | Comment | 更新评论方法：检查帖子与评论归属，验证用户权限（本人或管理员），更新评论内容并保存，否则抛出权限异常。 |
| deleteComment | ApiResponse | 该方法删除指定评论，首先验证评论所属文章及用户权限，仅允许评论作者或管理员删除，否则抛出异常。 |
| getAllComments | PagedResponse<Comment> | 该方法根据帖子ID分页获取评论，验证分页参数后按创建时间降序排序，返回包含评论列表及分页信息的响应对象。 |




