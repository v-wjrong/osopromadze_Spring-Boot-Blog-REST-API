# 基础信息

|      |      |
|------|------|
| 名称 | CategoryServiceImpl |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/impl/CategoryServiceImpl.java |
| 包名 | com.sopromadze.blogapi.service.impl |
| 依赖项 | ['com.sopromadze.blogapi.exception.ResourceNotFoundException', 'com.sopromadze.blogapi.exception.UnauthorizedException', 'com.sopromadze.blogapi.model.Category', 'com.sopromadze.blogapi.model.role.RoleName', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.repository.CategoryRepository', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.CategoryService', 'com.sopromadze.blogapi.utils.AppUtils', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.data.domain.Page', 'org.springframework.data.domain.PageRequest', 'org.springframework.data.domain.Pageable', 'org.springframework.data.domain.Sort', 'org.springframework.http.HttpStatus', 'org.springframework.http.ResponseEntity', 'org.springframework.security.core.authority.SimpleGrantedAuthority', 'org.springframework.stereotype.Service', 'java.util.Collections', 'java.util.List'] |
| 概述说明 | CategoryServiceImpl实现CategoryService接口，提供分类的分页查询、获取、新增、更新和删除功能，支持权限校验。 |

# 说明

该代码实现了一个分类服务类，提供分类的增删改查功能。包含获取分页分类列表、根据ID查询分类、添加分类、更新分类和删除分类等方法。更新和删除操作会检查当前用户权限，只有创建者或管理员才能执行。分页查询支持按创建时间降序排序，并返回包含分页信息的响应对象。所有方法都处理了资源不存在和未授权的情况，返回相应的错误信息。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| CategoryServiceImpl | class | CategoryService实现类，提供分类的分页查询、按ID查询、新增、更新和删除功能，更新和删除需创建者或管理员权限。 |



## 类 CategoryServiceImpl

|      |      |
|------|------|
| 访问范围 | @Service;public |
| 类型 | class |
| 名称 | CategoryServiceImpl |
| 说明 | CategoryService实现类，提供分类的分页查询、按ID查询、新增、更新和删除功能，更新和删除需创建者或管理员权限。 |


### UML类图

```mermaid
classDiagram
    class CategoryServiceImpl {
        -CategoryRepository categoryRepository
        +PagedResponse~Category~ getAllCategories(int page, int size)
        +ResponseEntity~Category~ getCategory(Long id)
        +ResponseEntity~Category~ addCategory(Category category, UserPrincipal currentUser)
        +ResponseEntity~Category~ updateCategory(Long id, Category newCategory, UserPrincipal currentUser)
        +ResponseEntity~ApiResponse~ deleteCategory(Long id, UserPrincipal currentUser)
    }

    <<Interface>> CategoryService {
        <<Interface>>
        +PagedResponse~Category~ getAllCategories(int page, int size)
        +ResponseEntity~Category~ getCategory(Long id)
        +ResponseEntity~Category~ addCategory(Category category, UserPrincipal currentUser)
        +ResponseEntity~Category~ updateCategory(Long id, Category newCategory, UserPrincipal currentUser)
        +ResponseEntity~ApiResponse~ deleteCategory(Long id, UserPrincipal currentUser)
    }

    class CategoryRepository {
        +Page~Category~ findAll(Pageable pageable)
        +Optional~Category~ findById(Long id)
        +Category save(Category entity)
        +void deleteById(Long id)
    }

    class PagedResponse~T~ {
        +List~T~ content
        +int page
        +int size
        +long totalElements
        +int totalPages
        +boolean last
    }

    class ResponseEntity~T~ {
        +T body
        +HttpStatus statusCode
    }

    class ApiResponse {
        +Boolean success
        +String message
    }

    class UserPrincipal {
        +Long getId()
        +Collection~GrantedAuthority~ getAuthorities()
    }

    CategoryServiceImpl ..|> CategoryService : 实现
    CategoryServiceImpl --> CategoryRepository : 依赖
    CategoryServiceImpl --> PagedResponse~Category~ : 构造返回
    CategoryServiceImpl --> ResponseEntity~Category~ : 构造返回
    CategoryServiceImpl --> ResponseEntity~ApiResponse~ : 构造返回
    CategoryServiceImpl --> UserPrincipal : 依赖
```

类图描述：该图展示了CategoryServiceImpl类实现CategoryService接口，并通过依赖CategoryRepository进行数据操作。主要功能包括分类的分页查询、增删改查，涉及PagedResponse和ResponseEntity等通用返回结构，同时通过UserPrincipal进行权限校验。各方法严格遵循RESTful规范，返回状态码和标准化响应体。


### 内部方法调用关系图

```mermaid
graph TD
    A["类CategoryServiceImpl"]
    B["依赖注入: CategoryRepository"]
    C["方法: getAllCategories(int page, int size)"]
    D["方法: getCategory(Long id)"]
    E["方法: addCategory(Category category, UserPrincipal currentUser)"]
    F["方法: updateCategory(Long id, Category newCategory, UserPrincipal currentUser)"]
    G["方法: deleteCategory(Long id, UserPrincipal currentUser)"]
    H["调用: AppUtils.validatePageNumberAndSize"]
    I["调用: categoryRepository.findAll"]
    J["调用: categoryRepository.findById"]
    K["调用: categoryRepository.save"]
    L["调用: categoryRepository.deleteById"]
    M["异常处理: ResourceNotFoundException"]
    N["异常处理: UnauthorizedException"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    C --> H
    C --> I
    D --> J
    D --> M
    E --> K
    F --> J
    F --> M
    F --> N
    G --> J
    G --> M
    G --> N
    G --> L
```

流程图描述：该流程图展示了CategoryServiceImpl类的核心结构和调用关系。类通过@Autowired注入CategoryRepository，包含5个主要方法：分页查询(getAllCategories)、单条查询(getCategory)、新增(addCategory)、更新(updateCategory)和删除(deleteCategory)。关键调用包括参数校验、数据库操作(findAll/findById/save/deleteById)和异常处理(ResourceNotFoundException/UnauthorizedException)。权限控制体现在更新和删除方法中，通过校验当前用户权限决定操作是否允许。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| categoryRepository | CategoryRepository | 使用@Autowired自动注入CategoryRepository实例。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| deleteCategory | ResponseEntity<ApiResponse> | 该方法用于删除分类，首先检查分类是否存在，然后验证当前用户是否有权限（创建者或管理员），有则删除并返回成功，否则抛出未授权异常。 |
| updateCategory | ResponseEntity<Category> | 更新分类方法：检查用户权限，允许创建者或管理员修改分类名称，否则抛出未授权异常。成功更新后返回修改后的分类信息。 |
| getAllCategories | PagedResponse<Category> | 该方法分页查询所有分类，验证参数后按创建时间降序排序，返回包含分页信息的响应对象。若无数据返回空列表。 |
| addCategory | ResponseEntity<Category> | 该方法用于添加新分类，接收分类对象和当前用户信息，保存后返回创建成功的响应及新分类数据。 |
| getCategory | ResponseEntity<Category> | 该方法通过ID查询分类，若不存在则抛出异常，成功时返回分类及HTTP状态200。 |




