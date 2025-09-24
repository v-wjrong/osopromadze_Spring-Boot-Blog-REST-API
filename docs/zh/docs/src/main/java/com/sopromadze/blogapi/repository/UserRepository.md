# 基础信息

|      |      |
|------|------|
| 名称 | UserRepository |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/repository/UserRepository.java |
| 包名 | com.sopromadze.blogapi.repository |
| 依赖项 | ['com.sopromadze.blogapi.exception.ResourceNotFoundException', 'com.sopromadze.blogapi.model.user.User', 'com.sopromadze.blogapi.security.UserPrincipal', 'org.springframework.data.jpa.repository.JpaRepository', 'org.springframework.stereotype.Repository', 'javax.validation.constraints.NotBlank', 'java.util.Optional'] |
| 概述说明 | 用户仓库接口，继承JPA，提供按用户名或邮箱查询用户、检查存在性及获取用户默认方法。 |

# 说明

该代码定义了一个名为UserRepository的Spring Data JPA接口，用于操作用户数据。它扩展了JpaRepository，提供基本的CRUD功能。接口包含多个查询方法：通过用户名或邮箱查找用户、检查用户名或邮箱是否存在、以及通过用户名或邮箱组合查询用户。还定义了两个默认方法：getUser通过当前用户主体获取用户，getUserByName通过用户名获取用户，若不存在则抛出资源未找到异常。所有查询方法都支持Optional返回类型，关键参数使用@NotBlank注解进行校验。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| UserRepository | interface | 用户仓库接口，继承JPA，提供用户名和邮箱查询、存在性检查及默认方法获取用户。 |



## 类 UserRepository

|      |      |
|------|------|
| 访问范围 | @Repository;public |
| 类型 | interface |
| 名称 | UserRepository |
| 说明 | 用户仓库接口，继承JPA，提供用户名和邮箱查询、存在性检查及默认方法获取用户。 |


### UML类图

```mermaid
classDiagram
    class UserRepository {
        <<Interface>>
        +Optional~User~ findByUsername(@NotBlank String username)
        +Optional~User~ findByEmail(@NotBlank String email)
        +Boolean existsByUsername(@NotBlank String username)
        +Boolean existsByEmail(@NotBlank String email)
        +Optional~User~ findByUsernameOrEmail(String username, String email)
        +User getUser(UserPrincipal currentUser)
        +User getUserByName(String username)
    }
    class JpaRepository~T, ID~ {
        <<Interface>>
    }
    class User {
    }
    class UserPrincipal {
    }
    class ResourceNotFoundException {
    }

    UserRepository --|> JpaRepository : 继承
    UserRepository --> User : 操作
    UserRepository --> UserPrincipal : 依赖
    UserRepository ..> ResourceNotFoundException : 创建
```

类图描述：该图展示了一个Spring Data JPA的UserRepository接口，它继承自JpaRepository并定义了多个用户查询方法。接口包含标准CRUD方法外，还添加了按用户名/邮箱查询、存在性检查等业务方法，以及两个默认方法用于获取用户信息。图中清晰地显示了与User实体、UserPrincipal参数类及ResourceNotFoundException异常类的关系。


### 内部方法调用关系图

```mermaid
graph TD
    A["接口UserRepository"]
    B["继承: JpaRepository<User, Long>"]
    C["方法: Optional<User> findByUsername(String username)"]
    D["方法: Optional<User> findByEmail(String email)"]
    E["方法: Boolean existsByUsername(String username)"]
    F["方法: Boolean existsByEmail(String email)"]
    G["方法: Optional<User> findByUsernameOrEmail(String username, String email)"]
    H["默认方法: User getUser(UserPrincipal currentUser)"]
    I["默认方法: User getUserByName(String username)"]
    J["调用: findByUsername(username)"]
    K["异常处理: orElseThrow(ResourceNotFoundException)"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    I --> J
    J --> K
```

这段代码定义了一个Spring Data JPA的UserRepository接口，扩展了JpaRepository，提供了基于用户名和邮箱的用户查询方法。包含两个默认方法getUser和getUserByName，后者通过findByUsername查询用户，若不存在则抛出ResourceNotFoundException。流程图展示了接口继承关系、方法定义及默认方法间的调用链。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| findByUsernameOrEmail | Optional<User> | 根据用户名或邮箱查询用户，返回可能存在的用户对象。 |
| existsByUsername | Boolean | 检查用户名是否存在，输入非空字符串，返回布尔值。 |
| existsByEmail | Boolean | 检查邮箱是否存在，输入非空字符串邮箱，返回布尔值结果。 |
| findByEmail | Optional<User> | 根据邮箱查找用户，邮箱参数不能为空，返回结果可能为空。 |
| findByUsername | Optional<User> | 根据用户名查询用户，参数非空，返回可能为空的可选用户对象。 |
| getUser | User | 方法getUser通过当前用户凭证获取用户名，并调用getUserByName返回用户对象。 |
| getUserByName | User | 根据用户名查询用户，若不存在则抛出异常。 |




