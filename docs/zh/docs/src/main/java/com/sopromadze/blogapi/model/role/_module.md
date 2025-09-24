# 基础信息

|      |      |
|------|------|
| 名称 | role |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/role |
| 包名 | docs.src.main.java.com.sopromadze.blogapi.model.role |
| 概述说明 | RoleName枚举定义ROLE_ADMIN和ROLE_USER角色。Role类为JPA实体，包含自增id和RoleName枚举name字段，使用Lombok简化代码。 |

# 说明

## 概述  
该模块核心职责是定义用户角色体系，通过枚举类型RoleName标识角色类别（如ROLE_ADMIN/ROLE_USER），并通过JPA实体Role实现持久化存储。接口规范包含枚举常量与实体字段映射，例如name字段通过@Enumerated关联RoleName枚举。关键数据结构为Role实体，含自增主键id和枚举类型name字段。外部依赖仅涉及JPA和Lombok。例如，Role实体使用@Table映射数据库表roles，@Getter自动生成访问方法。

## 主要业务场景  
模块用于管理系统用户权限层级，类似RBAC模型中的角色定义层。业务流程包含角色创建（如通过Role构造器初始化name）和权限校验（如通过枚举比对角色类型）。典型应用模式包括：用户鉴权时查询Role实体、权限分配时引用RoleName枚举。API集成案例表现为JPA Repository直接操作Role实体，例如根据name字段查询角色信息。


### 包内部结构视图

```mermaid
graph TD
    role --> RoleName.java
    role --> Role.java
```

该流程图展示了Spring Boot博客API中角色模型模块的层级结构。顶层是role目录，包含两个Java类文件：RoleName.java定义角色名称枚举，Role.java实现角色实体类。这种结构符合Spring Boot项目的标准分层规范，模型层负责定义数据实体和枚举类型。

# 文件列表

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| [RoleName.java](RoleName.md) | file | 枚举RoleName定义两种角色：ROLE_ADMIN（管理员）和ROLE_USER（普通用户）。 |
| [Role.java](Role.md) | file | Java实体类Role，使用JPA注解映射数据库表roles，包含自增ID和枚举类型name字段，提供无参和带name参数的构造方法。 |


