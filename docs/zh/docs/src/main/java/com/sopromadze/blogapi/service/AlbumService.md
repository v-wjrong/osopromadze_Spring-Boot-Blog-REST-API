# 基础信息

|      |      |
|------|------|
| 名称 | AlbumService |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/AlbumService.java |
| 包名 | com.sopromadze.blogapi.service |
| 依赖项 | ['com.sopromadze.blogapi.model.Album', 'com.sopromadze.blogapi.payload.AlbumResponse', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.payload.request.AlbumRequest', 'com.sopromadze.blogapi.security.UserPrincipal', 'org.springframework.http.ResponseEntity'] |
| 概述说明 | AlbumService接口提供专辑管理功能，包括分页查询所有专辑、添加、获取、更新、删除专辑，以及分页查询用户专辑。 |

# 说明

AlbumService接口定义了专辑管理功能，包含分页获取所有专辑、添加专辑、获取单个专辑、更新专辑、删除专辑及获取用户专辑列表等方法。所有操作均支持用户权限验证，返回统一响应格式，涉及分页查询时使用PagedResponse封装结果。关键参数包括页码、每页数量、专辑ID、用户信息及请求数据模型。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| AlbumService | interface | AlbumService接口提供专辑管理功能，包括分页查询所有专辑、添加、获取、更新、删除专辑及用户专辑分页查询。 |



## 类 AlbumService

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | interface |
| 名称 | AlbumService |
| 说明 | AlbumService接口提供专辑管理功能，包括分页查询所有专辑、添加、获取、更新、删除专辑及用户专辑分页查询。 |


### UML类图

```mermaid
classDiagram
    class AlbumService {
        <<Interface>>
        +PagedResponse~AlbumResponse~ getAllAlbums(int page, int size)
        +ResponseEntity~Album~ addAlbum(AlbumRequest albumRequest, UserPrincipal currentUser)
        +ResponseEntity~Album~ getAlbum(Long id)
        +ResponseEntity~AlbumResponse~ updateAlbum(Long id, AlbumRequest newAlbum, UserPrincipal currentUser)
        +ResponseEntity~ApiResponse~ deleteAlbum(Long id, UserPrincipal currentUser)
        +PagedResponse~Album~ getUserAlbums(String username, int page, int size)
    }

    class PagedResponse~T~ {
        <<GenericType>>
    }
    class ResponseEntity~T~ {
        <<GenericType>>
    }
    class Album {
    }
    class AlbumResponse {
    }
    class AlbumRequest {
    }
    class UserPrincipal {
    }
    class ApiResponse {
    }

    AlbumService --> PagedResponse : 使用泛型返回分页结果
    AlbumService --> ResponseEntity : 使用泛型封装响应实体
    AlbumService --> Album : 操作专辑实体
    AlbumService --> AlbumResponse : 返回专辑响应DTO
    AlbumService --> AlbumRequest : 接收专辑请求DTO
    AlbumService --> UserPrincipal : 依赖当前用户上下文
    AlbumService --> ApiResponse : 返回通用API响应
```

该类图展示了`AlbumService`接口及其关联的泛型和数据传输对象。接口定义了专辑的增删改查、分页查询等方法，使用`PagedResponse`和`ResponseEntity`泛型类处理分页和响应封装，依赖`Album`、`AlbumRequest`等实体类进行数据传递，并通过`UserPrincipal`获取当前用户上下文。所有方法均返回标准化的响应结构，体现了清晰的业务边界和分层设计。


### 内部方法调用关系图

```mermaid
graph TD
    A["接口AlbumService"]
    B["方法: PagedResponse<AlbumResponse> getAllAlbums(int page, int size)"]
    C["方法: ResponseEntity<Album> addAlbum(AlbumRequest albumRequest, UserPrincipal currentUser)"]
    D["方法: ResponseEntity<Album> getAlbum(Long id)"]
    E["方法: ResponseEntity<AlbumResponse> updateAlbum(Long id, AlbumRequest newAlbum, UserPrincipal currentUser)"]
    F["方法: ResponseEntity<ApiResponse> deleteAlbum(Long id, UserPrincipal currentUser)"]
    G["方法: PagedResponse<Album> getUserAlbums(String username, int page, int size)"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
```

该流程图展示了AlbumService接口的完整方法结构。接口定义了6个核心方法：getAllAlbums用于分页获取所有相册，addAlbum用于添加相册，getAlbum根据ID获取单个相册，updateAlbum更新相册信息，deleteAlbum删除相册，getUserAlbums获取指定用户的分页相册列表。所有方法均明确标注了返回类型和参数类型，体现了相册管理系统的核心CRUD操作和分页查询功能。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| deleteAlbum | ResponseEntity<ApiResponse> | 删除指定ID的专辑，需当前用户验证，返回操作结果。 |
| addAlbum | ResponseEntity<Album> | 添加专辑接口，接收专辑请求和当前用户，返回专辑响应实体。 |
| updateAlbum | ResponseEntity<AlbumResponse> | 更新相册接口：根据ID、新相册数据和当前用户信息，返回更新后的相册响应实体。 |
| getAllAlbums | PagedResponse<AlbumResponse> | 分页获取所有专辑信息，参数为页码和每页数量，返回分页响应对象包含专辑数据。 |
| getAlbum | ResponseEntity<Album> | 获取指定ID的专辑信息，返回包含专辑的响应实体。 |
| getUserAlbums | PagedResponse<Album> | 获取用户相册列表的分页接口，参数包括用户名、页码和每页数量，返回相册的分页结果。 |




