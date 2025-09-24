# 基础信息

|      |      |
|------|------|
| 名称 | CustomUserDetailsServiceImpl |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/impl/CustomUserDetailsServiceImpl.java |
| 包名 | com.sopromadze.blogapi.service.impl |
| 依赖项 | ['com.sopromadze.blogapi.model.user.User', 'com.sopromadze.blogapi.repository.UserRepository', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.CustomUserDetailsService', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.security.core.userdetails.UserDetails', 'org.springframework.security.core.userdetails.UserDetailsService', 'org.springframework.security.core.userdetails.UsernameNotFoundException', 'org.springframework.stereotype.Service', 'javax.transaction.Transactional'] |
| 概述说明 | 实现UserDetailsService接口的类，通过用户名或邮箱加载用户信息，支持按ID查询用户，未找到时抛出异常。 |

# 说明

这是一个名为CustomUserDetailsServiceImpl的服务类，实现了UserDetailsService和CustomUserDetailsService接口。它通过@Autowired注入UserRepository来访问用户数据。类中包含两个事务性方法：loadUserByUsername通过用户名或邮箱查找用户，若未找到则抛出异常；loadUserById通过ID查找用户，未找到时同样抛出异常。两个方法最终都返回由UserPrincipal.create生成的用户详情对象。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| CustomUserDetailsServiceImpl | class | 自定义用户详情服务类，实现通过用户名或邮箱及ID加载用户信息，依赖用户仓库查询数据，未找到时抛出异常，返回用户主体对象。 |



## 类 CustomUserDetailsServiceImpl

|      |      |
|------|------|
| 访问范围 | @Service;public |
| 类型 | class |
| 名称 | CustomUserDetailsServiceImpl |
| 说明 | 自定义用户详情服务类，实现通过用户名或邮箱及ID加载用户信息，依赖用户仓库查询数据，未找到时抛出异常，返回用户主体对象。 |


### UML类图

```mermaid
classDiagram
    class UserRepository {
        <<Interface>>
        +Optional~User~ findByUsernameOrEmail(String username, String email)
        +Optional~User~ findById(Long id)
    }

    class CustomUserDetailsServiceImpl {
        -UserRepository userRepository
        +UserDetails loadUserByUsername(String usernameOrEmail)
        +UserDetails loadUserById(Long id)
    }

    class UserPrincipal {
        +static UserPrincipal create(User user)
    }

    class User {
        // 用户实体类
    }

    CustomUserDetailsServiceImpl --> UserRepository : 依赖
    CustomUserDetailsServiceImpl --> UserPrincipal : 依赖
    UserRepository --> User : 查询
    UserPrincipal --> User : 创建
```

类图描述：该图展示了CustomUserDetailsServiceImpl类实现UserDetailsService和CustomUserDetailsService接口的功能，通过依赖UserRepository进行用户数据查询，并使用UserPrincipal创建用户安全凭证。UserRepository接口定义了按用户名/邮箱和ID查找用户的方法，UserPrincipal提供静态工厂方法将User对象转换为UserDetails。


### 内部方法调用关系图

```mermaid
graph TD
    A["类CustomUserDetailsServiceImpl"]
    B["属性: UserRepository userRepository"]
    C["方法: loadUserByUsername(String usernameOrEmail)"]
    D["方法: loadUserById(Long id)"]
    E["调用: userRepository.findByUsernameOrEmail"]
    F["异常处理: UsernameNotFoundException"]
    G["调用: UserPrincipal.create(user)"]
    H["调用: userRepository.findById"]
    I["异常处理: UsernameNotFoundException"]
    J["调用: UserPrincipal.create(user)"]

    A --> B
    A --> C
    A --> D
    C --> E
    E -->|"未找到用户"| F
    E -->|"找到用户"| G
    D --> H
    H -->|"未找到用户"| I
    H -->|"找到用户"| J
```

这段代码流程图展示了`CustomUserDetailsServiceImpl`类的核心功能。该类通过`UserRepository`实现两种用户查询方式：通过用户名/邮箱查找(`loadUserByUsername`)和通过ID查找(`loadUserById`)。两种方法都遵循相似的流程：先查询数据库，若未找到用户则抛出异常，找到则通过`UserPrincipal.create`方法创建用户凭证对象。流程图清晰呈现了主路径和异常路径的分支逻辑，体现了Spring服务层典型的数据库交互模式。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| userRepository | UserRepository | 自动注入UserRepository实例。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| loadUserByUsername | UserDetails | 重写方法，通过用户名或邮箱查找用户，未找到则抛出异常，返回用户主体对象。 |
| loadUserById | UserDetails | 该方法通过ID查询用户，若不存在则抛出异常，存在则返回用户安全信息。 |




