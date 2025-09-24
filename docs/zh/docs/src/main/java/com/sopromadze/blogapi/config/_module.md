# 基础信息

|      |      |
|------|------|
| 名称 | config |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/config |
| 包名 | docs.src.main.java.com.sopromadze.blogapi.config |
| 概述说明 | Spring MVC配置类设置全局CORS规则，允许指定源地址和方法。审计配置类启用JPA审计，从安全上下文获取用户ID。安全配置类实现JWT认证，定义公开API路径和认证规则，禁用CSRF并注册密码编码器。 |

# 说明

## 概述  
该模块是Spring Boot博客API的核心配置组件，主要负责安全控制、跨域管理和审计追踪。通过WebMvcConfigurer实现全局CORS规则配置，支持动态源地址注入；基于Spring Security构建JWT认证体系，集成方法级权限控制；利用JPA Auditing实现用户操作审计。关键数据结构包括JWT令牌、安全上下文用户信息和CORS策略配置。依赖Spring Security、JPA Auditing和Spring MVC框架。例如通过@EnableJpaAuditing自动记录操作用户，类似操作日志系统。

## 主要业务场景  
模块支撑博客系统的安全交互全流程：前端通过CORS规则访问API，JWT过滤器验证请求合法性，方法级注解控制资源权限，审计组件追踪数据变更。典型场景包括用户登录（JWT签发）、跨域数据请求（CORS放行）、敏感操作鉴权（如@PreAuthorize）。集成模式涵盖RESTful API保护（类似网关鉴权）、前后端分离架构支持（跨域配置）和审计日志生成。例如PUT /posts需同时通过CORS检查、JWT验证和角色权限校验。


### 包内部结构视图

```mermaid
graph TD
    config --> WebMvcConfig.java
    config --> AuditingConfig.java
    config --> SecutiryConfig.java
```

该流程图展示了Spring Boot博客API项目中config目录下的三个配置文件。WebMvcConfig.java负责Web MVC配置，AuditingConfig.java处理审计功能配置，而SecutiryConfig.java(拼写应为SecurityConfig)管理安全相关配置。这三个文件都直接位于config目录下，属于同一层级，共同构成了项目的基础配置模块。

# 文件列表

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| [WebMvcConfig.java](WebMvcConfig.md) | file | 配置类实现跨域设置，允许指定来源的GET、POST、PUT、DELETE请求，头信息全开放，缓存3600秒。 |
| [AuditingConfig.java](AuditingConfig.md) | file | 配置类启用JPA审计，定义审计提供者Bean，基于Spring Security获取当前用户ID。 |
| [SecutiryConfig.java](SecutiryConfig.md) | file | Spring Security配置类，启用JWT认证，禁用CSRF，设置无状态会话，开放部分API权限，其余需认证访问。 |


