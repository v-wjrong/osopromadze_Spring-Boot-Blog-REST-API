# 基础信息

|      |      |
|------|------|
| 名称 | UserServiceImpl |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/impl/UserServiceImpl.java |
| 包名 | com.sopromadze.blogapi.service.impl |
| 依赖项 | ['com.sopromadze.blogapi.exception.AccessDeniedException', 'com.sopromadze.blogapi.exception.AppException', 'com.sopromadze.blogapi.exception.BadRequestException', 'com.sopromadze.blogapi.exception.ResourceNotFoundException', 'com.sopromadze.blogapi.exception.UnauthorizedException', 'com.sopromadze.blogapi.model.role.Role', 'com.sopromadze.blogapi.model.role.RoleName', 'com.sopromadze.blogapi.model.user.Address', 'com.sopromadze.blogapi.model.user.Company', 'com.sopromadze.blogapi.model.user.Geo', 'com.sopromadze.blogapi.model.user.User', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.InfoRequest', 'com.sopromadze.blogapi.payload.UserIdentityAvailability', 'com.sopromadze.blogapi.payload.UserProfile', 'com.sopromadze.blogapi.payload.UserSummary', 'com.sopromadze.blogapi.repository.PostRepository', 'com.sopromadze.blogapi.repository.RoleRepository', 'com.sopromadze.blogapi.repository.UserRepository', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.UserService', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.http.HttpStatus', 'org.springframework.security.core.authority.SimpleGrantedAuthority', 'org.springframework.security.crypto.password.PasswordEncoder', 'org.springframework.stereotype.Service', 'java.util.ArrayList', 'java.util.List'] |
| 概述说明 | UserServiceImpl实现了用户管理功能，包括获取当前用户、检查用户名和邮箱可用性、获取用户资料、添加、更新、删除用户、授予或撤销管理员权限以及设置或更新用户信息。 |

# 说明

UserServiceImpl是一个实现了UserService接口的服务类，提供用户相关的业务逻辑。它通过依赖注入使用UserRepository、PostRepository、RoleRepository和PasswordEncoder。主要功能包括获取当前用户信息、检查用户名和邮箱可用性、获取用户资料、添加用户、更新用户信息、删除用户、授予或撤销管理员权限以及设置或更新用户信息。在添加用户时会验证用户名和邮箱唯一性，并为新用户分配USER角色。更新和删除操作需要当前用户是本人或管理员。更新用户信息时支持修改个人资料、地址、公司信息等。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| UserServiceImpl | class | UserServiceImpl实现用户服务，包含用户信息查询、注册、更新、删除及权限管理功能，使用仓库层操作数据并处理业务逻辑。 |



## 类 UserServiceImpl

|      |      |
|------|------|
| 访问范围 | @Service;public |
| 类型 | class |
| 名称 | UserServiceImpl |
| 说明 | UserServiceImpl实现用户服务，包含用户信息查询、注册、更新、删除及权限管理功能，使用仓库层操作数据并处理业务逻辑。 |


### UML类图

```mermaid
classDiagram
    class UserServiceImpl {
        -UserRepository userRepository
        -PostRepository postRepository
        -RoleRepository roleRepository
        -PasswordEncoder passwordEncoder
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

    <<Interface>> UserService {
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

    class UserRepository {
        +existsByUsername(String username) Boolean
        +existsByEmail(String email) Boolean
        +getUserByName(String username) User
        +findByUsername(String username) Optional~User~
        +save(User user) User
        +deleteById(Long id) void
        +countByCreatedBy(Long userId) Long
    }

    class PostRepository {
        +countByCreatedBy(Long userId) Long
    }

    class RoleRepository {
        +findByName(RoleName roleName) Optional~Role~
    }

    class PasswordEncoder {
        +encode(String rawPassword) String
    }

    UserServiceImpl ..|> UserService : 实现
    UserServiceImpl --> UserRepository : 依赖
    UserServiceImpl --> PostRepository : 依赖
    UserServiceImpl --> RoleRepository : 依赖
    UserServiceImpl --> PasswordEncoder : 依赖
```

该图展示了`UserServiceImpl`类及其依赖关系。`UserServiceImpl`实现了`UserService`接口，并通过依赖注入使用`UserRepository`、`PostRepository`、`RoleRepository`和`PasswordEncoder`来执行用户管理操作，包括用户信息查询、添加、更新、删除以及权限管理等功能。类图清晰地反映了服务层与数据访问层之间的协作关系，以及接口与实现类的层级结构。


### 内部方法调用关系图

```mermaid
graph TD
    A["UserServiceImpl"]
    B["依赖注入: UserRepository"]
    C["依赖注入: PostRepository"]
    D["依赖注入: RoleRepository"]
    E["依赖注入: PasswordEncoder"]
    F["方法: getCurrentUser"]
    G["方法: checkUsernameAvailability"]
    H["方法: checkEmailAvailability"]
    I["方法: getUserProfile"]
    J["方法: addUser"]
    K["方法: updateUser"]
    L["方法: deleteUser"]
    M["方法: giveAdmin"]
    N["方法: removeAdmin"]
    O["方法: setOrUpdateInfo"]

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
    A --> L
    A --> M
    A --> N
    A --> O

    G --> B["existsByUsername"]
    H --> B["existsByEmail"]
    I --> B["getUserByName"]
    I --> C["countByCreatedBy"]
    J --> B["existsByUsername/existsByEmail"]
    J --> D["findByName"]
    J --> E["encode"]
    K --> B["getUserByName"]
    K --> E["encode"]
    L --> B["findByUsername/deleteById"]
    M --> B["getUserByName"]
    M --> D["findByName"]
    N --> B["getUserByName"]
    N --> D["findByName"]
    O --> B["findByUsername"]
    O --> C["countByCreatedBy"]
```

该流程图展示了UserServiceImpl类及其主要方法的结构和调用关系。类通过@Autowired注入了四个Repository组件，包含8个核心业务方法，涉及用户信息查询、校验、增删改查及权限管理等功能。方法间通过调用Repository组件实现数据持久化操作，其中addUser和updateUser方法还涉及密码加密处理。权限校验逻辑贯穿在updateUser、deleteUser等方法中，体现了业务逻辑与安全控制的结合。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| postRepository | PostRepository | 自动注入PostRepository实例。 |
| roleRepository | RoleRepository | 使用@Autowired自动注入RoleRepository实例。 |
| passwordEncoder | PasswordEncoder | 自动注入密码编码器实例。 |
| userRepository | UserRepository | 使用@Autowired自动注入UserRepository实例。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getCurrentUser | UserSummary | 方法getCurrentUser接收当前用户对象，返回包含用户ID、用户名、姓和名的UserSummary实例。 |
| checkEmailAvailability | UserIdentityAvailability | 检查邮箱是否可用，返回可用性状态。 |
| removeAdmin | ApiResponse | 移除用户管理员权限：通过用户名获取用户，将其角色设为普通用户并保存，返回操作成功信息。 |
| setOrUpdateInfo | UserProfile | 方法根据当前用户权限更新用户信息，包括地址、公司和联系方式。仅允许本人或管理员操作，否则抛出权限异常。返回更新后的用户资料及帖子数。 |
| updateUser | User | 更新用户信息方法：检查权限后更新用户数据，若无权限则抛出异常。 |
| getUserProfile | UserProfile | 该方法通过用户名获取用户信息及帖子数量，返回包含用户资料和帖子数的UserProfile对象。 |
| deleteUser | ApiResponse | 删除用户方法：检查权限后删除指定用户，无权限或非管理员抛出异常，成功返回确认信息。 |
| addUser | User | 检查用户名和邮箱是否重复，分配用户角色并加密密码后保存用户信息。 |
| giveAdmin | ApiResponse | 该方法授予指定用户管理员权限，更新用户角色并保存，返回操作成功信息。 |
| checkUsernameAvailability | UserIdentityAvailability | 检查用户名是否可用，返回可用性状态。 |




