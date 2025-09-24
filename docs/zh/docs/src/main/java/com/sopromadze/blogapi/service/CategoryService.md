# 基础信息

|      |      |
|------|------|
| 名称 | CategoryService |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/CategoryService.java |
| 包名 | com.sopromadze.blogapi.service |
| 依赖项 | ['com.sopromadze.blogapi.exception.UnauthorizedException', 'com.sopromadze.blogapi.model.Category', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.security.UserPrincipal', 'org.springframework.http.ResponseEntity'] |
| 概述说明 | 分类服务接口，提供分页查询、按ID查询、新增、更新和删除分类功能，部分操作需验证用户权限。 |

# 说明

该接口定义了分类管理的核心功能，包括分页获取所有分类、根据ID查询单个分类、添加新分类（需当前用户权限）、更新分类信息（需权限校验并可能抛出未授权异常）以及删除分类（需权限校验并返回操作结果）。所有操作均围绕分类实体展开，涉及用户权限控制和分页处理。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| CategoryService | interface | CategoryService接口提供分类管理功能，包括分页查询、获取、添加、更新和删除分类，部分操作需验证用户权限。 |



## 类 CategoryService

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | interface |
| 名称 | CategoryService |
| 说明 | CategoryService接口提供分类管理功能，包括分页查询、获取、添加、更新和删除分类，部分操作需验证用户权限。 |


### UML类图

```mermaid
classDiagram
    class CategoryService {
        <<Interface>>
        +PagedResponse~Category~ getAllCategories(int page, int size)
        +ResponseEntity~Category~ getCategory(Long id)
        +ResponseEntity~Category~ addCategory(Category category, UserPrincipal currentUser)
        +ResponseEntity~Category~ updateCategory(Long id, Category newCategory, UserPrincipal currentUser) throws UnauthorizedException
        +ResponseEntity~ApiResponse~ deleteCategory(Long id, UserPrincipal currentUser) throws UnauthorizedException
    }

    class PagedResponse~T~ {
        // 泛型分页响应类
    }

    class Category {
        // 分类实体类
    }

    class ResponseEntity~T~ {
        // HTTP响应实体封装类
    }

    class UserPrincipal {
        // 用户认证信息类
    }

    class ApiResponse {
        // 通用API响应类
    }

    class UnauthorizedException {
        // 未授权异常类
    }

    CategoryService --> PagedResponse : 使用
    CategoryService --> Category : 操作
    CategoryService --> ResponseEntity : 返回
    CategoryService --> UserPrincipal : 依赖
    CategoryService --> ApiResponse : 返回
    CategoryService --> UnauthorizedException : 可能抛出
```

该类图展示了一个分类服务接口`CategoryService`及其关联类。接口定义了分页查询、获取、添加、更新和删除分类的方法，涉及`Category`实体操作、`UserPrincipal`用户认证、`PagedResponse`分页封装及异常处理。所有方法均返回`ResponseEntity`统一响应结构，更新和删除操作可能抛出`UnauthorizedException`。泛型类通过`~T~`语法标注，接口用`<<Interface>>`标识。


### 内部方法调用关系图

```mermaid
graph TD
    A["接口CategoryService"]
    B["方法: PagedResponse<Category> getAllCategories(int page, int size)"]
    C["方法: ResponseEntity<Category> getCategory(Long id)"]
    D["方法: ResponseEntity<Category> addCategory(Category category, UserPrincipal currentUser)"]
    E["方法: ResponseEntity<Category> updateCategory(Long id, Category newCategory, UserPrincipal currentUser)"]
    F["异常: throws UnauthorizedException"]
    G["方法: ResponseEntity<ApiResponse> deleteCategory(Long id, UserPrincipal currentUser)"]
    H["异常: throws UnauthorizedException"]

    A --> B
    A --> C
    A --> D
    A --> E
    E -.-> F
    A --> G
    G -.-> H
```

该流程图展示了CategoryService接口的结构，包含5个核心方法及其关联关系。接口定义了分类的增删改查操作，其中updateCategory和deleteCategory方法可能抛出未授权异常。每个方法都明确标注了返回类型和参数，体现了分页查询、用户权限控制等关键功能。箭头连接表示方法从属于接口，虚线箭头表示异常关联关系。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| deleteCategory | ResponseEntity<ApiResponse> | 删除指定分类，需用户授权，成功返回响应实体，失败抛出未授权异常。 |
| getCategory | ResponseEntity<Category> | 获取指定ID的分类实体对象。 |
| getAllCategories | PagedResponse<Category> | 分页获取所有分类，参数为页码和每页数量，返回分页响应对象。 |
| updateCategory | ResponseEntity<Category> | 更新分类接口，需提供ID和新分类数据，验证当前用户权限，失败抛出未授权异常。 |
| addCategory | ResponseEntity<Category> | 添加分类接口，接收分类对象和当前用户信息，返回包含分类的响应实体。 |




