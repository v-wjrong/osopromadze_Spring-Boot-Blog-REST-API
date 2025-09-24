# 基础信息

|      |      |
|------|------|
| 名称 | security |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/security |
| 包名 | docs.src.main.java.com.sopromadze.blogapi.security |
| 概述说明 | JwtTokenProvider处理JWT令牌生成、解析和验证。UserPrincipal表示用户认证信息。JwtAuthenticationEntryPoint处理未授权错误。JwtAuthenticationFilter验证JWT令牌。CurrentUser注解获取当前用户信息。 |

# 说明

## 概述  
该模块是Spring Security的JWT认证实现，核心职责包括令牌生成/验证（JwtTokenProvider）、用户身份封装（UserPrincipal）和认证流程拦截（JwtAuthenticationFilter）。接口规范遵循JWT标准，例如通过Authorization头传递Bearer令牌，使用HS256算法签名。关键数据结构包含UserPrincipal（用户ID、权限集合）和JWT声明（用户ID、过期时间）。外部依赖为Spring Security和JJWT库。例如JwtTokenProvider通过jwtSecret签名令牌，UserPrincipal实现UserDetails接口。

## 主要业务场景  
完整流程为：用户登录后生成JWT（例如JwtTokenProvider.createToken），后续请求通过JwtAuthenticationFilter验证令牌并加载UserPrincipal。典型场景包括：未认证访问触发JwtAuthenticationEntryPoint返回401，或通过@CurrentUser注解获取当前用户。交互模式类似网关验证，例如过滤器解析Authorization头，UserPrincipal提供权限检查。API类型涵盖令牌生成、解析和用户上下文注入，集成案例如博客系统的权限控制。


### 包内部结构视图

```mermaid
graph TD
    security --> JwtTokenProvider.java
    security --> UserPrincipal.java
    security --> JwtAuthenticationEntryPoint.java
    security --> JwtAuthenticationFilter.java
    security --> CurrentUser.java
```

该流程图展示了Spring Boot博客REST API项目中security目录下的文件结构关系。security作为根节点，直接包含5个Java类文件，包括JWT令牌提供器、用户凭证、认证入口点、认证过滤器以及当前用户信息类。这些文件共同构成了该项目的安全认证模块基础结构，用于处理JWT令牌生成验证和用户权限管理功能。

# 文件列表

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| [JwtTokenProvider.java](JwtTokenProvider.md) | file | JwtTokenProvider类用于生成、解析和验证JWT令牌，包含密钥和过期时间配置，提供用户ID提取和令牌有效性检查功能。 |
| [UserPrincipal.java](UserPrincipal.md) | file | UserPrincipal类实现UserDetails接口，包含用户ID、姓名、用户名、邮箱、密码和权限信息，提供账户状态检查及权限管理功能。 |
| [JwtAuthenticationEntryPoint.java](JwtAuthenticationEntryPoint.md) | file | 这是一个Spring组件类，用于处理JWT认证失败时的响应。当认证失败时，记录错误日志并返回401未授权状态码和错误信息。 |
| [JwtAuthenticationFilter.java](JwtAuthenticationFilter.md) | file | JwtAuthenticationFilter类继承OncePerRequestFilter，用于JWT认证。从请求头获取token并验证，解析用户ID后加载用户详情，设置认证信息到安全上下文。异常时记录日志并继续过滤器链。 |
| [CurrentUser.java](CurrentUser.md) | file | Java注解`@CurrentUser`用于标记方法参数或注解类型，运行时保留，可文档化，继承`@AuthenticationPrincipal`功能。 |


