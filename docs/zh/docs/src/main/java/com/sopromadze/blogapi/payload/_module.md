# 基础信息

|      |      |
|------|------|
| 名称 | payload |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload |
| 包名 | docs.src.main.java.com.sopromadze.blogapi.payload |
| 概述说明 | AlbumRequest处理相册请求，含id、title、user、photo字段，确保数据安全。ApiResponse封装API响应，含success、message、status字段。DateAuditPayload记录创建和更新时间。PagedResponse封装分页结果。LoginRequest处理登录数据。UserSummary存储用户基本信息。PhotoResponse表示照片数据。InfoRequest存储地址等信息。UserIdentityAvailability检查用户身份可用性。PhotoRequest处理照片请求。UserProfile表示用户资料。PostResponse和PostRequest处理帖子数据。CommentRequest处理评论。SignUpRequest处理注册。ExceptionResponse封装异常信息。JwtAuthenticationResponse处理JWT响应。UserDateAuditPayload扩展时间审计功能。 |

# 说明

## 概述  
该模块是Spring Boot博客系统的数据传输对象(DTO)层，核心职责是标准化前后端交互数据格式，包括用户认证、内容管理(相册/照片/帖子)和系统响应等场景。接口规范遵循RESTful风格，例如ApiResponse统一封装操作状态与消息，PagedResponse处理分页数据。关键数据结构包含时间审计基类(DateAuditPayload)、用户扩展基类(UserDateAuditPayload)及各类实体DTO（如AlbumRequest/PhotoResponse）。  

外部依赖主要包括Lombok（自动生成方法）、Jackson（JSON序列化）和JSR 303验证注解（如@NotBlank）。例如UserProfile使用@Data简化代码，SignUpRequest通过注解实现字段校验。所有DTO均注重数据安全，如getPhoto返回防御性拷贝，类似不可变集合模式。  

## 主要业务场景  
模块支持三大典型场景：用户认证（如LoginRequest/JwtAuthenticationResponse）、内容管理（如PostRequest/CommentRequest）和系统监控（如ExceptionResponse）。业务流程高度标准化，例如相册管理通过AlbumRequest提交数据，AlbumResponse返回带时间戳的结果，类似CRUD操作链。  

交互模式统一采用请求-响应模型，例如分页查询返回PagedResponse<PhotoResponse>，包含内容列表和元数据。典型集成案例包括：用户注册（SignUpRequest→ApiResponse）、JWT认证（返回Bearer令牌）、异常处理（封装错误码和消息栈）。所有设计均体现松耦合特征，如UserSummary仅暴露必要字段，类似门面模式。


### 包内部结构视图

```mermaid
graph TD
    payload --> request
    payload --> ApiResponse.java
    payload --> DateAuditPayload.java
    payload --> PagedResponse.java
    payload --> LoginRequest.java
    payload --> UserSummary.java
    payload --> PhotoResponse.java
    payload --> InfoRequest.java
    payload --> UserIdentityAvailability.java
    payload --> PhotoRequest.java
    payload --> UserProfile.java
    payload --> PostResponse.java
    payload --> AlbumResponse.java
    payload --> PostRequest.java
    payload --> CommentRequest.java
    payload --> SignUpRequest.java
    payload --> ExceptionResponse.java
    payload --> JwtAuthenticationResponse.java
    payload --> UserDateAuditPayload.java
    request --> AlbumRequest.java
```

该流程图展示了Spring Boot博客API中payload模块的层级结构。根节点为payload，包含request子目录和18个Java文件。request目录下包含AlbumRequest.java文件。整体结构清晰展现了请求/响应类文件的组织方式，符合REST API常见的数据传输对象设计模式。

# 文件列表

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| [ApiResponse.java](ApiResponse.md) | file | 定义了一个名为ApiResponse的Java类，用于封装API响应数据，包含success、message和status字段，支持序列化。 |
| [DateAuditPayload.java](DateAuditPayload.md) | file | 抽象类DateAuditPayload包含创建和更新时间字段及其getter和setter方法。 |
| [PagedResponse.java](PagedResponse.md) | file | 分页响应类，包含内容列表、页码、每页大小、总元素数、总页数和是否末页标志。内容列表设为不可修改。 |
| [LoginRequest.java](LoginRequest.md) | file | 登录请求类，包含用户名或邮箱和密码字段，均不可为空。 |
| [UserSummary.java](UserSummary.md) | file | UserSummary类包含用户ID、用户名、姓氏和名字字段，使用Lombok注解简化代码。 |
| [PhotoResponse.java](PhotoResponse.md) | file | PhotoResponse类包含照片ID、标题、URL、缩略图URL和相册ID字段，用于封装照片响应数据。 |
| [InfoRequest.java](InfoRequest.md) | file | InfoRequest类包含地址、公司信息和地理坐标等字段，部分字段有非空校验。 |
| [UserIdentityAvailability.java](UserIdentityAvailability.md) | file | 这是一个Java类UserIdentityAvailability，使用Lombok注解@Data和@AllArgsConstructor，包含一个布尔类型字段available表示可用性。 |
| [PhotoRequest.java](PhotoRequest.md) | file | PhotoRequest类包含标题、URL、缩略图URL和相册ID字段，均有非空和长度验证。 |
| [UserProfile.java](UserProfile.md) | file | UserProfile类包含用户ID、用户名、姓名、加入时间、邮箱、地址、电话、网站、公司信息和帖子数量等字段。 |
| [PostResponse.java](PostResponse.md) | file | PostResponse类包含标题、正文、分类和标签字段，标签通过getTags返回副本，setTags设为不可修改列表。 |
| [AlbumResponse.java](AlbumResponse.md) | file | AlbumResponse类继承UserDateAuditPayload，包含id、title、user和photo字段，photo使用不可变列表保护数据。 |
| [PostRequest.java](PostRequest.md) | file | PostRequest类包含标题、正文、分类ID和标签字段，标题需至少10字符，正文至少50字符，分类ID非空，标签列表不可修改且非空时返回副本。 |
| [CommentRequest.java](CommentRequest.md) | file | CommentRequest类包含一个非空且最小长度为10字符的body字段。 |
| [SignUpRequest.java](SignUpRequest.md) | file | 注册请求类，包含姓名、用户名、邮箱和密码字段，均有非空和长度校验，邮箱需符合格式。 |
| [ExceptionResponse.java](ExceptionResponse.md) | file | 异常响应类，包含错误信息、状态码、消息列表和时间戳。消息列表不可修改，构造时自动生成时间戳。 |
| [JwtAuthenticationResponse.java](JwtAuthenticationResponse.md) | file | JwtAuthenticationResponse类包含accessToken和tokenType字段，构造函数接收accessToken参数，tokenType默认值为Bearer。 |
| [UserDateAuditPayload.java](UserDateAuditPayload.md) | file | 抽象类UserDateAuditPayload继承DateAuditPayload，包含创建者和更新者字段，使用Lombok注解自动生成equals、hashCode和getter/setter方法。 |
| [request](request/_module.md) | package | AlbumRequest类包含ID、标题、用户和照片列表，提供获取和设置照片的方法，确保照片列表不可变。 |


