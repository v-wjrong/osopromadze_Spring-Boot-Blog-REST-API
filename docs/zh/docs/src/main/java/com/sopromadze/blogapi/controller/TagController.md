# 基础信息

|      |      |
|------|------|
| 名称 | TagController |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/controller/TagController.java |
| 包名 | com.sopromadze.blogapi.controller |
| 依赖项 | ['com.sopromadze.blogapi.model.Tag', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.security.CurrentUser', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.TagService', 'com.sopromadze.blogapi.utils.AppConstants', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.http.HttpStatus', 'org.springframework.http.ResponseEntity', 'org.springframework.security.access.prepost.PreAuthorize', 'org.springframework.web.bind.annotation.DeleteMapping', 'org.springframework.web.bind.annotation.GetMapping', 'org.springframework.web.bind.annotation.PathVariable', 'org.springframework.web.bind.annotation.PostMapping', 'org.springframework.web.bind.annotation.PutMapping', 'org.springframework.web.bind.annotation.RequestBody', 'org.springframework.web.bind.annotation.RequestMapping', 'org.springframework.web.bind.annotation.RequestParam', 'org.springframework.web.bind.annotation.RestController', 'javax.validation.Valid'] |
| 概述说明 | TagController提供标签管理API，包括分页查询、新增、获取、更新和删除标签功能，部分操作需用户或管理员权限。 |

# 说明

这是一个基于Spring框架的标签管理控制器类，提供了对标签的增删改查功能。类中包含五个主要方法：获取分页标签列表（支持页码和每页数量参数）、添加新标签（需用户权限）、根据ID获取单个标签、更新标签（需用户或管理员权限）和删除标签（需用户或管理员权限）。所有方法都返回ResponseEntity包装的响应对象，并处理了不同的HTTP状态码。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| TagController | class | TagController处理标签相关API，包括分页获取所有标签、用户添加标签、按ID查询、更新和删除标签，部分操作需用户或管理员权限。 |



## 类 TagController

|      |      |
|------|------|
| 访问范围 | @RestController;@RequestMapping("/api/tags");public |
| 类型 | class |
| 名称 | TagController |
| 说明 | TagController处理标签相关API，包括分页获取所有标签、用户添加标签、按ID查询、更新和删除标签，部分操作需用户或管理员权限。 |


### UML类图

```mermaid
classDiagram
    class TagController {
        -TagService tagService
        +getAllTags(Integer page, Integer size) ResponseEntity~PagedResponse~Tag~~
        +addTag(@Valid Tag tag, @CurrentUser UserPrincipal currentUser) ResponseEntity~Tag~
        +getTag(Long id) ResponseEntity~Tag~
        +updateTag(Long id, @Valid Tag tag, @CurrentUser UserPrincipal currentUser) ResponseEntity~Tag~
        +deleteTag(Long id, @CurrentUser UserPrincipal currentUser) ResponseEntity~ApiResponse~
    }

    class TagService {
        <<Interface>>
        +getAllTags(Integer page, Integer size) PagedResponse~Tag~
        +addTag(Tag tag, UserPrincipal currentUser) Tag
        +getTag(Long id) Tag
        +updateTag(Long id, Tag tag, UserPrincipal currentUser) Tag
        +deleteTag(Long id, UserPrincipal currentUser) ApiResponse
    }

    class PagedResponse~T~ {
        +List~T~ content
        +int page
        +int size
        +long totalElements
        +int totalPages
        +boolean last
    }

    class Tag {
        // 标签实体类
    }

    class UserPrincipal {
        // 用户认证信息类
    }

    class ApiResponse {
        +Boolean success
        +String message
    }

    TagController --> TagService : 依赖
    TagService ..|> Tag : 实现
    PagedResponse~Tag~ --> Tag : 包含
    TagController --> PagedResponse~Tag~ : 返回
    TagController --> ApiResponse : 返回
```

这段代码展示了一个Spring Boot的REST控制器`TagController`，它通过`TagService`接口处理标签的CRUD操作。控制器包含五个主要方法：分页获取所有标签、添加标签（需用户权限）、获取单个标签、更新标签（需用户或管理员权限）和删除标签（需用户或管理员权限）。类图清晰地展示了控制器与服务的依赖关系，以及返回类型`PagedResponse`、`Tag`和`ApiResponse`的结构。权限控制通过`@PreAuthorize`注解实现，参数验证使用`@Valid`注解。


### 内部方法调用关系图

```mermaid
graph TD
    A["TagController类"]
    B["依赖注入: TagService tagService"]
    C["GET方法: getAllTags"]
    D["POST方法: addTag"]
    E["GET方法: getTag"]
    F["PUT方法: updateTag"]
    G["DELETE方法: deleteTag"]
    H["调用: tagService.getAllTags"]
    I["返回: ResponseEntity<PagedResponse<Tag>>"]
    J["调用: tagService.addTag"]
    K["返回: ResponseEntity<Tag>"]
    L["调用: tagService.getTag"]
    M["返回: ResponseEntity<Tag>"]
    N["调用: tagService.updateTag"]
    O["返回: ResponseEntity<Tag>"]
    P["调用: tagService.deleteTag"]
    Q["返回: ResponseEntity<ApiResponse>"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    C --> H --> I
    D --> J --> K
    E --> L --> M
    F --> N --> O
    G --> P --> Q
```

该流程图展示了Spring Boot控制器TagController的核心结构。控制器通过5个REST端点（GET/POST/PUT/DELETE）管理标签数据，每个端点都调用TagService的对应方法并返回封装好的ResponseEntity响应。特别注意的是addTag、updateTag和deleteTag方法添加了基于角色的权限控制（@PreAuthorize），而所有涉及修改的操作都需要当前用户身份验证（@CurrentUser）。流程清晰体现了控制器作为服务层代理的模式，以及标准的HTTP状态码返回机制。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| tagService | TagService | 自动注入TagService实例。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getTag | ResponseEntity<Tag> | 这是一个Spring MVC的GET请求处理方法，通过ID获取标签对象并返回HTTP 200响应。方法路径为"/{id}"，接受路径参数id，调用tagService查询后返回Tag对象。 |
| addTag | ResponseEntity<Tag> | 这是一个Spring Boot的POST接口，需要USER角色权限，接收有效的Tag对象和当前用户信息，调用tagService添加标签后返回创建成功的响应。 |
| updateTag | ResponseEntity<Tag> | 这是一个Spring Boot的PUT接口，用于更新标签。需要USER或ADMIN权限，接收标签ID和标签数据，返回更新后的标签信息。 |
| getAllTags | ResponseEntity<PagedResponse<Tag>> | 获取所有标签的分页列表，支持自定义页码和每页大小，默认使用预设值，返回HTTP状态200。 |
| deleteTag | ResponseEntity<ApiResponse> | 删除标签API，需USER或ADMIN权限，接收ID参数，返回操作结果。 |




