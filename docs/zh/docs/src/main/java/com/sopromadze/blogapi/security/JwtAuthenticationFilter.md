# 基础信息

|      |      |
|------|------|
| 名称 | JwtAuthenticationFilter |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/security/JwtAuthenticationFilter.java |
| 包名 | com.sopromadze.blogapi.security |
| 依赖项 | ['com.sopromadze.blogapi.service.CustomUserDetailsService', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.security.authentication.UsernamePasswordAuthenticationToken', 'org.springframework.security.core.context.SecurityContextHolder', 'org.springframework.security.core.userdetails.UserDetails', 'org.springframework.security.web.authentication.WebAuthenticationDetailsSource', 'org.springframework.util.StringUtils', 'org.springframework.web.filter.OncePerRequestFilter', 'javax.servlet.FilterChain', 'javax.servlet.ServletException', 'javax.servlet.http.HttpServletRequest', 'javax.servlet.http.HttpServletResponse', 'java.io.IOException'] |
| 概述说明 | JwtAuthenticationFilter类继承OncePerRequestFilter，用于JWT认证。从请求头获取token并验证，解析用户ID后加载用户详情，设置认证信息到安全上下文。异常时记录日志并继续过滤器链。 |

# 说明

JwtAuthenticationFilter是一个继承自OncePerRequestFilter的过滤器类，用于处理JWT认证。它通过注入的JwtTokenProvider和CustomUserDetailsService来验证请求中的JWT令牌。主要逻辑在doFilterInternal方法中：从请求头获取JWT令牌，验证其有效性后提取用户ID，加载用户详情并创建认证令牌，最后设置到安全上下文中。若出现异常会记录错误日志。getJwtFromRequest方法负责从Authorization头中提取Bearer令牌。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| JwtAuthenticationFilter | class | JwtAuthenticationFilter类用于验证JWT令牌，提取用户ID并设置安全上下文认证信息。 |



## 类 JwtAuthenticationFilter

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | JwtAuthenticationFilter |
| 说明 | JwtAuthenticationFilter类用于验证JWT令牌，提取用户ID并设置安全上下文认证信息。 |


### UML类图

```mermaid
classDiagram
    class JwtAuthenticationFilter {
        -LOGGER : Logger
        -tokenProvider : JwtTokenProvider
        -customUserDetailsService : CustomUserDetailsService
        +doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) void
        -getJwtFromRequest(HttpServletRequest request) String
    }

    class JwtTokenProvider {
        <<Interface>>
        +validateToken(String jwt) boolean
        +getUserIdFromJWT(String jwt) Long
    }

    class CustomUserDetailsService {
        <<Interface>>
        +loadUserById(Long userId) UserDetails
    }

    class UserDetails {
        <<Interface>>
        +getAuthorities() Collection~GrantedAuthority~
    }

    class UsernamePasswordAuthenticationToken {
        +UsernamePasswordAuthenticationToken(UserDetails principal, Object credentials, Collection~GrantedAuthority~ authorities)
        +setDetails(Object details) void
    }

    class WebAuthenticationDetailsSource {
        +buildDetails(HttpServletRequest request) WebAuthenticationDetails
    }

    class SecurityContextHolder {
        +getContext() SecurityContext
    }

    JwtAuthenticationFilter --> JwtTokenProvider : 依赖
    JwtAuthenticationFilter --> CustomUserDetailsService : 依赖
    CustomUserDetailsService --> UserDetails : 返回
    JwtAuthenticationFilter --> UsernamePasswordAuthenticationToken : 创建
    UsernamePasswordAuthenticationToken --> WebAuthenticationDetailsSource : 使用
    JwtAuthenticationFilter --> SecurityContextHolder : 使用
```

这段代码定义了一个JWT认证过滤器`JwtAuthenticationFilter`，它继承自`OncePerRequestFilter`，用于在每次请求时进行JWT认证。该过滤器从请求头中提取JWT令牌，通过`JwtTokenProvider`验证令牌有效性并获取用户ID，然后通过`CustomUserDetailsService`加载用户详情，最后构建认证对象并设置到安全上下文中。整个过程涉及多个Spring Security核心组件，包括令牌提供、用户详情服务和认证上下文管理等。


### 内部方法调用关系图

```mermaid
graph TD
    A["类JwtAuthenticationFilter"]
    B["属性: Logger LOGGER"]
    C["属性: JwtTokenProvider tokenProvider"]
    D["属性: CustomUserDetailsService customUserDetailsService"]
    E["方法: doFilterInternal"]
    F["方法: getJwtFromRequest"]
    G["流程: 获取JWT"]
    H["流程: 验证JWT"]
    I["流程: 获取用户ID"]
    J["流程: 加载用户详情"]
    K["流程: 创建认证令牌"]
    L["流程: 设置安全上下文"]
    M["异常处理: 记录错误日志"]
    N["流程: 执行过滤器链"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    E --> G["调用getJwtFromRequest"]
    G --> H["检查jwt有效性"]
    H -->|有效| I["调用getUserIdFromJWT"]
    I --> J["调用loadUserById"]
    J --> K["创建UsernamePasswordAuthenticationToken"]
    K --> L["SecurityContextHolder.setAuthentication"]
    H -->|无效| N
    E -->|异常| M["LOGGER.error"]
    E --> N["filterChain.doFilter"]
```

这段代码实现了一个JWT认证过滤器，主要流程包括：从请求头提取JWT令牌，验证令牌有效性，解析用户ID，加载用户详情并创建认证对象，最后设置安全上下文。异常情况下会记录错误日志，无论认证成功与否都会继续执行过滤器链。该过滤器继承自Spring的OncePerRequestFilter，确保每次请求只过滤一次，核心逻辑集中在doFilterInternal方法中。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| LOGGER = LoggerFactory.getLogger(JwtAuthenticationFilter.class) | Logger | 类JwtAuthenticationFilter中定义了一个静态不可变日志记录器LOGGER，用于记录日志信息。 |
| customUserDetailsService | CustomUserDetailsService | 代码片段声明了一个私有成员变量customUserDetailsService，并使用@Autowired注解实现自动依赖注入。 |
| tokenProvider | JwtTokenProvider | 代码片段使用@Autowired自动注入JwtTokenProvider实例tokenProvider。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| doFilterInternal | void | 这是一个Spring Security过滤器方法，用于验证JWT令牌并设置用户认证信息。它从请求中提取JWT，验证后获取用户ID，加载用户详情并设置认证上下文，最后继续过滤器链。 |
| getJwtFromRequest | String | 从HTTP请求头获取JWT令牌，检查Authorization字段是否以Bearer开头，是则返回去掉Bearer后的令牌，否则返回null。 |




