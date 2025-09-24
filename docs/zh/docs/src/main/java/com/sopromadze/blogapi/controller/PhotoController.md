# 基础信息

|      |      |
|------|------|
| 名称 | PhotoController |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/controller/PhotoController.java |
| 包名 | com.sopromadze.blogapi.controller |
| 依赖项 | ['com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.payload.PhotoRequest', 'com.sopromadze.blogapi.payload.PhotoResponse', 'com.sopromadze.blogapi.security.CurrentUser', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.PhotoService', 'com.sopromadze.blogapi.utils.AppConstants', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.http.HttpStatus', 'org.springframework.http.ResponseEntity', 'org.springframework.security.access.prepost.PreAuthorize', 'org.springframework.web.bind.annotation.DeleteMapping', 'org.springframework.web.bind.annotation.GetMapping', 'org.springframework.web.bind.annotation.PathVariable', 'org.springframework.web.bind.annotation.PostMapping', 'org.springframework.web.bind.annotation.PutMapping', 'org.springframework.web.bind.annotation.RequestBody', 'org.springframework.web.bind.annotation.RequestMapping', 'org.springframework.web.bind.annotation.RequestParam', 'org.springframework.web.bind.annotation.RestController', 'javax.validation.Valid'] |
| 概述说明 | PhotoController提供照片API：分页获取、添加（需用户权限）、获取单张、更新（需用户或管理员权限）、删除（需用户或管理员权限）。 |

# 说明

这是一个名为PhotoController的REST控制器类，负责处理照片相关的HTTP请求。它提供了五个主要功能：获取分页照片列表（支持自定义页码和每页大小）、添加新照片（需要用户角色权限）、根据ID获取单个照片详情、更新照片信息（需要用户或管理员权限）以及删除照片（需要用户或管理员权限）。所有操作都通过PhotoService处理业务逻辑，并返回统一格式的响应。添加、更新和删除操作需要验证当前用户权限，部分操作需要验证请求体数据的有效性。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| PhotoController | class | PhotoController提供照片的增删改查接口，支持分页查询，用户需认证，管理员可修改删除。 |



## 类 PhotoController

|      |      |
|------|------|
| 访问范围 | @RestController;@RequestMapping("/api/photos");public |
| 类型 | class |
| 名称 | PhotoController |
| 说明 | PhotoController提供照片的增删改查接口，支持分页查询，用户需认证，管理员可修改删除。 |


### UML类图

```mermaid
classDiagram
    class PhotoController {
        -PhotoService photoService
        +getAllPhotos(Integer page, Integer size) PagedResponse~PhotoResponse~
        +addPhoto(@Valid PhotoRequest photoRequest, @CurrentUser UserPrincipal currentUser) ResponseEntity~PhotoResponse~
        +getPhoto(Long id) ResponseEntity~PhotoResponse~
        +updatePhoto(Long id, @Valid PhotoRequest photoRequest, @CurrentUser UserPrincipal currentUser) ResponseEntity~PhotoResponse~
        +deletePhoto(Long id, @CurrentUser UserPrincipal currentUser) ResponseEntity~ApiResponse~
    }

    class PhotoService {
        <<Interface>>
        +getAllPhotos(Integer page, Integer size) PagedResponse~PhotoResponse~
        +addPhoto(PhotoRequest photoRequest, UserPrincipal currentUser) PhotoResponse
        +getPhoto(Long id) PhotoResponse
        +updatePhoto(Long id, PhotoRequest photoRequest, UserPrincipal currentUser) PhotoResponse
        +deletePhoto(Long id, UserPrincipal currentUser) ApiResponse
    }

    class PhotoRequest {
        // 照片请求数据模型
    }

    class PhotoResponse {
        // 照片响应数据模型
    }

    class PagedResponse~T~ {
        // 分页响应泛型类
    }

    class UserPrincipal {
        // 当前用户信息
    }

    class ApiResponse {
        // API通用响应
    }

    PhotoController --> PhotoService : 依赖
    PhotoController --> PhotoRequest : 依赖
    PhotoController --> PhotoResponse : 依赖
    PhotoController --> PagedResponse~PhotoResponse~ : 依赖
    PhotoController --> UserPrincipal : 依赖
    PhotoController --> ApiResponse : 依赖
```

该代码是一个Spring Boot的REST控制器，用于处理照片相关的HTTP请求。PhotoController依赖于PhotoService接口来实现业务逻辑，并使用了多种DTO类（如PhotoRequest、PhotoResponse）进行数据传输。控制器提供了获取所有照片（分页）、添加照片、获取单个照片、更新照片和删除照片的端点，部分操作需要用户认证。类图清晰地展示了这些类之间的关系和依赖。


### 内部方法调用关系图

```mermaid
graph TD
    A["PhotoController类"]
    B["依赖注入: @Autowired PhotoService"]
    C["GET /api/photos: getAllPhotos"]
    D["POST /api/photos: addPhoto"]
    E["GET /api/photos/{id}: getPhoto"]
    F["PUT /api/photos/{id}: updatePhoto"]
    G["DELETE /api/photos/{id}: deletePhoto"]
    H["调用photoService.getAllPhotos"]
    I["调用photoService.addPhoto"]
    J["调用photoService.getPhoto"]
    K["调用photoService.updatePhoto"]
    L["调用photoService.deletePhoto"]
    M["返回ResponseEntity"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    C --> H --> M
    D --> I --> M
    E --> J --> M
    F --> K --> M
    G --> L --> M
```

这段代码是一个Spring Boot的REST控制器，用于管理照片资源。它提供了获取所有照片、添加照片、获取单个照片、更新照片和删除照片的功能。每个端点都对应不同的HTTP方法，并通过PhotoService处理业务逻辑，最后返回统一格式的响应。其中添加、更新和删除操作需要用户认证，并支持分页查询和参数验证。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| photoService | PhotoService | 自动注入PhotoService实例。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getAllPhotos | PagedResponse<PhotoResponse> | 获取所有照片的分页响应，默认页码和大小由常量定义。 |
| updatePhoto | ResponseEntity<PhotoResponse> | 这是一个PUT接口，路径包含ID参数，需USER或ADMIN权限。接收PhotoRequest请求体，验证后调用photoService更新照片，返回PhotoResponse和200状态码。 |
| addPhoto | ResponseEntity<PhotoResponse> | 这是一个Spring Boot控制器方法，允许具有USER角色的用户通过POST请求上传照片，返回包含照片信息的响应和200状态码。 |
| getPhoto | ResponseEntity<PhotoResponse> | 这是一个Spring MVC的GET请求处理方法，通过ID获取照片信息并返回200状态码的响应。 |
| deletePhoto | ResponseEntity<ApiResponse> | 删除照片的API接口，需USER或ADMIN权限，接收照片ID和当前用户信息，返回操作结果。 |




