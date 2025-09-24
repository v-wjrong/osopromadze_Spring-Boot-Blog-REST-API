# 基础信息

|      |      |
|------|------|
| 名称 | PhotoServiceImpl |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/impl/PhotoServiceImpl.java |
| 包名 | com.sopromadze.blogapi.service.impl |
| 依赖项 | ['com.sopromadze.blogapi.exception.ResourceNotFoundException', 'com.sopromadze.blogapi.exception.UnauthorizedException', 'com.sopromadze.blogapi.model.Album', 'com.sopromadze.blogapi.model.Photo', 'com.sopromadze.blogapi.model.role.RoleName', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.payload.PhotoRequest', 'com.sopromadze.blogapi.payload.PhotoResponse', 'com.sopromadze.blogapi.repository.AlbumRepository', 'com.sopromadze.blogapi.repository.PhotoRepository', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.PhotoService', 'com.sopromadze.blogapi.utils.AppConstants', 'com.sopromadze.blogapi.utils.AppUtils', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.data.domain.Page', 'org.springframework.data.domain.PageRequest', 'org.springframework.data.domain.Pageable', 'org.springframework.data.domain.Sort', 'org.springframework.security.core.authority.SimpleGrantedAuthority', 'org.springframework.stereotype.Service', 'java.util.ArrayList', 'java.util.Collections', 'java.util.List', 'com.sopromadze.blogapi.utils.AppConstants.ALBUM', 'com.sopromadze.blogapi.utils.AppConstants.CREATED_AT', 'com.sopromadze.blogapi.utils.AppConstants.ID', 'com.sopromadze.blogapi.utils.AppConstants.PHOTO'] |
| 概述说明 | PhotoServiceImpl实现了PhotoService接口，提供照片的分页查询、获取、更新、添加和删除功能，支持按相册筛选，并检查用户权限。 |

# 说明

PhotoServiceImpl是一个实现PhotoService接口的Spring服务类，提供照片管理功能。它通过注入PhotoRepository和AlbumRepository进行数据操作。主要功能包括分页获取所有照片、根据ID获取单张照片、更新照片信息、添加新照片、删除照片以及按相册ID分页获取照片。所有操作都包含权限验证，只有照片所属用户或管理员才能修改或删除照片。分页查询结果以PagedResponse封装，包含照片ID、标题、URL、缩略图URL和所属相册ID等信息。异常处理包括资源未找到和未授权访问情况。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| PhotoServiceImpl | class | PhotoService实现类，提供照片的分页查询、获取、更新、添加和删除功能，支持按相册筛选，包含权限校验。 |



## 类 PhotoServiceImpl

|      |      |
|------|------|
| 访问范围 | @Service;public |
| 类型 | class |
| 名称 | PhotoServiceImpl |
| 说明 | PhotoService实现类，提供照片的分页查询、获取、更新、添加和删除功能，支持按相册筛选，包含权限校验。 |


### UML类图

```mermaid
classDiagram
    class PhotoServiceImpl {
        -PhotoRepository photoRepository
        -AlbumRepository albumRepository
        +PagedResponse~PhotoResponse~ getAllPhotos(int page, int size)
        +PhotoResponse getPhoto(Long id)
        +PhotoResponse updatePhoto(Long id, PhotoRequest photoRequest, UserPrincipal currentUser)
        +PhotoResponse addPhoto(PhotoRequest photoRequest, UserPrincipal currentUser)
        +ApiResponse deletePhoto(Long id, UserPrincipal currentUser)
        +PagedResponse~PhotoResponse~ getAllPhotosByAlbum(Long albumId, int page, int size)
    }
    <<Interface>> PhotoService {
        <<Interface>>
        +PagedResponse~PhotoResponse~ getAllPhotos(int page, int size)
        +PhotoResponse getPhoto(Long id)
        +PhotoResponse updatePhoto(Long id, PhotoRequest photoRequest, UserPrincipal currentUser)
        +PhotoResponse addPhoto(PhotoRequest photoRequest, UserPrincipal currentUser)
        +ApiResponse deletePhoto(Long id, UserPrincipal currentUser)
        +PagedResponse~PhotoResponse~ getAllPhotosByAlbum(Long albumId, int page, int size)
    }
    class PhotoRepository {
        <<Repository>>
        +Page~Photo~ findAll(Pageable pageable)
        +Optional~Photo~ findById(Long id)
        +Photo save(Photo photo)
        +void deleteById(Long id)
        +Page~Photo~ findByAlbumId(Long albumId, Pageable pageable)
    }
    class AlbumRepository {
        <<Repository>>
        +Optional~Album~ findById(Long id)
    }
    class Photo {
        +Long id
        +String title
        +String url
        +String thumbnailUrl
        +Album album
    }
    class Album {
        +Long id
        +User user
    }
    class User {
        +Long id
    }
    class UserPrincipal {
        +Long id
        +Set~GrantedAuthority~ authorities
    }
    class PhotoRequest {
        +String title
        +String url
        +String thumbnailUrl
        +Long albumId
    }
    class PhotoResponse {
        +Long id
        +String title
        +String url
        +String thumbnailUrl
        +Long albumId
    }
    class PagedResponse~T~ {
        +List~T~ content
        +int page
        +int size
        +long totalElements
        +int totalPages
        +boolean last
    }
    class ApiResponse {
        +Boolean success
        +String message
    }

    PhotoServiceImpl --> PhotoRepository : 依赖
    PhotoServiceImpl --> AlbumRepository : 依赖
    PhotoServiceImpl ..|> PhotoService : 实现
    PhotoRepository --> Photo : 操作
    AlbumRepository --> Album : 操作
    Photo --> Album : 关联
    Album --> User : 关联
    PhotoServiceImpl --> PhotoRequest : 使用
    PhotoServiceImpl --> PhotoResponse : 返回
    PhotoServiceImpl --> PagedResponse~PhotoResponse~ : 返回
    PhotoServiceImpl --> ApiResponse : 返回
    PhotoServiceImpl --> UserPrincipal : 使用
```

这段代码展示了一个照片服务实现类(PhotoServiceImpl)及其相关组件。PhotoServiceImpl实现了PhotoService接口，提供了照片的增删改查和分页查询功能。它依赖于PhotoRepository和AlbumRepository进行数据访问，操作Photo和Album实体类。类图中清晰地展示了各组件之间的关系，包括服务实现与接口的继承关系、与仓库的依赖关系，以及与数据传输对象(如PhotoRequest、PhotoResponse)的交互关系。整体架构遵循了分层设计原则，服务层通过仓库层访问数据，并返回封装好的响应对象。


### 内部方法调用关系图

```mermaid
graph TD
    A["PhotoServiceImpl类"]
    B["依赖注入: PhotoRepository"]
    C["依赖注入: AlbumRepository"]
    D["方法: getAllPhotos(int page, int size)"]
    E["方法: getPhoto(Long id)"]
    F["方法: updatePhoto(Long id, PhotoRequest, UserPrincipal)"]
    G["方法: addPhoto(PhotoRequest, UserPrincipal)"]
    H["方法: deletePhoto(Long id, UserPrincipal)"]
    I["方法: getAllPhotosByAlbum(Long albumId, int page, int size)"]
    J["子流程: validatePageNumberAndSize"]
    K["子流程: PageRequest.of"]
    L["子流程: photoRepository.findAll"]
    M["子流程: 构建PhotoResponse列表"]
    N["子流程: 检查空结果"]
    O["子流程: photoRepository.findById"]
    P["子流程: 权限检查"]
    Q["子流程: photoRepository.save"]
    R["子流程: photoRepository.deleteById"]
    S["子流程: photoRepository.findByAlbumId"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    D --> J
    D --> K
    D --> L
    D --> M
    D --> N
    E --> O
    F --> O
    F --> P
    F --> Q
    G --> P
    G --> Q
    H --> O
    H --> P
    H --> R
    I --> J
    I --> K
    I --> S
    I --> M
```

这段流程图展示了PhotoServiceImpl类的完整结构，包含6个主要方法和12个子流程。类通过@Autowired注入PhotoRepository和AlbumRepository两个依赖项，核心方法涉及照片的CRUD操作和分页查询。每个方法内部包含数据验证、权限检查、数据库操作等子流程，其中updatePhoto/addPhoto/deletePhoto方法包含严格的用户权限验证逻辑。分页查询方法(getAllPhotos/getAllPhotosByAlbum)遵循统一的分页参数验证和响应格式构建流程。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| photoRepository | PhotoRepository | 使用@Autowired自动注入PhotoRepository实例。 |
| albumRepository | AlbumRepository | 自动注入专辑仓库实例。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getAllPhotos | PagedResponse<PhotoResponse> | 分页获取照片列表，验证参数后按创建时间降序查询，转换为响应对象并返回分页结果。 |
| getPhoto | PhotoResponse | 该方法通过ID从照片库获取照片，若不存在则抛出异常，返回包含照片ID、标题、URL、缩略图URL和相册ID的响应对象。 |
| updatePhoto | PhotoResponse | 更新照片信息方法：检查用户权限，验证相册和照片存在，更新照片标题、缩略图和所属相册，返回更新后的照片信息或权限不足错误。 |
| addPhoto | PhotoResponse | 方法addPhoto接收相册ID和用户信息，验证权限后保存照片数据，成功返回照片信息，无权限则抛出异常。 |
| deletePhoto | ApiResponse | 删除照片方法：检查用户权限，管理员或相册所有者可删除，否则抛出未授权异常。成功返回删除成功信息。 |
| getAllPhotosByAlbum | PagedResponse<PhotoResponse> | 该方法根据相册ID分页查询照片，返回包含照片列表及分页信息的响应对象。先验证分页参数，再按创建时间降序查询，最后封装响应数据。 |




