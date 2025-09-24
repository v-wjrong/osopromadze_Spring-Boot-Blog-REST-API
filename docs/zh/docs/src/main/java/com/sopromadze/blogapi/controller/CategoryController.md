# 基础信息

|      |      |
|------|------|
| 名称 | CategoryController |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/controller/CategoryController.java |
| 包名 | com.sopromadze.blogapi.controller |
| 依赖项 | ['com.sopromadze.blogapi.exception.UnauthorizedException', 'com.sopromadze.blogapi.model.Category', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.security.CurrentUser', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.CategoryService', 'com.sopromadze.blogapi.utils.AppConstants', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.http.ResponseEntity', 'org.springframework.security.access.prepost.PreAuthorize', 'org.springframework.web.bind.annotation.DeleteMapping', 'org.springframework.web.bind.annotation.GetMapping', 'org.springframework.web.bind.annotation.PathVariable', 'org.springframework.web.bind.annotation.PostMapping', 'org.springframework.web.bind.annotation.PutMapping', 'org.springframework.web.bind.annotation.RequestBody', 'org.springframework.web.bind.annotation.RequestMapping', 'org.springframework.web.bind.annotation.RequestParam', 'org.springframework.web.bind.annotation.RestController', 'javax.validation.Valid'] |
| 概述说明 | 这是一个Spring Boot的CategoryController类，提供分类的增删改查API。包含分页查询、添加（需USER权限）、获取单个分类、更新（需USER或ADMIN权限）和删除（需USER或ADMIN权限）功能。 |

# 说明

这是一个Spring Boot的类别控制器类，通过REST API提供类别管理功能。它包含五个端点：获取分页类别列表（支持自定义页码和大小）、添加新类别（需要USER角色）、根据ID获取单个类别、更新类别信息（需要USER或ADMIN角色）和删除类别（需要USER或ADMIN角色）。所有操作都通过CategoryService处理业务逻辑，部分操作需要认证并获取当前用户信息。添加和更新操作会对请求体进行验证。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| CategoryController | class | 这是一个Spring Boot的类别控制器，提供分页查询、新增、获取、更新和删除类别功能，部分操作需用户或管理员权限。 |



## 类 CategoryController

|      |      |
|------|------|
| 访问范围 | @RestController;@RequestMapping("/api/categories");public |
| 类型 | class |
| 名称 | CategoryController |
| 说明 | 这是一个Spring Boot的类别控制器，提供分页查询、新增、获取、更新和删除类别功能，部分操作需用户或管理员权限。 |


### UML类图

```mermaid
classDiagram
    class CategoryController {
        -CategoryService categoryService
        +getAllCategories(Integer page, Integer size) PagedResponse~Category~
        +addCategory(@Valid Category category, @CurrentUser UserPrincipal currentUser) ResponseEntity~Category~
        +getCategory(Long id) ResponseEntity~Category~
        +updateCategory(Long id, @Valid Category category, @CurrentUser UserPrincipal currentUser) ResponseEntity~Category~
        +deleteCategory(Long id, @CurrentUser UserPrincipal currentUser) ResponseEntity~ApiResponse~
    }

    class CategoryService {
        <<Interface>>
        +getAllCategories(Integer page, Integer size) PagedResponse~Category~
        +addCategory(Category category, UserPrincipal currentUser) ResponseEntity~Category~
        +getCategory(Long id) ResponseEntity~Category~
        +updateCategory(Long id, Category category, UserPrincipal currentUser) ResponseEntity~Category~
        +deleteCategory(Long id, UserPrincipal currentUser) ResponseEntity~ApiResponse~
    }

    class PagedResponse~T~ {
        <<GenericType>>
    }

    class ResponseEntity~T~ {
        <<GenericType>>
    }

    class ApiResponse {
    }

    class Category {
    }

    class UserPrincipal {
    }

    CategoryController --> CategoryService : 依赖
    CategoryController --> PagedResponse~Category~ : 返回
    CategoryController --> ResponseEntity~Category~ : 返回
    CategoryController --> ResponseEntity~ApiResponse~ : 返回
    CategoryController --> Category : 参数
    CategoryController --> UserPrincipal : 参数
    CategoryService ..|> CategoryController : 实现
```

该类图展示了Spring Boot中一个典型的REST控制器`CategoryController`及其依赖关系。控制器通过`CategoryService`接口处理分类相关的CRUD操作，返回分页响应`PagedResponse`或通用响应`ResponseEntity`。类图中包含了泛型类型、接口实现关系，以及控制器与DTO/实体类之间的参数传递关系，完整呈现了分层架构中各组件的协作方式。


### 内部方法调用关系图

```mermaid
graph TD
    A["CategoryController"]
    B["依赖注入: @Autowired CategoryService"]
    C["GET /api/categories --> getAllCategories"]
    D["POST /api/categories --> addCategory"]
    E["GET /api/categories/{id} --> getCategory"]
    F["PUT /api/categories/{id} --> updateCategory"]
    G["DELETE /api/categories/{id} --> deleteCategory"]
    H["调用: categoryService.getAllCategories"]
    I["调用: categoryService.addCategory"]
    J["调用: categoryService.getCategory"]
    K["调用: categoryService.updateCategory"]
    L["调用: categoryService.deleteCategory"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    C --> H
    D --> I
    E --> J
    F --> K
    G --> L
```

该流程图展示了Spring Boot中CategoryController类的核心结构。控制器通过RESTful接口暴露五个端点，分别对应分类的增删改查操作。每个端点方法都委托给CategoryService实现具体业务逻辑，其中POST/PUT/DELETE操作需要权限验证。箭头清晰体现了从控制器到服务层的调用链路，同时标注了HTTP方法和路径映射关系。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| categoryService | CategoryService | 使用@Autowired自动注入CategoryService实例。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| deleteCategory | ResponseEntity<ApiResponse> | 这是一个删除分类的API接口，需要USER或ADMIN权限，接收分类ID和当前用户信息，调用服务层执行删除操作并返回响应。 |
| updateCategory | ResponseEntity<Category> | 这是一个Spring Boot的PUT接口，路径为"/{id}"，需要USER或ADMIN权限。它接收ID和Category对象，验证后调用服务更新分类，返回响应实体。 |
| addCategory | ResponseEntity<Category> | 这是一个Spring Boot控制器方法，使用@PostMapping处理POST请求，要求用户具有USER角色。方法接收有效的Category对象和当前用户信息，调用服务层添加分类并返回响应实体。 |
| getCategory | ResponseEntity<Category> | 这是一个Spring Boot的GET接口，通过ID查询分类信息，返回Category对象。 |
| getAllCategories | PagedResponse<Category> | 获取所有分类的分页数据，支持自定义页码和每页大小，默认使用预设值。 |




