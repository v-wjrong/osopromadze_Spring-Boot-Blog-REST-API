# 基础信息

|      |      |
|------|------|
| 名称 | AlbumController |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/controller/AlbumController.java |
| 包名 | com.sopromadze.blogapi.controller |
| 依赖项 | ['com.sopromadze.blogapi.exception.ResponseEntityErrorException', 'com.sopromadze.blogapi.model.Album', 'com.sopromadze.blogapi.payload.AlbumResponse', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.payload.PhotoResponse', 'com.sopromadze.blogapi.payload.request.AlbumRequest', 'com.sopromadze.blogapi.security.CurrentUser', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.AlbumService', 'com.sopromadze.blogapi.service.PhotoService', 'com.sopromadze.blogapi.utils.AppConstants', 'com.sopromadze.blogapi.utils.AppUtils', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.http.HttpStatus', 'org.springframework.http.ResponseEntity', 'org.springframework.security.access.prepost.PreAuthorize', 'org.springframework.web.bind.annotation.DeleteMapping', 'org.springframework.web.bind.annotation.ExceptionHandler', 'org.springframework.web.bind.annotation.GetMapping', 'org.springframework.web.bind.annotation.PathVariable', 'org.springframework.web.bind.annotation.PostMapping', 'org.springframework.web.bind.annotation.PutMapping', 'org.springframework.web.bind.annotation.RequestBody', 'org.springframework.web.bind.annotation.RequestMapping', 'org.springframework.web.bind.annotation.RequestParam', 'org.springframework.web.bind.annotation.RestController', 'javax.validation.Valid'] |
| 概述说明 | AlbumController处理相册相关API，包括获取、添加、更新、删除相册及获取相册照片，支持分页和权限控制。 |

# 说明

该代码定义了一个名为AlbumController的REST控制器，处理与相册相关的HTTP请求。它包含获取所有相册（分页）、添加相册（需用户权限）、获取单个相册、更新相册（需用户或管理员权限）、删除相册（需用户或管理员权限）以及获取相册内照片（分页）等功能。所有端点均以/api/albums为基础路径，并统一处理ResponseEntityErrorException异常。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| AlbumController | class | AlbumController处理相册相关API，包括获取、添加、更新、删除相册及获取相册照片，支持分页和用户权限控制。 |



## 类 AlbumController

|      |      |
|------|------|
| 访问范围 | @RestController;@RequestMapping("/api/albums");public |
| 类型 | class |
| 名称 | AlbumController |
| 说明 | AlbumController处理相册相关API，包括获取、添加、更新、删除相册及获取相册照片，支持分页和用户权限控制。 |


### UML类图

```mermaid
classDiagram
    class AlbumController {
        -AlbumService albumService
        -PhotoService photoService
        +handleExceptions(ResponseEntityErrorException exception) ResponseEntity~ApiResponse~
        +getAllAlbums(Integer page, Integer size) PagedResponse~AlbumResponse~
        +addAlbum(AlbumRequest albumRequest, UserPrincipal currentUser) ResponseEntity~Album~
        +getAlbum(Long id) ResponseEntity~Album~
        +updateAlbum(Long id, AlbumRequest newAlbum, UserPrincipal currentUser) ResponseEntity~AlbumResponse~
        +deleteAlbum(Long id, UserPrincipal currentUser) ResponseEntity~ApiResponse~
        +getAllPhotosByAlbum(Long id, Integer page, Integer size) ResponseEntity~PagedResponse~PhotoResponse~~
    }

    class AlbumService {
        <<Interface>>
        +getAllAlbums(Integer page, Integer size) PagedResponse~AlbumResponse~
        +addAlbum(AlbumRequest albumRequest, UserPrincipal currentUser) ResponseEntity~Album~
        +getAlbum(Long id) ResponseEntity~Album~
        +updateAlbum(Long id, AlbumRequest newAlbum, UserPrincipal currentUser) ResponseEntity~AlbumResponse~
        +deleteAlbum(Long id, UserPrincipal currentUser) ResponseEntity~ApiResponse~
    }

    class PhotoService {
        <<Interface>>
        +getAllPhotosByAlbum(Long id, Integer page, Integer size) PagedResponse~PhotoResponse~
    }

    AlbumController --> AlbumService : 依赖
    AlbumController --> PhotoService : 依赖
```

这段代码展示了一个Spring Boot的REST控制器AlbumController，它处理与相册相关的HTTP请求。该类依赖AlbumService和PhotoService两个接口来实现业务逻辑，包含获取所有相册、添加相册、获取单个相册、更新相册、删除相册以及获取相册照片等功能。所有方法都返回ResponseEntity或PagedResponse，并支持分页查询。部分方法还通过@PreAuthorize实现了基于角色的权限控制。


### 内部方法调用关系图

```mermaid
graph TD
    A["类AlbumController"]
    B["依赖注入: AlbumService albumService"]
    C["依赖注入: PhotoService photoService"]
    D["异常处理: handleExceptions(ResponseEntityErrorException)"]
    E["GET /api/albums: getAllAlbums(page, size)"]
    F["POST /api/albums: addAlbum(AlbumRequest, UserPrincipal)"]
    G["GET /api/albums/{id}: getAlbum(id)"]
    H["PUT /api/albums/{id}: updateAlbum(id, AlbumRequest, UserPrincipal)"]
    I["DELETE /api/albums/{id}: deleteAlbum(id, UserPrincipal)"]
    J["GET /api/albums/{id}/photos: getAllPhotosByAlbum(id, page, size)"]
    K["调用: AppUtils.validatePageNumberAndSize"]
    L["返回: albumService.getAllAlbums"]
    M["返回: albumService.addAlbum"]
    N["返回: albumService.getAlbum"]
    O["返回: albumService.updateAlbum"]
    P["返回: albumService.deleteAlbum"]
    Q["返回: photoService.getAllPhotosByAlbum"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    A --> J
    E --> K
    E --> L
    F --> M
    G --> N
    H --> O
    I --> P
    J --> Q
```

这段代码是一个Spring Boot的REST控制器，用于管理相册(Album)和照片(Photo)的相关操作。控制器提供了获取所有相册、添加相册、获取单个相册、更新相册、删除相册以及获取相册中所有照片的功能。其中部分操作需要用户认证，通过@PreAuthorize注解实现权限控制。异常处理通过@ExceptionHandler统一处理ResponseEntityErrorException异常。控制器通过依赖注入使用AlbumService和PhotoService来完成具体业务逻辑。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| photoService | PhotoService | 使用@Autowired自动注入PhotoService实例。 |
| albumService | AlbumService | 自动注入AlbumService实例。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| handleExceptions | ResponseEntity<ApiResponse> | 处理ResponseEntityErrorException异常，直接返回其包含的ApiResponse响应实体。 |
| addAlbum | ResponseEntity<Album> | 这是一个Spring Boot的POST接口，需要USER角色权限，接收有效的AlbumRequest请求体和当前用户信息，调用albumService添加相册并返回响应实体。 |
| getAllAlbums | PagedResponse<AlbumResponse> | 获取所有相册的分页数据，支持自定义页码和每页大小，默认使用预设值，返回分页响应结果。 |
| getAlbum | ResponseEntity<Album> | 这是一个Spring Boot的GET接口，通过ID查询相册信息，返回相册对象。 |
| deleteAlbum | ResponseEntity<ApiResponse> | 删除相册的API端点，需USER或ADMIN权限，接收相册ID和当前用户信息，返回操作结果。 |
| getAllPhotosByAlbum | ResponseEntity<PagedResponse<PhotoResponse>> | 获取指定相册的照片分页列表，支持自定义页码和每页数量，默认使用预设值。返回分页响应和HTTP状态码200。 |
| updateAlbum | ResponseEntity<AlbumResponse> | 这是一个Spring Boot的PUT接口，用于更新相册信息。需要USER或ADMIN权限，接收相册ID和新数据，返回更新后的相册信息。 |




