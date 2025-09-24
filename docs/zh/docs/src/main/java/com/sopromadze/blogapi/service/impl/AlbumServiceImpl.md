# 基础信息

|      |      |
|------|------|
| 名称 | AlbumServiceImpl |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/impl/AlbumServiceImpl.java |
| 包名 | com.sopromadze.blogapi.service.impl |
| 依赖项 | ['com.sopromadze.blogapi.exception.BlogapiException', 'com.sopromadze.blogapi.exception.ResourceNotFoundException', 'com.sopromadze.blogapi.model.Album', 'com.sopromadze.blogapi.model.role.RoleName', 'com.sopromadze.blogapi.model.user.User', 'com.sopromadze.blogapi.payload.AlbumResponse', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.payload.request.AlbumRequest', 'com.sopromadze.blogapi.repository.AlbumRepository', 'com.sopromadze.blogapi.repository.UserRepository', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.AlbumService', 'com.sopromadze.blogapi.utils.AppUtils', 'org.modelmapper.ModelMapper', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.data.domain.Page', 'org.springframework.data.domain.PageRequest', 'org.springframework.data.domain.Pageable', 'org.springframework.data.domain.Sort', 'org.springframework.http.HttpStatus', 'org.springframework.http.ResponseEntity', 'org.springframework.security.core.authority.SimpleGrantedAuthority', 'org.springframework.stereotype.Service', 'java.util.Arrays', 'java.util.Collections', 'java.util.List', 'com.sopromadze.blogapi.utils.AppConstants.ID'] |
| 概述说明 | AlbumServiceImpl实现AlbumService接口，提供相册的增删改查功能，包括分页查询、用户权限校验及异常处理。 |

# 说明

AlbumServiceImpl是一个实现AlbumService接口的服务类，提供相册相关功能。它包含获取所有相册、添加相册、获取单个相册、更新相册、删除相册以及获取用户相册的方法。通过AlbumRepository和UserRepository进行数据操作，使用ModelMapper进行对象映射。权限控制确保只有相册所有者或管理员可执行更新和删除操作。分页查询支持按创建时间降序排序，空结果时返回空列表。异常处理包括资源未找到和权限不足的情况。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| AlbumServiceImpl | class | AlbumServiceImpl实现AlbumService接口，提供相册的增删改查功能，包括分页查询、添加、更新、删除及用户相册查询，使用权限控制和异常处理。 |



## 类 AlbumServiceImpl

|      |      |
|------|------|
| 访问范围 | @Service;public |
| 类型 | class |
| 名称 | AlbumServiceImpl |
| 说明 | AlbumServiceImpl实现AlbumService接口，提供相册的增删改查功能，包括分页查询、添加、更新、删除及用户相册查询，使用权限控制和异常处理。 |


### UML类图

```mermaid
classDiagram
    class AlbumServiceImpl {
        -AlbumRepository albumRepository
        -UserRepository userRepository
        -ModelMapper modelMapper
        +PagedResponse~AlbumResponse~ getAllAlbums(int page, int size)
        +ResponseEntity~Album~ addAlbum(AlbumRequest albumRequest, UserPrincipal currentUser)
        +ResponseEntity~Album~ getAlbum(Long id)
        +ResponseEntity~AlbumResponse~ updateAlbum(Long id, AlbumRequest newAlbum, UserPrincipal currentUser)
        +ResponseEntity~ApiResponse~ deleteAlbum(Long id, UserPrincipal currentUser)
        +PagedResponse~Album~ getUserAlbums(String username, int page, int size)
    }

    class AlbumRepository {
        <<Interface>>
        +findAll(Pageable pageable) Page~Album~
        +findById(Long id) Optional~Album~
        +save(Album entity) Album
        +deleteById(Long id) void
        +findByCreatedBy(Long userId, Pageable pageable) Page~Album~
    }

    class UserRepository {
        <<Interface>>
        +getUser(UserPrincipal principal) User
        +getUserByName(String username) User
    }

    class ModelMapper {
        +map(Object source, Class~R~ destinationType) R
    }

    class Album {
        // 省略属性和方法
    }

    class User {
        // 省略属性和方法
    }

    class AlbumRequest {
        // 省略属性和方法
    }

    class AlbumResponse {
        // 省略属性和方法
    }

    class PagedResponse~T~ {
        // 省略属性和方法
    }

    class UserPrincipal {
        // 省略属性和方法
    }

    class ApiResponse {
        // 省略属性和方法
    }

    AlbumServiceImpl --> AlbumRepository : 依赖
    AlbumServiceImpl --> UserRepository : 依赖
    AlbumServiceImpl --> ModelMapper : 依赖
    AlbumServiceImpl --> Album : 依赖
    AlbumServiceImpl --> User : 依赖
    AlbumServiceImpl --> AlbumRequest : 依赖
    AlbumServiceImpl --> AlbumResponse : 依赖
    AlbumServiceImpl --> PagedResponse : 依赖
    AlbumServiceImpl --> UserPrincipal : 依赖
    AlbumServiceImpl --> ApiResponse : 依赖
```

这段代码展示了一个相册服务实现类`AlbumServiceImpl`，它实现了`AlbumService`接口，提供了相册的增删改查功能。该类通过`AlbumRepository`和`UserRepository`与数据库交互，使用`ModelMapper`进行对象映射转换。主要功能包括获取所有相册、添加相册、获取单个相册、更新相册、删除相册以及获取用户相册列表。类图中清晰地展示了`AlbumServiceImpl`与其他类之间的依赖关系，包括数据访问层接口、模型类和工具类。


### 内部方法调用关系图

```mermaid
graph TD
    A["类AlbumServiceImpl"]
    B["常量: CREATED_AT, ALBUM_STR, YOU_DON_T_HAVE_PERMISSION..."]
    C["依赖注入: AlbumRepository, UserRepository, ModelMapper"]
    D["方法: getAllAlbums(int page, int size)"]
    E["方法: addAlbum(AlbumRequest albumRequest, UserPrincipal currentUser)"]
    F["方法: getAlbum(Long id)"]
    G["方法: updateAlbum(Long id, AlbumRequest newAlbum, UserPrincipal currentUser)"]
    H["方法: deleteAlbum(Long id, UserPrincipal currentUser)"]
    I["方法: getUserAlbums(String username, int page, int size)"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I

    D --> D1["验证分页参数"]
    D --> D2["创建分页请求"]
    D --> D3["查询专辑分页数据"]
    D --> D4["处理空结果"]
    D --> D5["映射响应对象"]

    E --> E1["获取用户实体"]
    E --> E2["创建新专辑"]
    E --> E3["映射请求数据"]
    E --> E4["保存专辑"]
    E --> E5["返回创建响应"]

    G --> G1["检查权限"]
    G --> G2["更新专辑属性"]
    G --> G3["保存更新"]
    G --> G4["映射响应对象"]
    G --> G5["返回未授权异常"]

    H --> H1["检查权限"]
    H --> H2["删除专辑"]
    H --> H3["返回成功响应"]
    H --> H4["返回未授权异常"]
```

该流程图展示了AlbumServiceImpl类的核心结构和主要方法调用关系。类包含5个核心业务方法：分页查询所有专辑、添加专辑、获取单个专辑、更新专辑和删除专辑，以及按用户查询专辑。每个方法都清晰展示了内部处理步骤，特别是权限验证、数据转换和异常处理等关键流程。方法间通过箭头表示调用顺序，体现了从参数验证到数据库操作再到响应构建的完整处理链。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| userRepository | UserRepository | 自动注入UserRepository实例。 |
| albumRepository | AlbumRepository | 自动注入AlbumRepository实例。 |
| CREATED_AT = "createdAt" | String | 定义常量字符串CREATED_AT，值为"createdAt"。 |
| ALBUM_STR = "Album" | String | 定义私有静态常量ALBUM_STR，值为"Album"。 |
| YOU_DON_T_HAVE_PERMISSION_TO_MAKE_THIS_OPERATION = "You don't have permission to make this operation" | String | 用户无权限执行此操作 |
| modelMapper | ModelMapper | 使用@Autowired自动注入ModelMapper对象，用于模型转换。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| addAlbum | ResponseEntity<Album> | 该方法用于添加相册，接收相册请求和当前用户信息，映射请求数据到相册对象，设置用户并保存，最后返回创建成功的响应。 |
| getAllAlbums | PagedResponse<AlbumResponse> | 该方法分页查询所有相册，验证参数后按创建时间降序分页获取数据。若无结果返回空列表，否则映射为响应对象并返回分页信息。 |
| getAlbum | ResponseEntity<Album> | 这是一个Java方法，通过ID从数据库获取相册信息，若不存在则抛出异常，成功则返回相册对象和HTTP状态码200。 |
| updateAlbum | ResponseEntity<AlbumResponse> | 更新相册信息的方法，检查用户权限后修改标题并返回更新结果，无权限则抛出异常。 |
| deleteAlbum | ResponseEntity<ApiResponse> | 删除相册的API方法，检查用户权限后执行删除操作，成功返回确认信息，无权限则抛出异常。 |
| getUserAlbums | PagedResponse<Album> | 该方法根据用户名分页查询用户相册，返回包含相册列表、页码、页大小、总条数、总页数和是否末页的分页响应。若无数据返回空列表。 |




