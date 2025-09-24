# 基础信息

|      |      |
|------|------|
| 名称 | TagService |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/TagService.java |
| 包名 | com.sopromadze.blogapi.service |
| 依赖项 | ['com.sopromadze.blogapi.model.Tag', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.security.UserPrincipal'] |
| 概述说明 | TagService接口提供分页获取标签、查询单个标签、添加、更新和删除标签功能，均支持用户权限验证。 |

# 说明

该接口定义了标签管理服务的核心功能，包括分页获取所有标签、根据ID查询单个标签、添加新标签（需当前用户权限）、更新指定ID的标签（需当前用户权限）以及删除指定ID的标签（需当前用户权限）。所有操作均围绕Tag实体展开，涉及用户权限校验和基础CRUD操作。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| TagService | interface | TagService接口提供标签管理功能，包括分页查询、获取、添加、更新和删除标签操作，部分方法需验证用户权限。 |



## 类 TagService

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | interface |
| 名称 | TagService |
| 说明 | TagService接口提供标签管理功能，包括分页查询、获取、添加、更新和删除标签操作，部分方法需验证用户权限。 |


### UML类图

```mermaid
classDiagram
    class Tag {
        // 标签实体类
    }

    class UserPrincipal {
        // 用户凭证类
    }

    class PagedResponse~T~ {
        // 分页响应泛型类
    }

    class ApiResponse {
        // API通用响应类
    }

    class TagService {
        <<Interface>>
        +PagedResponse~Tag~ getAllTags(int page, int size)
        +Tag getTag(Long id)
        +Tag addTag(Tag tag, UserPrincipal currentUser)
        +Tag updateTag(Long id, Tag newTag, UserPrincipal currentUser)
        +ApiResponse deleteTag(Long id, UserPrincipal currentUser)
    }

    TagService --> Tag : 操作
    TagService --> UserPrincipal : 校验权限
    TagService --> PagedResponse : 返回分页结果
    TagService --> ApiResponse : 返回操作结果
```

该类图展示了TagService接口的核心结构及其关联关系。TagService定义了标签管理的CRUD操作接口，通过泛型PagedResponse实现分页查询，所有方法均涉及Tag实体操作。接口依赖UserPrincipal进行权限校验，返回结果分为单对象(Tag)、分页集合(PagedResponse)和操作状态(ApiResponse)三种类型，体现了清晰的职责分离和类型安全的设计。


### 内部方法调用关系图

```mermaid
graph TD
    A["接口TagService"]
    B["方法: PagedResponse<Tag> getAllTags(int page, int size)"]
    C["方法: Tag getTag(Long id)"]
    D["方法: Tag addTag(Tag tag, UserPrincipal currentUser)"]
    E["方法: Tag updateTag(Long id, Tag newTag, UserPrincipal currentUser)"]
    F["方法: ApiResponse deleteTag(Long id, UserPrincipal currentUser)"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
```

该流程图展示了TagService接口的5个核心方法。接口定义了分页获取标签、按ID查询标签、添加标签（需用户权限）、更新标签（需用户权限）和删除标签（需用户权限）等操作。所有方法均与标签管理相关，其中3个方法需要UserPrincipal参数进行权限验证，体现了业务逻辑中的安全控制需求。箭头表示接口与方法间的从属关系，结构清晰展示了API的功能边界。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| updateTag | Tag | 更新标签方法：根据ID和用户权限修改标签信息。 |
| getAllTags | PagedResponse<Tag> | 获取分页标签列表，参数为页码和每页数量，返回指定页的标签数据。 |
| getTag | Tag | 根据ID获取标签对象的方法。 |
| addTag | Tag | 添加标签方法，需传入标签对象和当前用户，返回添加后的标签。 |
| deleteTag | ApiResponse | 删除标签接口：根据ID和当前用户权限删除指定标签。 |




