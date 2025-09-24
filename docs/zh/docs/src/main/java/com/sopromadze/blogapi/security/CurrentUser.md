# 基础信息

|      |      |
|------|------|
| 名称 | CurrentUser |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/security/CurrentUser.java |
| 包名 | com.sopromadze.blogapi.security |
| 依赖项 | ['org.springframework.security.core.annotation.AuthenticationPrincipal', 'java.lang.annotation.Documented', 'java.lang.annotation.ElementType', 'java.lang.annotation.Retention', 'java.lang.annotation.RetentionPolicy', 'java.lang.annotation.Target'] |
| 概述说明 | Java注解`@CurrentUser`用于标记方法参数或注解类型，运行时保留，可文档化，继承`@AuthenticationPrincipal`功能。 |

# 说明

这是一个名为CurrentUser的Java注解，用于标注方法参数或注解类型。它结合了Spring Security的@AuthenticationPrincipal注解，在运行时保留（RUNTIME策略），并且会被包含在JavaDoc文档中（@Documented）。该注解的主要用途是方便获取当前认证用户信息。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| CurrentUser | annotation | Java注解@CurrentUser，用于标注方法参数或注解类型，运行时保留，结合@AuthenticationPrincipal使用。 |



## 类 CurrentUser

|      |      |
|------|------|
| 访问范围 | @Target({ ElementType.PARAMETER, ElementType.ANNOTATION_TYPE });@Retention(RetentionPolicy.RUNTIME);@Documented;@AuthenticationPrincipal;public |
| 类型 | annotation |
| 名称 | CurrentUser |
| 说明 | Java注解@CurrentUser，用于标注方法参数或注解类型，运行时保留，结合@AuthenticationPrincipal使用。 |


### UML类图

```mermaid
classDiagram
    class CurrentUser {
        <<Interface>>
    }
    class AuthenticationPrincipal {
        <<Interface>>
    }
    class Target {
        <<Interface>>
    }
    class Retention {
        <<Interface>>
    }
    class Documented {
        <<Interface>>
    }

    CurrentUser --|> AuthenticationPrincipal : 继承
    CurrentUser ..> Target : 标注
    CurrentUser ..> Retention : 标注
    CurrentUser ..> Documented : 标注
```

这段代码定义了一个名为`CurrentUser`的注解接口，它通过`@AuthenticationPrincipal`元注解继承其功能，并添加了`@Target`、`@Retention`和`@Documented`三个元注解来指定该注解的使用范围（参数和注解类型）、保留策略（运行时）以及文档化特性。类图清晰地展示了这些注解之间的依赖和继承关系。


### 内部方法调用关系图

```mermaid
graph TD
    A["元注解定义流程"]
    B["@Target: 指定注解目标为'PARAMETER'和'ANNOTATION_TYPE'"]
    C["@Retention: 设置保留策略为'RUNTIME'"]
    D["@Documented: 标记注解包含在Javadoc中"]
    E["@AuthenticationPrincipal: 继承Spring安全注解"]
    F["最终生成'@CurrentUser'注解"]

    A --> B
    A --> C
    A --> D
    A --> E
    B --> F
    C --> F
    D --> F
    E --> F
```

该流程图展示了Spring框架中自定义注解`@CurrentUser`的元注解组合过程。通过`@Target`限定注解使用范围，`@Retention`确保运行时可见性，`@Documented`控制文档生成，并继承`@AuthenticationPrincipal`的安全特性，最终合成一个用于获取当前用户身份的自定义注解。这种设计模式常用于简化控制器参数注入，减少重复的安全校验代码。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|




