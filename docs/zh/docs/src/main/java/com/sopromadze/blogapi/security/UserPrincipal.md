# 基础信息

|      |      |
|------|------|
| 名称 | UserPrincipal |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/security/UserPrincipal.java |
| 包名 | com.sopromadze.blogapi.security |
| 依赖项 | ['com.fasterxml.jackson.annotation.JsonIgnore', 'com.sopromadze.blogapi.model.user.User', 'org.springframework.security.core.GrantedAuthority', 'org.springframework.security.core.authority.SimpleGrantedAuthority', 'org.springframework.security.core.userdetails.UserDetails', 'java.util.ArrayList', 'java.util.Collection', 'java.util.List', 'java.util.Objects', 'java.util.stream.Collectors'] |
| 概述说明 | UserPrincipal类实现UserDetails接口，包含用户ID、姓名、用户名、邮箱、密码和权限信息，提供账户状态检查及权限管理功能。 |

# 说明

UserPrincipal类实现了UserDetails接口，用于表示用户认证信息。包含用户ID、姓名、用户名、邮箱、密码和权限集合等属性，其中邮箱和密码被标记为不序列化。提供了构造方法和静态工厂方法create用于创建实例。重写了UserDetails接口的多个方法，包括获取权限、密码、用户名及账户状态检查等。实现了equals和hashCode方法基于用户ID进行比较。还提供了获取用户基本信息的getter方法。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| UserPrincipal | class | UserPrincipal类实现UserDetails接口，封装用户信息如ID、姓名、用户名、密码和权限，提供账户状态检查及equals/hashCode方法。 |



## 类 UserPrincipal

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | UserPrincipal |
| 说明 | UserPrincipal类实现UserDetails接口，封装用户信息如ID、姓名、用户名、密码和权限，提供账户状态检查及equals/hashCode方法。 |


### UML类图

```mermaid
classDiagram
    class UserPrincipal {
        <<Interface>> UserDetails
        -Long id
        -String firstName
        -String lastName
        -String username
        -String email
        -String password
        -Collection~GrantedAuthority~ authorities
        +UserPrincipal(Long id, String firstName, String lastName, String username, String email, String password, Collection~GrantedAuthority~ authorities)
        +static UserPrincipal create(User user) UserPrincipal
        +Long getId()
        +String getEmail()
        +Collection~GrantedAuthority~ getAuthorities()
        +String getPassword()
        +String getUsername()
        +boolean isAccountNonExpired()
        +boolean isAccountNonLocked()
        +boolean isCredentialsNonExpired()
        +boolean isEnabled()
        +boolean equals(Object object)
        +int hashCode()
        +String getFirstName()
        +String getLastName()
    }

    interface UserDetails {
        <<Interface>>
        +Collection~GrantedAuthority~ getAuthorities()
        +String getPassword()
        +String getUsername()
        +boolean isAccountNonExpired()
        +boolean isAccountNonLocked()
        +boolean isCredentialsNonExpired()
        +boolean isEnabled()
    }

    UserPrincipal ..|> UserDetails : 实现
```

类图描述：UserPrincipal类实现了UserDetails接口，用于封装用户认证信息。包含用户ID、姓名、用户名、邮箱、密码等私有属性，以及构造方法和多个getter方法。特别提供了create静态工厂方法从User对象创建实例，并实现了equals和hashCode方法基于用户ID进行比较。该类还实现了UserDetails接口要求的账户状态检查方法，默认返回true表示账户始终有效。


### 内部方法调用关系图

```mermaid
graph TD
    A["类UserPrincipal"]
    B["属性: Long id"]
    C["属性: String firstName"]
    D["属性: String lastName"]
    E["属性: String username"]
    F["@JsonIgnore属性: String email"]
    G["@JsonIgnore属性: String password"]
    H["属性: Collection<? extends GrantedAuthority> authorities"]
    I["构造方法: UserPrincipal(id, firstName, lastName, username, email, password, authorities)"]
    J["静态工厂方法: create(User user)"]
    K["方法: getId()"]
    L["方法: getEmail()"]
    M["重写方法: getAuthorities()"]
    N["重写方法: getPassword()"]
    O["重写方法: getUsername()"]
    P["重写方法: isAccountNonExpired()"]
    Q["重写方法: isAccountNonLocked()"]
    R["重写方法: isCredentialsNonExpired()"]
    S["重写方法: isEnabled()"]
    T["重写方法: equals(Object object)"]
    U["重写方法: hashCode()"]
    V["方法: getFirstName()"]
    W["方法: getLastName()"]
    X["内部逻辑: authorities判空处理"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    A --> J
    A --> K
    A --> L
    A --> M
    A --> N
    A --> O
    A --> P
    A --> Q
    A --> R
    A --> S
    A --> T
    A --> U
    A --> V
    A --> W
    I --> X
    J -->|"转换roles为authorities"| M
```

该流程图展示了UserPrincipal类的完整结构，它是一个实现了UserDetails接口的安全认证主体类。核心功能包括：通过构造方法初始化用户信息、静态工厂方法转换User对象、重写UserDetails接口的认证方法、以及实现equals/hashCode用于身份比对。特别值得注意的是对authorities集合的安全处理（防御性拷贝）和@JsonIgnore对敏感字段的序列化控制，体现了安全设计思想。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| password | String | 忽略JSON序列化中的密码字段。 |
| username | String | 声明一个私有字符串变量username。 |
| id | Long | 私有长整型ID字段。 |
| firstName | String | 声明一个私有字符串变量firstName。 |
| email | String | 忽略JSON序列化中的email字段。 |
| authorities | Collection<? extends GrantedAuthority> | 声明一个私有集合变量authorities，存储GrantedAuthority或其子类类型的权限信息。 |
| serialVersionUID = 1L | long | 声明一个私有静态不可变的序列化版本号，初始值为1L。 |
| lastName | String | 声明一个私有字符串变量lastName。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| hashCode | int | 该方法重写了hashCode函数，使用对象的id属性生成哈希值。 |
| getFirstName | String | 获取名字的方法，返回firstName变量值。 |
| getUsername | String | 方法重写，返回用户名变量值。 |
| equals | boolean | 该方法检查对象是否相等：先比较引用，再验证非空和类型一致，最后比较ID字段。 |
| getId | Long | 这是一个Java方法，返回长整型变量id的值。 |
| isEnabled | boolean | 方法isEnabled始终返回true，表示功能启用。 |
| getAuthorities | Collection<? extends GrantedAuthority> | 该方法返回用户权限集合，若权限为空则返回null，否则返回权限列表的副本。 |
| getPassword | String | 重写getPassword方法，返回password字段值。 |
| isAccountNonExpired | boolean | 该方法重写账户过期检查，始终返回true表示账户永不过期。 |
| isCredentialsNonExpired | boolean | 该方法始终返回true，表示用户凭据永不过期。 |
| create | UserPrincipal | 创建UserPrincipal方法，基于User对象生成包含ID、姓名、用户名、邮箱、密码和角色权限列表的用户主体。 |
| isAccountNonLocked | boolean | 该方法始终返回true，表示账户未被锁定。 |
| getEmail | String | 获取email字符串的方法。 |
| getLastName | String | 获取姓氏的方法，返回字符串类型的lastName值。 |




