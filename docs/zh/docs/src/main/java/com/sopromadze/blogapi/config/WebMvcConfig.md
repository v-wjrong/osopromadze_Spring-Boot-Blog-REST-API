# 基础信息

|      |      |
|------|------|
| 名称 | WebMvcConfig |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/config/WebMvcConfig.java |
| 包名 | com.sopromadze.blogapi.config |
| 依赖项 | ['org.springframework.beans.factory.annotation.Value', 'org.springframework.context.annotation.Configuration', 'org.springframework.web.servlet.config.annotation.CorsRegistry', 'org.springframework.web.servlet.config.annotation.WebMvcConfigurer'] |
| 概述说明 | 配置类实现跨域设置，允许指定来源的GET、POST、PUT、DELETE请求，头信息全开放，缓存3600秒。 |

# 说明

这是一个Spring MVC配置类，用于设置跨域资源共享(CORS)规则。该类实现了WebMvcConfigurer接口，通过@Value注解注入允许的源地址。在addCorsMappings方法中，配置了全局CORS规则：允许所有路径(/**)，使用注入的源地址，支持GET、POST、PUT、DELETE方法，允许所有请求头，并设置预检请求缓存时间为3600秒。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| WebMvcConfig | class | Java配置类实现跨域请求设置，允许指定来源的GET、POST、PUT、DELETE请求，头信息全开放，缓存1小时。 |



## 类 WebMvcConfig

|      |      |
|------|------|
| 访问范围 | @Configuration;public |
| 类型 | class |
| 名称 | WebMvcConfig |
| 说明 | Java配置类实现跨域请求设置，允许指定来源的GET、POST、PUT、DELETE请求，头信息全开放，缓存1小时。 |


### UML类图

```mermaid
classDiagram
    class WebMvcConfig {
        -String allowedOrigins
        +addCorsMappings(CorsRegistry registry) void
    }
    class CorsRegistry {
        +addMapping(String pathPattern) CorsRegistration
    }
    class CorsRegistration {
        +allowedOrigins(String... origins) CorsRegistration
        +allowedMethods(String... methods) CorsRegistration
        +allowedHeaders(String... headers) CorsRegistration
        +maxAge(long maxAge) CorsRegistration
    }
    class WebMvcConfigurer {
        <<Interface>>
        +addCorsMappings(CorsRegistry registry) void
    }

    WebMvcConfig --> CorsRegistry : 使用
    WebMvcConfig ..|> WebMvcConfigurer : 实现
    CorsRegistry --> CorsRegistration : 创建
```

类图描述：该图展示了Spring MVC的跨域配置类结构。WebMvcConfig实现了WebMvcConfigurer接口，通过注入CorsRegistry来配置跨域规则。核心类CorsRegistry会创建CorsRegistration对象，链式调用其方法设置允许的源、方法、头部和缓存时间。整体体现了Spring对CORS支持的模块化设计。


### 内部方法调用关系图

```mermaid
graph TD
    A["类WebMvcConfig"]
    B["属性: String allowedOrigins"]
    C["方法: addCorsMappings(CorsRegistry registry)"]
    D["定义常量: MAX_AGE_SECS = 3600"]
    E["配置CORS: registry.addMapping('/**')"]
    F["设置允许源: allowedOrigins(allowedOrigins)"]
    G["设置允许方法: 'GET','POST','PUT','DELETE'"]
    H["设置允许头: allowedHeaders('*')"]
    I["设置缓存时间: maxAge(MAX_AGE_SECS)"]

    A --> B
    A --> C
    C --> D
    C --> E
    E --> F
    E --> G
    E --> H
    E --> I
```

这段代码是一个Spring MVC配置类，用于设置跨域资源共享(CORS)规则。流程图展示了从类结构到具体配置的完整流程：首先通过@Value注入允许的源地址，然后在addCorsMappings方法中定义最大缓存时间并配置CORS规则，包括允许的HTTP方法、请求头和缓存时间。该配置会对所有路径(/**)生效，有效期为3600秒。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| allowedOrigins | String | 代码定义了一个私有字符串变量allowedOrigins，其值通过注解@Value从配置项cors.allowedOrings注入。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| addCorsMappings | void | 该方法配置CORS跨域支持，允许指定来源的GET、POST、PUT、DELETE请求，所有请求头，缓存时间为3600秒。 |




