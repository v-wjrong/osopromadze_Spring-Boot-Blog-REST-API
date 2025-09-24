# 基础信息

|      |      |
|------|------|
| 名称 | CustomUserDetailsService |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/CustomUserDetailsService.java |
| 包名 | com.sopromadze.blogapi.service |
| 依赖项 | ['org.springframework.security.core.userdetails.UserDetails', 'org.springframework.security.core.userdetails.UsernameNotFoundException'] |
| 概述说明 | 自定义用户详情服务接口，提供通过用户名或邮箱加载用户详情的方法，以及通过用户ID加载用户详情的方法。 |

# 说明

这是一个名为CustomUserDetailsService的Java接口，定义了两个核心方法。第一个方法loadUserByUsername接收用户名或电子邮件作为参数，可能抛出UsernameNotFoundException异常，用于根据用户名或邮箱加载用户详细信息。第二个方法loadUserById接收用户ID作为参数，用于根据用户ID加载用户详细信息。该接口主要用于用户认证和授权相关的功能实现。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| CustomUserDetailsService | interface | 自定义用户详情服务接口，提供通过用户名或邮箱加载用户详情的方法，以及通过用户ID加载用户详情的方法。 |



## 类 CustomUserDetailsService

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | interface |
| 名称 | CustomUserDetailsService |
| 说明 | 自定义用户详情服务接口，提供通过用户名或邮箱加载用户详情的方法，以及通过用户ID加载用户详情的方法。 |


### UML类图

```mermaid
classDiagram
    class CustomUserDetailsService {
        <<Interface>>
        +UserDetails loadUserByUsername(String usernameOrEmail) throws UsernameNotFoundException
        +UserDetails loadUserById(Long id)
    }
```

这段代码定义了一个名为`CustomUserDetailsService`的接口，包含两个方法：`loadUserByUsername`和`loadUserById`，分别用于通过用户名/邮箱和ID加载用户详情。接口标记为`<<Interface>>`，表明其抽象性质，需由具体类实现。方法均为公有，前者可能抛出`UsernameNotFoundException`异常。该接口常用于身份验证场景，解耦用户详情获取逻辑。


### 内部方法调用关系图

```mermaid
graph TD
    A["接口CustomUserDetailsService"]
    B["方法: UserDetails loadUserByUsername(String usernameOrEmail)"]
    C["异常: throws UsernameNotFoundException"]
    D["方法: UserDetails loadUserById(Long id)"]

    A --> B
    B -.-> C
    A --> D
```

该流程图展示了`CustomUserDetailsService`接口的结构，包含两个核心方法：`loadUserByUsername`（可能抛出`UsernameNotFoundException`）和`loadUserById`。箭头清晰表示接口与方法间的从属关系，以及异常与方法的关联。该接口定义了用户认证所需的抽象契约，适用于通过用户名/邮箱或ID加载用户详情的场景。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| loadUserByUsername | UserDetails | 加载用户信息方法，通过用户名或邮箱查找用户，未找到时抛出异常。 |
| loadUserById | UserDetails | 通过用户ID加载用户详细信息。 |




