# 基础信息

|      |      |
|------|------|
| 名称 | UserService |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/UserService.java |
| 包名 | com.sopromadze.blogapi.service |
| 依赖项 | ['com.sopromadze.blogapi.model.user.User', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.InfoRequest', 'com.sopromadze.blogapi.payload.UserIdentityAvailability', 'com.sopromadze.blogapi.payload.UserProfile', 'com.sopromadze.blogapi.payload.UserSummary', 'com.sopromadze.blogapi.security.UserPrincipal'] |
| 概述说明 | UserService接口定义了用户管理功能，包括获取当前用户、检查用户名和邮箱可用性、获取/添加/更新/删除用户、授予/撤销管理员权限及设置用户信息。 |

# 说明

该接口定义了用户服务功能，包括获取当前用户信息、检查用户名和邮箱可用性、获取用户资料、添加或更新用户、删除用户、授予或撤销管理员权限以及设置或更新用户信息。所有操作均围绕用户管理展开，涉及用户身份验证和权限控制。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| UserService | interface | 用户服务接口提供用户管理功能，包括获取当前用户、检查用户名和邮箱可用性、获取用户资料、增删改用户、管理员权限管理及设置用户信息。 |



## 类 UserService

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | interface |
| 名称 | UserService |
| 说明 | 用户服务接口提供用户管理功能，包括获取当前用户、检查用户名和邮箱可用性、获取用户资料、增删改用户、管理员权限管理及设置用户信息。 |


### UML类图

```mermaid
classDiagram
    class UserService {
        <<Interface>>
        +UserSummary getCurrentUser(UserPrincipal currentUser)
        +UserIdentityAvailability checkUsernameAvailability(String username)
        +UserIdentityAvailability checkEmailAvailability(String email)
        +UserProfile getUserProfile(String username)
        +User addUser(User user)
        +User updateUser(User newUser, String username, UserPrincipal currentUser)
        +ApiResponse deleteUser(String username, UserPrincipal currentUser)
        +ApiResponse giveAdmin(String username)
        +ApiResponse removeAdmin(String username)
        +UserProfile setOrUpdateInfo(UserPrincipal currentUser, InfoRequest infoRequest)
    }

    class UserSummary
    class UserPrincipal
    class UserIdentityAvailability
    class UserProfile
    class User
    class ApiResponse
    class InfoRequest

    UserService --> UserSummary : 依赖
    UserService --> UserPrincipal : 依赖
    UserService --> UserIdentityAvailability : 依赖
    UserService --> UserProfile : 依赖
    UserService --> User : 依赖
    UserService --> ApiResponse : 依赖
    UserService --> InfoRequest : 依赖
```

这段代码定义了一个名为`UserService`的接口，包含了对用户进行各种操作的方法，如获取当前用户信息、检查用户名和邮箱可用性、添加/更新/删除用户、授予/撤销管理员权限等。接口依赖多个类如`UserSummary`、`UserPrincipal`等来完成这些功能。该接口为不同类型的用户服务实现提供了统一的规范，适用于需要用户管理的系统。


### 内部方法调用关系图

```mermaid
graph TD
    A["接口UserService"]
    B["方法: UserSummary getCurrentUser(UserPrincipal)"]
    C["方法: UserIdentityAvailability checkUsernameAvailability(String)"]
    D["方法: UserIdentityAvailability checkEmailAvailability(String)"]
    E["方法: UserProfile getUserProfile(String)"]
    F["方法: User addUser(User)"]
    G["方法: User updateUser(User, String, UserPrincipal)"]
    H["方法: ApiResponse deleteUser(String, UserPrincipal)"]
    I["方法: ApiResponse giveAdmin(String)"]
    J["方法: ApiResponse removeAdmin(String)"]
    K["方法: UserProfile setOrUpdateInfo(UserPrincipal, InfoRequest)"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    A --> J
    A --> K
```

该流程图展示了UserService接口的完整方法结构，包含11个核心方法。这些方法主要分为三类功能：用户信息查询（如getCurrentUser、getUserProfile）、用户管理操作（如addUser、updateUser、deleteUser）和权限控制（如giveAdmin、removeAdmin）。每个方法都明确标注了参数类型，反映了用户管理系统的核心交互逻辑，包括身份验证、数据修改和权限分配等功能模块。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| checkEmailAvailability | UserIdentityAvailability | 检查邮箱是否可用，返回用户身份可用性结果。 |
| checkUsernameAvailability | UserIdentityAvailability | 检查用户名可用性，输入用户名，返回用户身份可用性状态。 |
| removeAdmin | ApiResponse | 删除指定用户名的管理员权限接口。 |
| deleteUser | ApiResponse | 删除指定用户名的用户接口，需传入当前用户凭证。 |
| getUserProfile | UserProfile | 获取指定用户名的用户资料。 |
| addUser | User | 添加用户接口，接收用户对象参数，返回添加后的用户对象。 |
| updateUser | User | 更新用户信息接口，接收新用户数据、用户名和当前用户凭证，返回更新后的用户对象。 |
| giveAdmin | ApiResponse | 将指定用户设为管理员。 |
| setOrUpdateInfo | UserProfile | 更新或设置用户信息，需当前用户凭证和信息请求参数。 |
| getCurrentUser | UserSummary | 获取当前用户信息的方法，参数为当前用户主体，返回用户摘要。 |




