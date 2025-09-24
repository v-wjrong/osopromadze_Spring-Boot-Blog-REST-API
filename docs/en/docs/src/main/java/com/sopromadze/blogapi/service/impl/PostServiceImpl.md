# Basic Information

|      |      |
|------|------|
| Name | PostServiceImpl |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/impl/PostServiceImpl.java |
| Package Name | com.sopromadze.blogapi.service.impl |
| Dependencies | ['com.sopromadze.blogapi.exception.BadRequestException', 'com.sopromadze.blogapi.exception.ResourceNotFoundException', 'com.sopromadze.blogapi.exception.UnauthorizedException', 'com.sopromadze.blogapi.model.Category', 'com.sopromadze.blogapi.model.Post', 'com.sopromadze.blogapi.model.Tag', 'com.sopromadze.blogapi.model.role.RoleName', 'com.sopromadze.blogapi.model.user.User', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.payload.PostRequest', 'com.sopromadze.blogapi.payload.PostResponse', 'com.sopromadze.blogapi.repository.CategoryRepository', 'com.sopromadze.blogapi.repository.PostRepository', 'com.sopromadze.blogapi.repository.TagRepository', 'com.sopromadze.blogapi.repository.UserRepository', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.PostService', 'com.sopromadze.blogapi.utils.AppConstants', 'com.sopromadze.blogapi.utils.AppUtils', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.data.domain.Page', 'org.springframework.data.domain.PageRequest', 'org.springframework.data.domain.Pageable', 'org.springframework.data.domain.Sort', 'org.springframework.security.core.authority.SimpleGrantedAuthority', 'org.springframework.stereotype.Service', 'java.util.ArrayList', 'java.util.Collections', 'java.util.List', 'com.sopromadze.blogapi.utils.AppConstants.CATEGORY', 'com.sopromadze.blogapi.utils.AppConstants.CREATED_AT', 'com.sopromadze.blogapi.utils.AppConstants.ID', 'com.sopromadze.blogapi.utils.AppConstants.POST', 'com.sopromadze.blogapi.utils.AppConstants.TAG', 'com.sopromadze.blogapi.utils.AppConstants.USER'] |
| Brief Description | PostServiceImpl implements the PostService interface, providing paginated queries for articles, filtering by user, category, and tags, as well as CRUD operations, including permission validation and parameter verification. |

# Description

The PostServiceImpl class implements the PostService interface, providing functionalities for paginated querying of posts, filtering by user, category, or tag, as well as updating, deleting, and adding posts. All query methods support pagination parameter validation and return a unified paginated response format. Update and delete operations include user permission checks, allowing only the author or administrators to perform them. When adding a new post, it handles tag creation and association, returning a response that includes category and tag information. All operations include resource existence validation, with corresponding errors thrown for exceptional cases.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| PostServiceImpl | class | PostServiceImpl implements the PostService interface, providing paginated querying of articles, filtering by user/category/tag, and CRUD operations, including permission validation and parameter verification. |



## Class PostServiceImpl

|      |      |
|------|------|
| Access Modifier | @Service;public |
| Type | class |
| Name | PostServiceImpl |
| Description | PostServiceImpl implements the PostService interface, providing paginated querying of articles, filtering by user/category/tag, and CRUD operations, including permission validation and parameter verification. |


### UML Class Diagram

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

    PostServiceImpl --> PostRepository : depends
    PostServiceImpl --> UserRepository : depends
    PostServiceImpl --> CategoryRepository : depends
    PostServiceImpl --> TagRepository : depends
    PostServiceImpl --> PagedResponse~Post~ : returns
    PostServiceImpl --> PostResponse : returns
    PostServiceImpl --> ApiResponse : returns
    Post --> User : association
    Post --> Category : association
    Post --> Tag : association
    PostRequest --> Tag : contains
    PostResponse --> Tag : contains
```

This code demonstrates the PostServiceImpl class of a blog system, which implements the PostService interface and provides CRUD and pagination query functionalities for Posts. The class utilizes PostRepository, UserRepository, CategoryRepository, and TagRepository through dependency injection to interact with the database, and returns response objects such as PagedResponse and PostResponse. The class diagram clearly illustrates the relationships between entity classes and the dependencies between the service class and repository interfaces.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class PostServiceImpl"]
    B["Dependency: PostRepository"]
    C["Dependency: UserRepository"]
    D["Dependency: CategoryRepository"]
    E["Dependency: TagRepository"]
    F["Method: getAllPosts"]
    G["Method: getPostsByCreatedBy"]
    H["Method: getPostsByCategory"]
    I["Method: getPostsByTag"]
    J["Method: updatePost"]
    K["Method: deletePost"]
    L["Method: addPost"]
    M["Method: getPost"]
    N["Private Method: validatePageNumberAndSize"]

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

This code represents the implementation of the PostServiceImpl class, which primarily handles business logic related to posts. It accesses data through multiple repositories (Post, User, Category, Tag) and provides functionalities such as paginated retrieval of all posts, filtering posts by user/category/tag, and updating/deleting/adding posts. The core workflow includes parameter validation, database queries, permission checks, and result encapsulation. Pagination query methods all invoke validatePageNumberAndSize for parameter validation, while update and delete operations verify user permissions. The overall design follows a layered architecture, separating business logic from data access, and complies with Spring's service layer specifications.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| postRepository | PostRepository | Use @Autowired to automatically inject an instance of PostRepository. |
| tagRepository | TagRepository | Automatically injects a TagRepository instance. |
| userRepository | UserRepository | Automatically inject the UserRepository instance. |
| categoryRepository | CategoryRepository | Using @Autowired to automatically inject an instance of CategoryRepository. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getPostsByTag | PagedResponse<Post> | This method retrieves related articles paginated by tag ID. After validating the pagination parameters, it queries the tag and fetches the article list in descending order of creation time, then returns the paginated results along with metadata. |
| updatePost | Post | Method for updating an article: After checking permissions, modify the title, content, and category; otherwise, throw a no-permission exception. |
| getPostsByCreatedBy | PagedResponse<Post> | This method retrieves posts created by a user in a paginated manner based on the username. After validating the pagination parameters, it queries the user information, then fetches the posts in descending order of creation time with pagination, and finally returns the paginated response result. |
| getPostsByCategory | PagedResponse<Post> | This method retrieves articles paginated by category ID, verifies the parameters, checks if the category exists, queries the article list in descending order by creation time, and returns a response object containing pagination information. |
| getAllPosts | PagedResponse<Post> | This method paginates and queries all posts, validates the parameters, sorts them in descending order by creation time, and returns a response object containing information such as content, page number, and total pages. |
| deletePost | ApiResponse | Method for deleting posts: Check user permissions, only allow the author or administrator to delete, return a confirmation message upon success, otherwise throw a permission denied exception. |
| addPost | PostResponse | This method handles the new post request, verifies the existence of the user and category, creates or retrieves tags, saves the post, and returns the response data. |
| getPost | Post | This method queries a post by ID and throws a resource not found exception if it does not exist. |
| validatePageNumberAndSize | void | Verify page number and size: the page number must not be less than 0, and the size must not be less than 0 or exceed the maximum limit; otherwise, an exception will be thrown. |




