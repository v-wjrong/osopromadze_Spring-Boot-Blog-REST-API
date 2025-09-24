# 基础信息

|      |      |
|------|------|
| 名称 | AuthController |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/controller/AuthController.java |
| 包名 | com.sopromadze.blogapi.controller |
| 依赖项 | ['com.sopromadze.blogapi.exception.AppException', 'com.sopromadze.blogapi.exception.BlogapiException', 'com.sopromadze.blogapi.model.role.Role', 'com.sopromadze.blogapi.model.role.RoleName', 'com.sopromadze.blogapi.model.user.User', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.JwtAuthenticationResponse', 'com.sopromadze.blogapi.payload.LoginRequest', 'com.sopromadze.blogapi.payload.SignUpRequest', 'com.sopromadze.blogapi.repository.RoleRepository', 'com.sopromadze.blogapi.repository.UserRepository', 'com.sopromadze.blogapi.security.JwtTokenProvider', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.http.HttpStatus', 'org.springframework.http.ResponseEntity', 'org.springframework.security.authentication.AuthenticationManager', 'org.springframework.security.authentication.UsernamePasswordAuthenticationToken', 'org.springframework.security.core.Authentication', 'org.springframework.security.core.context.SecurityContextHolder', 'org.springframework.security.crypto.password.PasswordEncoder', 'org.springframework.web.bind.annotation.PostMapping', 'org.springframework.web.bind.annotation.RequestBody', 'org.springframework.web.bind.annotation.RequestMapping', 'org.springframework.web.bind.annotation.RestController', 'org.springframework.web.servlet.support.ServletUriComponentsBuilder', 'javax.validation.Valid', 'java.net.URI', 'java.util.ArrayList', 'java.util.List'] |
| 概述说明 | AuthController处理用户认证和注册。signin接口验证用户并返回JWT令牌。signup接口检查用户名和邮箱是否重复，创建用户并分配角色，首个用户为管理员。 |

# 说明

这是一个Spring Boot的认证控制器类，实现了用户登录和注册功能。控制器映射到/api/auth路径，包含两个主要端点：signin用于用户登录，验证凭据后生成JWT令牌返回；signup用于用户注册，会检查用户名和邮箱是否已存在，对密码进行加密，并根据是否为第一个用户分配不同角色（普通用户或管理员）。注册成功后返回创建响应和用户信息。整个流程集成了JWT认证、密码加密和角色管理功能。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| AuthController | class | AuthController处理用户认证和注册，提供signin和signup接口。signin验证用户并返回JWT令牌，signup检查用户名和邮箱是否重复，创建用户并分配角色。 |



## 类 AuthController

|      |      |
|------|------|
| 访问范围 | @RestController;@RequestMapping("/api/auth");public |
| 类型 | class |
| 名称 | AuthController |
| 说明 | AuthController处理用户认证和注册，提供signin和signup接口。signin验证用户并返回JWT令牌，signup检查用户名和邮箱是否重复，创建用户并分配角色。 |


### UML类图

```mermaid
classDiagram
    class AuthController {
        -String USER_ROLE_NOT_SET
        -AuthenticationManager authenticationManager
        -UserRepository userRepository
        -RoleRepository roleRepository
        -PasswordEncoder passwordEncoder
        -JwtTokenProvider jwtTokenProvider
        +authenticateUser(LoginRequest loginRequest) ResponseEntity~JwtAuthenticationResponse~
        +registerUser(SignUpRequest signUpRequest) ResponseEntity~ApiResponse~
    }

    class LoginRequest {
        <<Interface>>
        +String getUsernameOrEmail()
        +String getPassword()
    }

    class SignUpRequest {
        <<Interface>>
        +String getUsername()
        +String getEmail()
        +String getFirstName()
        +String getLastName()
        +String getPassword()
    }

    class JwtAuthenticationResponse {
        +String accessToken
    }

    class ApiResponse {
        +Boolean success
        +String message
    }

    class User {
        +String firstName
        +String lastName
        +String username
        +String email
        +String password
        +List~Role~ roles
    }

    class Role {
        +RoleName name
    }

    class BlogapiException {
        +HttpStatus status
        +String message
    }

    class AppException {
        +String message
    }

    AuthController --> LoginRequest : 使用
    AuthController --> SignUpRequest : 使用
    AuthController --> JwtTokenProvider : 依赖
    AuthController --> UserRepository : 依赖
    AuthController --> RoleRepository : 依赖
    AuthController --> PasswordEncoder : 依赖
    AuthController --> AuthenticationManager : 依赖
    UserRepository --> User : 操作
    RoleRepository --> Role : 操作
```

该代码是一个Spring Boot的认证控制器，包含用户登录和注册功能。登录时通过JWT生成令牌，注册时校验用户名/邮箱唯一性并分配角色。类图展示了控制器与请求对象、响应对象、异常类及持久层组件的交互关系，核心依赖包括用户管理、角色管理、密码加密和JWT令牌生成等功能模块。


### 内部方法调用关系图

```mermaid
graph TD
    A["AuthController类"]
    B["依赖注入: AuthenticationManager"]
    C["依赖注入: UserRepository"]
    D["依赖注入: RoleRepository"]
    E["依赖注入: PasswordEncoder"]
    F["依赖注入: JwtTokenProvider"]
    G["常量: USER_ROLE_NOT_SET"]
    H["方法: authenticateUser"]
    I["方法: registerUser"]
    J["流程: 用户登录验证"]
    K["流程: 用户注册验证"]
    L["异常处理: BlogapiException"]
    M["异常处理: AppException"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    H --> J
    I --> K
    K --> L
    K --> M

    J --> J1["调用authenticationManager.authenticate"]
    J1 --> J2["设置SecurityContext"]
    J2 --> J3["生成JWT令牌"]
    J3 --> J4["返回响应"]

    K --> K1["检查用户名重复"]
    K1 --> K2["检查邮箱重复"]
    K2 --> K3["处理用户信息"]
    K3 --> K4["设置用户角色"]
    K4 --> K5["保存用户"]
    K5 --> K6["构建响应"]
```

该流程图展示了Spring Boot中AuthController的核心结构，包含用户登录和注册两个主要流程。登录流程涉及身份验证、安全上下文设置和JWT生成；注册流程包含输入验证、角色分配和用户保存。图中清晰标注了依赖注入关系和异常处理路径，体现了RESTful API的完整认证流程。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| roleRepository | RoleRepository | 使用@Autowired自动注入RoleRepository实例。 |
| authenticationManager | AuthenticationManager | 使用@Autowired自动注入AuthenticationManager实例，用于处理认证请求。 |
| userRepository | UserRepository | 自动注入UserRepository实例。 |
| USER_ROLE_NOT_SET = "User role not set" | String | 用户角色未设置时的常量字符串定义。 |
| passwordEncoder | PasswordEncoder | 自动注入密码编码器实例。 |
| jwtTokenProvider | JwtTokenProvider | 使用@Autowired自动注入JwtTokenProvider实例。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| authenticateUser | ResponseEntity<JwtAuthenticationResponse> | 这是一个用户登录接口，验证用户名密码后生成JWT令牌返回。 |
| registerUser | ResponseEntity<ApiResponse> | 用户注册接口，检查用户名和邮箱是否重复，处理用户信息并分配角色，返回注册结果。 |




