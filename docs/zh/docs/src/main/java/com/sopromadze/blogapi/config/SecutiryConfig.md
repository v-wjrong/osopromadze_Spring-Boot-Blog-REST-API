# 基础信息

|      |      |
|------|------|
| 名称 | SecutiryConfig |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/config/SecutiryConfig.java |
| 包名 | com.sopromadze.blogapi.config |
| 依赖项 | ['com.sopromadze.blogapi.repository.UserRepository', 'com.sopromadze.blogapi.security.JwtAuthenticationEntryPoint', 'com.sopromadze.blogapi.security.JwtAuthenticationFilter', 'com.sopromadze.blogapi.service.impl.CustomUserDetailsServiceImpl', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.context.annotation.Bean', 'org.springframework.context.annotation.Configuration', 'org.springframework.http.HttpMethod', 'org.springframework.security.authentication.AuthenticationManager', 'org.springframework.security.config.BeanIds', 'org.springframework.security.config.annotation.authentication.builders.AuthenticationManagerBuilder', 'org.springframework.security.config.annotation.method.configuration.EnableGlobalMethodSecurity', 'org.springframework.security.config.annotation.web.builders.HttpSecurity', 'org.springframework.security.config.annotation.web.configuration.EnableWebSecurity', 'org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter', 'org.springframework.security.config.http.SessionCreationPolicy', 'org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder', 'org.springframework.security.crypto.password.PasswordEncoder', 'org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter'] |
| 概述说明 | Spring Security配置类，启用JWT认证，禁用CSRF，设置无状态会话，开放部分API权限，其余需认证访问。 |

# 说明

这是一个Spring Security配置类，用于设置基于JWT的身份验证和授权机制。类中启用了Web安全、方法级安全控制，并配置了自定义用户详情服务、JWT认证入口点和过滤器。通过覆盖configure方法，禁用了CSRF防护，设置了无状态会话管理，定义了公开API路径和需要认证的请求规则。同时注册了密码编码器和认证管理器Bean，确保密码加密和认证流程正常运作。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| SecutiryConfig | class | Spring Security配置类，启用JWT认证，禁用CSRF，设置无状态会话，开放部分API权限，其余需认证，使用BCrypt加密。 |



## 类 SecutiryConfig

|      |      |
|------|------|
| 访问范围 | @Configuration;@EnableWebSecurity;@EnableGlobalMethodSecurity(;		securedEnabled = true,;		jsr250Enabled = true,;		prePostEnabled = true);public |
| 类型 | class |
| 名称 | SecutiryConfig |
| 说明 | Spring Security配置类，启用JWT认证，禁用CSRF，设置无状态会话，开放部分API权限，其余需认证，使用BCrypt加密。 |


### UML类图

```mermaid
classDiagram
    class SecurityConfig {
        -CustomUserDetailsServiceImpl customUserDetailsService
        -JwtAuthenticationEntryPoint unauthorizedHandler
        -JwtAuthenticationFilter jwtAuthenticationFilter
        +SecurityConfig(UserRepository, CustomUserDetailsServiceImpl, JwtAuthenticationEntryPoint, JwtAuthenticationFilter)
        +configure(HttpSecurity http) void
        +configure(AuthenticationManagerBuilder authenticationManagerBuilder) void
        +authenticationManagerBean() AuthenticationManager
        +passwordEncoder() PasswordEncoder
    }

    class CustomUserDetailsServiceImpl {
        <<Interface>>
    }

    class JwtAuthenticationEntryPoint {
        <<Interface>>
    }

    class JwtAuthenticationFilter {
        <<Interface>>
    }

    class UserRepository {
        <<Interface>>
    }

    SecurityConfig --> CustomUserDetailsServiceImpl : 依赖
    SecurityConfig --> JwtAuthenticationEntryPoint : 依赖
    SecurityConfig --> JwtAuthenticationFilter : 依赖
    SecurityConfig --> UserRepository : 依赖
```

这段代码展示了一个Spring Security配置类SecurityConfig，它继承了WebSecurityConfigurerAdapter，用于配置应用程序的安全策略。该类通过依赖注入获取了用户详情服务、JWT认证处理器和过滤器等组件，并定义了HTTP安全规则、认证管理器和密码编码器。SecurityConfig类与其他接口之间存在依赖关系，共同构成了应用程序的安全认证体系。


### 内部方法调用关系图

```mermaid
graph TD
    A["类SecurityConfig"]
    B["属性: CustomUserDetailsServiceImpl customUserDetailsService"]
    C["属性: JwtAuthenticationEntryPoint unauthorizedHandler"]
    D["属性: JwtAuthenticationFilter jwtAuthenticationFilter"]
    E["构造方法: SecurityConfig(UserRepository, CustomUserDetailsServiceImpl, JwtAuthenticationEntryPoint, JwtAuthenticationFilter)"]
    F["方法: configure(HttpSecurity http)"]
    G["方法: configure(AuthenticationManagerBuilder authenticationManagerBuilder)"]
    H["方法: authenticationManagerBean()"]
    I["方法: passwordEncoder()"]
    J["HTTP安全配置链"]
    K["添加JWT过滤器"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    F --> J["'cors/csrf禁用' --> '异常处理配置' --> '无状态会话' --> '请求授权规则'"]
    F --> K["'添加jwtAuthenticationFilter'"]
    G --> "'设置UserDetailsService和密码编码器'"
    H --> "'返回认证管理器Bean'"
    I --> "'返回BCryptPasswordEncoder'"
```

这段代码是Spring Security的配置类，主要实现了JWT认证和安全控制。流程图展示了类结构、依赖注入关系和核心方法调用链，包括HTTP安全配置、认证管理器构建和密码编码器定义。配置重点包括禁用CSRF、设置无状态会话、定义开放API路径，以及添加JWT过滤器到认证流程前。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| jwtAuthenticationFilter | JwtAuthenticationFilter | 类中声明了一个不可变的Jwt认证过滤器成员变量。 |
| unauthorizedHandler | JwtAuthenticationEntryPoint | 声明了一个不可变的Jwt认证失败处理对象。 |
| customUserDetailsService | CustomUserDetailsServiceImpl | 自定义用户详情服务实现类的私有不可变实例。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| passwordEncoder | PasswordEncoder | 定义密码编码器Bean，使用BCrypt加密算法。 |
| configure | void | 配置HTTP安全策略：禁用CORS和CSRF，设置无状态会话，开放GET和部分POST请求，其余需认证，添加JWT过滤器。 |
| configure | void | 配置认证管理器，使用自定义用户详情服务和密码编码器。 |
| authenticationManagerBean | AuthenticationManager | 该代码定义了一个Spring Bean，用于获取AuthenticationManager实例，直接调用父类方法实现认证管理功能。 |




