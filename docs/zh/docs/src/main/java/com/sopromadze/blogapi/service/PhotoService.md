# 基础信息

|      |      |
|------|------|
| 名称 | PhotoService |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/PhotoService.java |
| 包名 | com.sopromadze.blogapi.service |
| 依赖项 | ['com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.payload.PhotoRequest', 'com.sopromadze.blogapi.payload.PhotoResponse', 'com.sopromadze.blogapi.security.UserPrincipal'] |
| 概述说明 | PhotoService接口提供照片管理功能，包括分页获取所有照片、获取单张照片、更新照片、添加照片、删除照片及按相册分页获取照片。 |

# 说明

PhotoService接口定义了照片管理功能，包含分页获取所有照片、根据ID获取单张照片、更新照片信息、添加新照片、删除照片以及按相册ID分页获取照片等方法。所有操作均返回统一响应格式，部分方法需验证当前用户权限。接口支持分页查询（page/size参数）和相册筛选（albumId参数），核心数据交互通过PhotoRequest和PhotoResponse对象实现。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| PhotoService | interface | PhotoService接口提供照片管理功能，包括分页获取所有照片、按ID查询、更新、添加、删除照片，以及按相册ID分页获取照片。所有操作均支持用户权限验证。 |



## 类 PhotoService

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | interface |
| 名称 | PhotoService |
| 说明 | PhotoService接口提供照片管理功能，包括分页获取所有照片、按ID查询、更新、添加、删除照片，以及按相册ID分页获取照片。所有操作均支持用户权限验证。 |


### UML类图

```mermaid
classDiagram
    class PhotoService {
        <<Interface>>
        +PagedResponse~PhotoResponse~ getAllPhotos(int page, int size)
        +PhotoResponse getPhoto(Long id)
        +PhotoResponse updatePhoto(Long id, PhotoRequest photoRequest, UserPrincipal currentUser)
        +PhotoResponse addPhoto(PhotoRequest photoRequest, UserPrincipal currentUser)
        +ApiResponse deletePhoto(Long id, UserPrincipal currentUser)
        +PagedResponse~PhotoResponse~ getAllPhotosByAlbum(Long albumId, int page, int size)
    }
```

这段代码定义了一个名为PhotoService的接口，该接口提供了对照片进行增删改查及分页查询的功能。接口包含六个方法，分别用于获取所有照片、获取单个照片、更新照片、添加照片、删除照片以及按相册ID获取照片。所有方法都涉及PhotoResponse或PagedResponse<PhotoResponse>作为返回类型，部分方法需要PhotoRequest和UserPrincipal作为参数。该接口设计用于处理照片相关的业务逻辑，并支持分页查询和用户权限控制。


### 内部方法调用关系图

```mermaid
graph TD
    A["接口PhotoService"]
    B["方法: PagedResponse<PhotoResponse> getAllPhotos(int page, int size)"]
    C["方法: PhotoResponse getPhoto(Long id)"]
    D["方法: PhotoResponse updatePhoto(Long id, PhotoRequest photoRequest, UserPrincipal currentUser)"]
    E["方法: PhotoResponse addPhoto(PhotoRequest photoRequest, UserPrincipal currentUser)"]
    F["方法: ApiResponse deletePhoto(Long id, UserPrincipal currentUser)"]
    G["方法: PagedResponse<PhotoResponse> getAllPhotosByAlbum(Long albumId, int page, int size)"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
```

该流程图展示了PhotoService接口的完整方法结构，包含6个核心方法：getAllPhotos用于分页获取所有照片，getPhoto根据ID获取单个照片，updatePhoto和addPhoto分别处理照片更新和添加，deletePhoto执行删除操作，getAllPhotosByAlbum实现按相册分页查询。所有方法均围绕照片管理功能设计，其中4个方法涉及用户权限校验（通过UserPrincipal参数），体现了接口的完整性和安全性设计。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| updatePhoto | PhotoResponse | 更新照片信息接口，接收ID、请求数据和当前用户，返回更新后的照片响应。 |
| addPhoto | PhotoResponse | 添加照片接口，接收照片请求和当前用户参数，返回照片响应。 |
| getAllPhotos | PagedResponse<PhotoResponse> | 获取分页照片列表，参数为页码和每页数量，返回分页照片响应对象。 |
| deletePhoto | ApiResponse | 删除照片接口：根据ID删除照片，需验证当前用户权限。 |
| getPhoto | PhotoResponse | 获取指定ID的照片信息。 |
| getAllPhotosByAlbum | PagedResponse<PhotoResponse> | 获取相册照片的分页列表，参数为相册ID、页码和每页数量，返回分页照片响应数据。 |




