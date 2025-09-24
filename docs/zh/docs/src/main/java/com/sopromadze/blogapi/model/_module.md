# 基础信息

|      |      |
|------|------|
| 名称 | model |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model |
| 包名 | docs.src.main.java.com.sopromadze.blogapi.model |
| 概述说明 | 该模块提供JPA实体审计功能，支持时间和用户操作记录，适用于数据变更追踪场景。包含角色管理、用户信息及关联实体（公司、地址等）管理，以及博客系统相关实体（文章、评论、相册等）。所有实体继承审计基类，通过注解实现自动字段填充和关系映射。 |

# 说明

## 概述  
该模块核心职责是构建博客系统的数据模型与审计追踪体系，包含实体审计、用户角色管理和业务实体关联三大功能。通过JPA审计基类（DateAudit/UserDateAudit）自动记录操作元数据，类似操作日志的元数据跟踪；角色体系采用枚举映射实现RBAC模型；业务实体（如Post/User）通过继承和关联形成完整数据图谱。接口规范遵循JPA标准，例如@CreatedDate标记时间戳，@Enumerated关联角色枚举。关键数据结构包括审计字段（createdAt/user）、角色实体Role和10+业务实体（如Post含tags关联）。外部依赖为Spring Data JPA、Lombok和Jackson。

## 主要业务场景  
模块支撑博客全业务生命周期，类似CMS系统的核心数据层。业务流程涵盖：1）用户注册与角色分配（通过RoleName枚举校验权限）；2）内容创作（如Post自动记录作者和修改时间）；3）数据关联查询（如User-Comment级联操作）。典型交互模式为注解驱动的自动审计（例如@LastModifiedBy更新用户）和实体关系映射（如Album-Photo一对多）。应用场景包括：文章版本追踪（继承审计字段）、权限控制（基于Role实体）、内容聚合（通过Post-Tag多对多）。API集成案例可见于所有继承UserDateAudit的实体类。


### 包内部结构视图

```mermaid
graph TD
    model --> audit
    model --> role
    model --> user
    model --> Todo.java
    model --> Post.java
    model --> Album.java
    model --> Tag.java
    model --> Category.java
    model --> Photo.java
    model --> Comment.java
    audit --> DateAudit.java
    audit --> UserDateAudit.java
    role --> RoleName.java
    role --> Role.java
    user --> Company.java
    user --> User.java
    user --> Address.java
    user --> Geo.java
```

该流程图展示了一个Spring Boot博客API的模型层结构。根节点"model"包含三个子目录(audit、role、user)和多个实体类文件。audit目录下有两个审计相关类，role目录包含角色定义类，user目录则包含用户相关的多个实体类。此外还有直接位于model层的业务实体类如Post、Comment等。

# 文件列表

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| [Todo.java](Todo.md) | file | 这是一个Todo实体类，继承UserDateAudit，包含id、title、completed字段和user关联，使用JPA注解定义表结构和约束。 |
| [Post.java](Post.md) | file | Post实体类，包含id、title、body字段，关联User、Category、Comment和Tag，使用JPA注解定义表关系和约束。 |
| [Album.java](Album.md) | file | Java实体类Album，继承UserDateAudit，包含id、title、user和photo字段，使用JPA注解定义表关系及约束，title唯一，支持懒加载和级联操作。 |
| [Tag.java](Tag.md) | file | Java实体类Tag，继承UserDateAudit，包含id、name字段及与Post的多对多关系，使用JPA和Lombok注解简化代码。 |
| [Category.java](Category.md) | file | Java实体类Category，继承UserDateAudit，包含id、name字段及与Post的一对多关系，使用JPA和Lombok注解。 |
| [Photo.java](Photo.md) | file | Photo实体类继承UserDateAudit，包含id、title、url、thumbnailUrl字段，与Album多对一关联，title唯一约束。 |
| [Comment.java](Comment.md) | file | Java实体类Comment，包含ID、名称、邮箱、内容字段，关联Post和User，使用Lombok简化代码，实现数据校验和审计功能。 |
| [user](user/_module.md) | package | Company类表示公司实体，继承UserDateAudit，含id、name等字段，与User一对一关联。User类表示用户信息，继承DateAudit，含基本属性和多个关联关系。Address类表示地址信息，继承UserDateAudit，含街道、城市等字段，与Geo一对一关联。Geo类表示地理位置，继承UserDateAudit，含经纬度字段，与Address一对一关联。 |
| [role](role/_module.md) | package | RoleName枚举定义ROLE_ADMIN和ROLE_USER角色。Role类为JPA实体，包含自增id和RoleName枚举name字段，使用Lombok简化代码。 |
| [audit](audit/_module.md) | package | DateAudit是Java审计抽象类，含创建和修改时间字段，支持序列化。UserDateAudit继承DateAudit，增加创建和修改用户字段，使用Lombok简化代码。两者均为JPA实体基类。 |


