# 基础信息

|      |      |
|------|------|
| 名称 | PostService |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/PostService.java |
| 包名 | com.sopromadze.blogapi.service |
| 依赖项 | ['com.sopromadze.blogapi.model.Post', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.payload.PostRequest', 'com.sopromadze.blogapi.payload.PostResponse', 'com.sopromadze.blogapi.security.UserPrincipal'] |
| 概述说明 | PostService接口提供分页获取所有文章、按用户、分类或标签筛选文章，以及增删改查文章的功能。 |

# 说明

PostService接口定义了文章管理功能，包括分页获取所有文章、按用户、分类或标签筛选文章，以及文章的增删改查操作。具体方法有：获取全部文章、按作者查询、按分类查询、按标签查询（均支持分页），更新文章（需验证用户权限），删除文章（需验证权限），添加新文章（需用户信息），以及根据ID获取单篇文章。所有分页查询返回PagedResponse对象，更新和添加操作涉及PostRequest参数和用户验证。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| PostService | interface | PostService接口提供分页获取所有文章、按用户、分类或标签筛选文章，以及增删改查文章的功能。 |



## 类 PostService

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | interface |
| 名称 | PostService |
| 说明 | PostService接口提供分页获取所有文章、按用户、分类或标签筛选文章，以及增删改查文章的功能。 |


### UML类图

```mermaid
classDiagram
    class PostService {
        <<Interface>>
        +PagedResponse~Post~ getAllPosts(int page, int size)
        +PagedResponse~Post~ getPostsByCreatedBy(String username, int page, int size)
        +PagedResponse~Post~ getPostsByCategory(Long id, int page, int size)
        +PagedResponse~Post~ getPostsByTag(Long id, int page, int size)
        +Post updatePost(Long id, PostRequest newPostRequest, UserPrincipal currentUser)
        +ApiResponse deletePost(Long id, UserPrincipal currentUser)
        +PostResponse addPost(PostRequest postRequest, UserPrincipal currentUser)
        +Post getPost(Long id)
    }

    class PagedResponse~T~ {
        <<Generic>>
    }
    class Post {
    }
    class PostRequest {
    }
    class UserPrincipal {
    }
    class ApiResponse {
    }
    class PostResponse {
    }

    PostService --> PagedResponse~Post~ : 返回分页结果
    PostService --> Post : 操作帖子实体
    PostService --> PostRequest : 接收请求数据
    PostService --> UserPrincipal : 校验用户权限
    PostService --> ApiResponse : 返回操作状态
    PostService --> PostResponse : 返回创建结果
```

这段代码定义了一个`PostService`接口，主要提供帖子（Post）的CRUD操作及分页查询功能。接口包含获取所有帖子、按用户/分类/标签筛选、更新/删除/添加帖子等方法，均涉及泛型分页响应`PagedResponse`和用户权限校验`UserPrincipal`。类图展示了接口与各数据实体（如`PostRequest`、`ApiResponse`）的依赖关系，体现了分层设计中服务层对数据对象和响应模型的调用逻辑。


### 内部方法调用关系图

```mermaid
graph TD
    A["接口PostService"]
    B["方法: PagedResponse<Post> getAllPosts(int page, int size)"]
    C["方法: PagedResponse<Post> getPostsByCreatedBy(String username, int page, int size)"]
    D["方法: PagedResponse<Post> getPostsByCategory(Long id, int page, int size)"]
    E["方法: PagedResponse<Post> getPostsByTag(Long id, int page, int size)"]
    F["方法: Post updatePost(Long id, PostRequest newPostRequest, UserPrincipal currentUser)"]
    G["方法: ApiResponse deletePost(Long id, UserPrincipal currentUser)"]
    H["方法: PostResponse addPost(PostRequest postRequest, UserPrincipal currentUser)"]
    I["方法: Post getPost(Long id)"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
```

该流程图展示了PostService接口的8个核心方法，包括分页查询（按用户/分类/标签）、增删改查等操作。所有方法都直接归属于接口节点，箭头表示接口与方法间的从属关系。方法签名完整保留了泛型、参数类型和返回类型，准确反映了接口定义的契约能力，特别是分页查询统一使用PagedResponse<Post>作为返回类型，而修改类操作则涉及PostRequest和UserPrincipal等业务对象。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getPostsByCreatedBy | PagedResponse<Post> | 获取指定用户创建的分页帖子列表，参数包括用户名、页码和每页数量。 |
| getAllPosts | PagedResponse<Post> | 获取分页帖子列表，参数为页码和每页数量，返回分页响应对象。 |
| getPostsByCategory | PagedResponse<Post> | 获取指定分类下的分页帖子列表，参数为分类ID、页码和每页数量，返回分页响应对象。 |
| getPostsByTag | PagedResponse<Post> | 通过标签ID分页获取帖子，返回分页响应对象。参数：标签ID、页码、每页数量。 |
| updatePost | Post | 更新指定ID的帖子内容，需验证用户权限。 |
| deletePost | ApiResponse | 删除指定ID的帖子，需验证当前用户权限。 |
| addPost | PostResponse | 添加帖子的接口方法，接收帖子请求和当前用户参数，返回帖子响应。 |
| getPost | Post | 根据ID获取帖子信息。 |




