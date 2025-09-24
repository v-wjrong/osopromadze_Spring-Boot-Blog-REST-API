# 基础信息

|      |      |
|------|------|
| 名称 | Todo |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/Todo.java |
| 包名 | com.sopromadze.blogapi.model |
| 依赖项 | ['com.fasterxml.jackson.annotation.JsonIgnore', 'com.sopromadze.blogapi.model.audit.UserDateAudit', 'com.sopromadze.blogapi.model.user.User', 'lombok.Data', 'lombok.EqualsAndHashCode', 'javax.persistence.Column', 'javax.persistence.Entity', 'javax.persistence.FetchType', 'javax.persistence.GeneratedValue', 'javax.persistence.GenerationType', 'javax.persistence.Id', 'javax.persistence.JoinColumn', 'javax.persistence.ManyToOne', 'javax.persistence.Table', 'javax.persistence.UniqueConstraint', 'javax.validation.constraints.NotBlank'] |
| 概述说明 | 这是一个Todo实体类，继承UserDateAudit，包含id、title、completed字段和user关联，使用JPA注解定义表结构和约束。 |

# 说明

这是一个名为Todo的Java实体类，继承自UserDateAudit类。它映射到数据库中的todos表，并对title字段设置了唯一约束。类中包含id（主键，自增）、title（非空）、completed和user（多对一关联User实体）等字段。通过Lombok注解实现了equals、hashCode和getter/setter方法，user字段的getter方法被标记为JsonIgnore以避免JSON序列化。该类实现了序列化接口并定义了serialVersionUID。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| Todo | class | Java实体类Todo，继承UserDateAudit，包含id、title、completed字段和user关联，使用JPA和Lombok注解。 |



## 类 Todo

|      |      |
|------|------|
| 访问范围 | @EqualsAndHashCode(callSuper = true);@Entity;@Data;@Table(name = "todos", uniqueConstraints = { @UniqueConstraint(columnNames = { "title" }) });public |
| 类型 | class |
| 名称 | Todo |
| 说明 | Java实体类Todo，继承UserDateAudit，包含id、title、completed字段和user关联，使用JPA和Lombok注解。 |


### UML类图

```mermaid
classDiagram
    class Todo {
        -Long id
        -String title
        -Boolean completed
        -User user
        +User getUser()
    }
    class User {
        <<Entity>>
    }
    class UserDateAudit {
        <<Abstract>>
    }
    Todo --|> UserDateAudit : 继承
    Todo --> User : 关联
```

这段代码定义了一个名为Todo的实体类，继承自UserDateAudit抽象类，并与User类存在多对一关联关系。Todo类包含id、title、completed等私有字段，通过Lombok注解自动生成getter/setter和equals/hashCode方法。作为JPA实体，它映射到数据库中的"todos"表，其中title字段具有唯一约束，user字段通过外键user_id关联到User表，并配置了延迟加载策略。


### 内部方法调用关系图

```mermaid
graph TD
    A["类Todo"]
    B["继承: UserDateAudit"]
    C["注解: @EqualsAndHashCode(callSuper=true)"]
    D["注解: @Entity"]
    E["注解: @Data"]
    F["注解: @Table(name='todos', uniqueConstraints)"]
    G["属性: serialVersionUID = 1L"]
    H["属性: @Id @GeneratedValue Long id"]
    I["属性: @NotBlank @Column String title"]
    J["属性: @Column Boolean completed"]
    K["属性: @ManyToOne @JoinColumn User user"]
    L["方法: @JsonIgnore getUser()"]

    A -->|extends| B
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
```

这段代码定义了一个名为Todo的JPA实体类，继承自UserDateAudit，用于表示待办事项。类包含id、title、completed等字段，并通过@ManyToOne关联User实体。通过Lombok注解简化了getter/setter和equals/hashCode方法，同时使用JPA注解配置了数据库映射规则，包括表名、唯一约束和字段约束。@JsonIgnore确保getUser()方法在JSON序列化时被忽略。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| id | Long | 实体类主键字段，使用自增策略生成唯一ID。 |
| user | User | 这段代码定义了一个多对一关联关系，使用懒加载，通过user_id字段关联User实体。 |
| serialVersionUID = 1L | long | 定义序列化版本号1L的静态常量。 |
| title | String | 字段title不能为空，对应数据库列名title，类型为String。 |
| completed | Boolean | 数据库字段映射：completed布尔类型，对应表列名completed。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getUser | User | 忽略JSON序列化的User对象获取方法。 |




