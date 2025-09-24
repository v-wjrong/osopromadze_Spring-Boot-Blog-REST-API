# 基础信息

|      |      |
|------|------|
| 名称 | user |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/user |
| 包名 | docs.src.main.java.com.sopromadze.blogapi.model.user |
| 概述说明 | Company类表示公司实体，继承UserDateAudit，含id、name等字段，与User一对一关联。User类表示用户信息，继承DateAudit，含基本属性和多个关联关系。Address类表示地址信息，继承UserDateAudit，含街道、城市等字段，与Geo一对一关联。Geo类表示地理位置，继承UserDateAudit，含经纬度字段，与Address一对一关联。 |

# 说明

## 概述  
该模块核心职责是管理用户及其关联实体信息，包括个人资料、公司、地址和地理位置数据。接口规范遵循JPA实体映射，使用Lombok简化代码，并通过一对一/一对多关系建立实体关联。关键数据结构包含User（用户）、Company（公司）、Address（地址）和Geo（地理位置），均继承审计基类（如UserDateAudit）并共享id、创建时间等字段。外部依赖包括JPA、Lombok和JSON序列化库（如Jackson）。例如，User通过外键关联Company和Address，而Address进一步关联Geo实体。

## 主要业务场景  
模块支持用户全生命周期管理，类似CRM系统中的核心数据模型。业务流程涵盖用户注册（包含公司、地址信息）、数据关联查询（如通过用户查公司）和审计追踪（继承字段记录操作时间）。典型应用包括博客系统用户管理，例如User关联帖子、评论等业务实体。API类型涉及CRUD操作和关系映射（如User-Company一对一查询），集成案例表现为通过JSON序列化暴露用户信息时自动忽略审计字段（@JsonIgnore）。


### 包内部结构视图

```mermaid
graph TD
    user --> Company.java
    user --> User.java
    user --> Address.java
    user --> Geo.java
```

该流程图展示了Spring Boot博客API中用户模型下的文件结构关系。根节点"user"包含四个子节点：Company.java、User.java、Address.java和Geo.java，这些文件共同构成了用户模型的数据结构。每个文件代表用户模型的一个组成部分，如公司信息、用户基本信息、地址信息和地理位置信息。

# 文件列表

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| [Company.java](Company.md) | file | Java实体类Company，继承UserDateAudit，包含id、name、catchPhrase、bs字段，与User一对一关联，使用Lombok注解简化代码。 |
| [User.java](User.md) | file | 用户实体类，包含基本信息、地址、角色及关联数据（待办、相册、帖子、评论等），使用JPA注解定义表结构和约束。 |
| [Address.java](Address.md) | file | 这是一个Java实体类Address，继承UserDateAudit，包含街道、套房、城市、邮编等字段，与Geo和User有一对一关系，使用Lombok简化代码，并忽略审计字段的JSON序列化。 |
| [Geo.java](Geo.md) | file | Geo实体类继承UserDateAudit，包含经纬度字段，与Address一对一关联，使用JPA注解进行ORM映射，忽略审计字段的JSON序列化。 |


