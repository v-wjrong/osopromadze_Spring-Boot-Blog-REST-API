# 基础信息

|      |      |
|------|------|
| 名称 | Role |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/role/Role.java |
| 包名 | com.sopromadze.blogapi.model.role |
| 依赖项 | ['lombok.Data', 'lombok.NoArgsConstructor', 'org.hibernate.annotations.NaturalId', 'javax.persistence.Column', 'javax.persistence.Entity', 'javax.persistence.EnumType', 'javax.persistence.Enumerated', 'javax.persistence.GeneratedValue', 'javax.persistence.GenerationType', 'javax.persistence.Id', 'javax.persistence.Table'] |
| 概述说明 | Java实体类Role，使用JPA注解映射数据库表roles，包含自增ID和枚举类型name字段，提供无参和带name参数的构造方法。 |

# 说明

该内容描述了一个名为Role的Java类，使用JPA注解标记为实体类，对应数据库表名为roles。类中包含两个主要字段：id作为主键，采用自增策略生成；name字段使用枚举类型RoleName，标记为自然ID并映射到数据库的name列。类提供了无参构造器和带name参数的构造器，并通过Lombok注解自动生成getter、setter等方法。整体结构简洁，明确了角色实体的核心属性和持久化配置。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| Role | class | Java实体类Role，使用JPA注解映射数据库表roles，包含自增ID和枚举类型name字段，提供无参和带参构造方法。 |



## 类 Role

|      |      |
|------|------|
| 访问范围 | @Entity;@Data;@NoArgsConstructor;@Table(name = "roles");public |
| 类型 | class |
| 名称 | Role |
| 说明 | Java实体类Role，使用JPA注解映射数据库表roles，包含自增ID和枚举类型name字段，提供无参和带参构造方法。 |


### UML类图

```mermaid
classDiagram
    class Role {
        -Long id
        -RoleName name
        +Role(RoleName name)
        +getId() Long
        +getName() RoleName
        +setId(Long id) void
        +setName(RoleName name) void
        +equals(Object o) boolean
        +hashCode() int
        +toString() String
    }

    class RoleName {
        <<Enumeration>>
        ROLE_ADMIN
        ROLE_USER
        ROLE_GUEST
    }

    Role --> RoleName : 使用
```

这段代码定义了一个JPA实体类Role，使用Lombok注解自动生成getter/setter等方法。类中包含id主键字段和RoleName枚举类型的name字段，其中name被标记为@NaturalId表示业务唯一标识。RoleName是一个枚举类型，定义了三种角色类型。类图展示了Role类与RoleName枚举的依赖关系，以及Role类自动生成的常用方法。


### 内部方法调用关系图

```mermaid
graph TD
    A["类Role"]
    B["注解: @Entity"]
    C["注解: @Data"]
    D["注解: @NoArgsConstructor"]
    E["注解: @Table(name='roles')"]
    F["属性: Long id"]
    G["注解: @Id"]
    H["注解: @GeneratedValue(strategy=GenerationType.IDENTITY)"]
    I["属性: RoleName name"]
    J["注解: @Enumerated(EnumType.STRING)"]
    K["注解: @NaturalId"]
    L["注解: @Column(name='name')"]
    M["构造方法: Role(RoleName name)"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    F --> G
    F --> H
    A --> I
    I --> J
    I --> K
    I --> L
    A --> M
```

这段代码定义了一个JPA实体类Role，用于表示角色信息。类中包含id和name两个属性，其中id通过@Id和@GeneratedValue注解实现自增主键，name使用@Enumerated标注为枚举类型并通过@NaturalId标记为业务唯一键。类通过Lombok注解自动生成getter/setter和构造方法，同时指定了对应的数据库表名为"roles"。流程图清晰地展示了类结构与注解的层级关系。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| id | Long | 使用JPA注解声明自增主键字段，ID由数据库自动生成。 |
| name | RoleName | Java实体类字段注解：使用@Enumerated将枚举类型存储为字符串，@NaturalId标记为业务唯一标识，@Column指定数据库列名为name。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|




