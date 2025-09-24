# 基础信息

|      |      |
|------|------|
| 名称 | PostServiceImpl |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/impl/PostServiceImpl.java |
| 包名 | com.sopromadze.blogapi.service.impl |
| 依赖项 | ['com.sopromadze.blogapi.exception.BadRequestException', 'com.sopromadze.blogapi.exception.ResourceNotFoundException', 'com.sopromadze.blogapi.exception.UnauthorizedException', 'com.sopromadze.blogapi.model.Category', 'com.sopromadze.blogapi.model.Post', 'com.sopromadze.blogapi.model.Tag', 'com.sopromadze.blogapi.model.role.RoleName', 'com.sopromadze.blogapi.model.user.User', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.payload.PostRequest', 'com.sopromadze.blogapi.payload.PostResponse', 'com.sopromadze.blogapi.repository.CategoryRepository', 'com.sopromadze.blogapi.repository.PostRepository', 'com.sopromadze.blogapi.repository.TagRepository', 'com.sopromadze.blogapi.repository.UserRepository', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.PostService', 'com.sopromadze.blogapi.utils.AppConstants', 'com.sopromadze.blogapi.utils.AppUtils', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.data.domain.Page', 'org.springframework.data.domain.PageRequest', 'org.springframework.data.domain.Pageable', 'org.springframework.data.domain.Sort', 'org.springframework.security.core.authority.SimpleGrantedAuthority', 'org.springframework.stereotype.Service', 'java.util.ArrayList', 'java.util.Collections', 'java.util.List', 'com.sopromadze.blogapi.utils.AppConstants.CATEGORY', 'com.sopromadze.blogapi.utils.AppConstants.CREATED_AT', 'com.sopromadze.blogapi.utils.AppConstants.ID', 'com.sopromadze.blogapi.utils.AppConstants.POST', 'com.sopromadze.blogapi.utils.AppConstants.TAG', 'com.sopromadze.blogapi.utils.AppConstants.USER'] |
| 概述说明 | PostServiceImpl实现了PostService接口，提供文章的分页查询、按用户、分类、标签筛选，以及增删改功能，包含权限校验和参数验证。 |

# 说明

PostServiceImpl类实现了PostService接口，提供了文章的分页查询、按用户、分类、标签筛选、更新、删除和新增功能。查询方法均支持分页参数校验，返回统一的分页响应格式。更新和删除操作会检查用户权限，仅允许作者或管理员执行。新增文章时处理标签的创建与关联，并返回包含分类和标签信息的响应。所有操作均包含资源存在性校验，异常情况会抛出相应错误。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| PostServiceImpl | class | PostServiceImpl实现PostService接口，提供文章的分页查询、按用户/分类/标签筛选、增删改功能，包含权限校验和参数验证。 |



## 类 PostServiceImpl

|      |      |
|------|------|
| 访问范围 | @Service;public |
| 类型 | class |
| 名称 | PostServiceImpl |
| 说明 | PostServiceImpl实现PostService接口，提供文章的分页查询、按用户/分类/标签筛选、增删改功能，包含权限校验和参数验证。 |


### UML类图

```mermaid
classDiagram
    class PostServiceImpl {
        -PostRepository postRepository
        -UserRepository userRepository
        -CategoryRepository categoryRepository
        -TagRepository tagRepository
        +PagedResponse~Post~ getAllPosts(int page, int size)
        +PagedResponse~Post~ getPostsByCreatedBy(String username, int page, int size)
        +PagedResponse~Post~ getPostsByCategory(Long id, int page, int size)
        +PagedResponse~Post~ getPostsByTag(Long id, int page, int size)
        +Post updatePost(Long id, PostRequest newPostRequest, UserPrincipal currentUser)
        +ApiResponse deletePost(Long id, UserPrincipal currentUser)
        +PostResponse addPost(PostRequest postRequest, UserPrincipal currentUser)
        +Post getPost(Long id)
        -validatePageNumberAndSize(int page, int size)
    }

    class PostRepository {
        <<Interface>>
        +findAll(Pageable pageable) Page~Post~
        +findByCreatedBy(Long userId, Pageable pageable) Page~Post~
        +findByCategory(Long categoryId, Pageable pageable) Page~Post~
        +findByTags(List~Tag~ tags, Pageable pageable) Page~Post~
        +findById(Long id) Optional~Post~
        +save(Post post) Post
        +deleteById(Long id) void
    }

    class UserRepository {
        <<Interface>>
        +getUserByName(String username) User
        +findById(Long id) Optional~User~
    }

    class CategoryRepository {
        <<Interface>>
        +findById(Long id) Optional~Category~
    }

    class TagRepository {
        <<Interface>>
        +findById(Long id) Optional~Tag~
        +findByName(String name) Tag
        +save(Tag tag) Tag
    }

    class PagedResponse~T~ {
        +List~T~ content
        +int page
        +int size
        +long totalElements
        +int totalPages
        +boolean last
    }

    class Post {
        -Long id
        -String title
        -String body
        -User user
        -Category category
        -List~Tag~ tags
        +getters/setters
    }

    class User {
        -Long id
        -String username
    }

    class Category {
        -Long id
        -String name
    }

    class Tag {
        -Long id
        -String name
    }

    class PostRequest {
        -String title
        -String body
        -Long categoryId
        -List~String~ tags
    }

    class PostResponse {
        -String title
        -String body
        -String category
        -List~String~ tags
    }

    class UserPrincipal {
        -Long id
        -Collection~GrantedAuthority~ authorities
    }

    class ApiResponse {
        -Boolean success
        -String message
    }

    PostServiceImpl --> PostRepository : 依赖
    PostServiceImpl --> UserRepository : 依赖
    PostServiceImpl --> CategoryRepository : 依赖
    PostServiceImpl --> TagRepository : 依赖
    PostServiceImpl --> PagedResponse~Post~ : 返回
    PostServiceImpl --> PostResponse : 返回
    PostServiceImpl --> ApiResponse : 返回
    Post --> User : 关联
    Post --> Category : 关联
    Post --> Tag : 关联
    PostRequest --> Tag : 包含
    PostResponse --> Tag : 包含
```

这段代码展示了一个博客系统的PostServiceImpl类，实现了PostService接口，提供了对文章(Post)的增删改查及分页查询功能。该类通过依赖注入的方式使用PostRepository、UserRepository、CategoryRepository和TagRepository来操作数据库，并返回PagedResponse、PostResponse等响应对象。类图清晰地展示了各实体类之间的关系以及服务类与仓库接口之间的依赖关系。


### 内部方法调用关系图

```mermaid
graph TD
    A["类PostServiceImpl"]
    B["依赖: PostRepository"]
    C["依赖: UserRepository"]
    D["依赖: CategoryRepository"]
    E["依赖: TagRepository"]
    F["方法: getAllPosts"]
    G["方法: getPostsByCreatedBy"]
    H["方法: getPostsByCategory"]
    I["方法: getPostsByTag"]
    J["方法: updatePost"]
    K["方法: deletePost"]
    L["方法: addPost"]
    M["方法: getPost"]
    N["私有方法: validatePageNumberAndSize"]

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

    F --> N
    G --> N
    H --> N
    I --> N
    J --> B
    J --> D
    K --> B
    L --> C
    L --> D
    L --> E
    M --> B
```

这段代码是PostServiceImpl类的实现，主要处理与帖子相关的业务逻辑。它通过多个Repository（Post、User、Category、Tag）进行数据访问，提供了分页获取所有帖子、按用户/分类/标签筛选帖子、更新/删除/添加帖子等功能。核心流程包括参数验证、数据库查询、权限检查和结果封装，其中分页查询方法都调用了validatePageNumberAndSize进行参数校验，更新和删除操作会检查用户权限。整体采用分层设计，业务逻辑与数据访问分离，符合Spring的服务层规范。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| postRepository | PostRepository | 使用@Autowired自动注入PostRepository实例。 |
| tagRepository | TagRepository | 自动注入TagRepository实例。 |
| userRepository | UserRepository | 自动注入UserRepository实例。 |
| categoryRepository | CategoryRepository | 使用@Autowired自动注入CategoryRepository实例。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getPostsByTag | PagedResponse<Post> | 该方法根据标签ID分页获取相关文章，验证分页参数后查询标签，按创建时间降序分页查询文章列表，返回分页结果及元数据。 |
| updatePost | Post | 更新文章方法：检查权限后修改标题、内容和分类，否则抛出无权限异常。 |
| getPostsByCreatedBy | PagedResponse<Post> | 该方法根据用户名分页获取用户创建的帖子，验证分页参数后查询用户信息，按创建时间降序分页查询帖子，最后返回分页响应结果。 |
| getPostsByCategory | PagedResponse<Post> | 该方法根据分类ID分页获取文章，验证参数后查询分类是否存在，按创建时间降序分页查询文章列表，返回包含分页信息的响应对象。 |
| getAllPosts | PagedResponse<Post> | 该方法分页查询所有帖子，验证参数后按创建时间降序排序，返回包含内容、页码、页数等信息的响应对象。 |
| deletePost | ApiResponse | 删除帖子方法：检查用户权限，仅允许作者或管理员删除，成功返回确认信息，否则抛出无权限异常。 |
| addPost | PostResponse | 该方法处理新增帖子请求，验证用户和分类存在，创建或获取标签，保存帖子并返回响应数据。 |
| getPost | Post | 该方法通过ID查询帖子，若不存在则抛出资源未找到异常。 |
| validatePageNumberAndSize | void | 验证页码和大小：页码不小于0，大小不小于0且不超过最大限制，否则抛出异常。 |




