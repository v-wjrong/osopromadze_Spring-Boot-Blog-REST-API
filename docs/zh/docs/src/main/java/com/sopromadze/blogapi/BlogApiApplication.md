# 基础信息

|      |      |
|------|------|
| 名称 | BlogApiApplication |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/BlogApiApplication.java |
| 包名 | com.sopromadze.blogapi |
| 依赖项 | ['com.sopromadze.blogapi.security.JwtAuthenticationFilter', 'org.modelmapper.ModelMapper', 'org.springframework.boot.SpringApplication', 'org.springframework.boot.autoconfigure.SpringBootApplication', 'org.springframework.boot.autoconfigure.domain.EntityScan', 'org.springframework.context.annotation.Bean', 'org.springframework.data.convert.Jsr310Converters', 'javax.annotation.PostConstruct', 'java.util.TimeZone'] |
| 概述说明 | SpringBoot应用主类，配置实体扫描、JWT过滤器、ModelMapper，初始化UTC时区。 |

# 说明

这是一个Spring Boot应用程序的主类，用于启动博客API服务。类上标注了@SpringBootApplication注解，表示这是一个Spring Boot应用。通过@EntityScan注解指定了实体类扫描的基础包路径。main方法作为程序入口启动应用。初始化方法设置了默认时区为UTC。类中定义了两个Bean：JwtAuthenticationFilter用于JWT认证，ModelMapper用于对象映射转换。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| BlogApiApplication | class | SpringBoot应用主类，包含JWT过滤器、ModelMapper和UTC时区配置，启动时扫描实体类。 |



## 类 BlogApiApplication

|      |      |
|------|------|
| 访问范围 | @SpringBootApplication;@EntityScan(basePackageClasses = { BlogApiApplication.class, Jsr310Converters.class });;public |
| 类型 | class |
| 名称 | BlogApiApplication |
| 说明 | SpringBoot应用主类，包含JWT过滤器、ModelMapper和UTC时区配置，启动时扫描实体类。 |


### UML类图

```mermaid
classDiagram
    class BlogApiApplication {
        +main(String[] args) void
        -init() void
        +jwtAuthenticationFilter() JwtAuthenticationFilter
        +modelMapper() ModelMapper
    }

    class JwtAuthenticationFilter {
        <<Spring Bean>>
    }

    class ModelMapper {
        <<Spring Bean>>
    }

    BlogApiApplication --> JwtAuthenticationFilter : 创建
    BlogApiApplication --> ModelMapper : 创建
```

这段代码展示了一个Spring Boot应用的主类`BlogApiApplication`，它通过`@SpringBootApplication`注解标记为Spring Boot应用的入口点。类中定义了主方法启动应用，并通过`@PostConstruct`初始化时区设置。同时暴露了两个Spring Bean：`JwtAuthenticationFilter`用于JWT认证过滤，`ModelMapper`用于对象映射。类图清晰地展示了主类与两个Bean之间的创建关系。


### 内部方法调用关系图

```mermaid
graph TD
    A["类BlogApiApplication"]
    B["注解: @SpringBootApplication"]
    C["注解: @EntityScan"]
    D["main方法: main(String[] args)"]
    E["初始化方法: @PostConstruct init()"]
    F["Bean方法: @Bean jwtAuthenticationFilter()"]
    G["Bean方法: @Bean modelMapper()"]
    H["调用: SpringApplication.run"]
    I["设置: TimeZone.setDefault"]
    J["创建: new JwtAuthenticationFilter"]
    K["创建: new ModelMapper"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    D --> H
    E --> I
    F --> J
    G --> K
```

该流程图展示了Spring Boot应用BlogApiApplication的核心结构。类包含启动配置注解@SpringBootApplication和@EntityScan，定义了主方法启动Spring应用，初始化时设置UTC时区，并声明了两个关键Bean：JWT认证过滤器和模型映射器。箭头清晰展示了从类到方法、再到具体操作的调用链，体现了Spring Boot应用的典型初始化流程和依赖注入模式。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| init | void | 使用@PostConstruct注解在初始化时设置默认时区为UTC。 |
| main | void | Java主方法启动Spring Boot应用BlogApiApplication。 |
| jwtAuthenticationFilter | JwtAuthenticationFilter | 定义一个Spring Bean，返回JwtAuthenticationFilter实例。 |
| modelMapper | ModelMapper | 定义一个Spring Bean，返回ModelMapper实例用于对象映射。 |




