# 基础信息

|      |      |
|------|------|
| 名称 | Post |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/Post.java |
| 包名 | com.sopromadze.blogapi.model |
| 依赖项 | ['com.fasterxml.jackson.annotation.JsonIdentityInfo', 'com.fasterxml.jackson.annotation.JsonIgnore', 'com.fasterxml.jackson.annotation.ObjectIdGenerators', 'com.sopromadze.blogapi.model.audit.UserDateAudit', 'com.sopromadze.blogapi.model.user.User', 'lombok.Data', 'lombok.EqualsAndHashCode', 'javax.persistence.CascadeType', 'javax.persistence.Column', 'javax.persistence.Entity', 'javax.persistence.FetchType', 'javax.persistence.GeneratedValue', 'javax.persistence.GenerationType', 'javax.persistence.Id', 'javax.persistence.JoinColumn', 'javax.persistence.JoinTable', 'javax.persistence.ManyToMany', 'javax.persistence.ManyToOne', 'javax.persistence.OneToMany', 'javax.persistence.Table', 'javax.persistence.UniqueConstraint', 'java.util.ArrayList', 'java.util.Collections', 'java.util.List'] |
| 概述说明 | Post实体类，包含id、title、body字段，关联User、Category、Comment和Tag，使用JPA注解定义表关系和约束。 |

# 说明

这是一个名为Post的Java实体类，继承自UserDateAudit类，映射到数据库的posts表。类中包含id、title和body字段，其中title具有唯一约束。Post与User、Category、Comment和Tag存在关联关系：多对一关联User和Category，一对多关联Comment，多对多关联Tag。类使用了Lombok注解简化代码，并实现了JSON序列化控制。所有集合类型的getter方法返回不可修改的副本，setter方法将输入集合设为不可修改。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| Post | class | Post实体类继承UserDateAudit，包含id、title、body字段，关联User、Category、Comment和Tag，使用JPA和Lombok注解，确保title唯一。 |



## 类 Post

|      |      |
|------|------|
| 访问范围 | @EqualsAndHashCode(callSuper = true);@Entity;@Data;@Table(name = "posts", uniqueConstraints = { @UniqueConstraint(columnNames = { "title" }) });@JsonIdentityInfo(generator = ObjectIdGenerators.PropertyGenerator.class, property = "id");public |
| 类型 | class |
| 名称 | Post |
| 说明 | Post实体类继承UserDateAudit，包含id、title、body字段，关联User、Category、Comment和Tag，使用JPA和Lombok注解，确保title唯一。 |


### UML类图

```mermaid
classDiagram
    class UserDateAudit {
        <<Abstract>>
    }

    class Post {
        -Long id
        -String title
        -String body
        -User user
        -Category category
        -List~Comment~ comments
        -List~Tag~ tags
        +getUser() User
        +setUser(User user) void
        +getComments() List~Comment~
        +setComments(List~Comment~ comments) void
        +getTags() List~Tag~
        +setTags(List~Tag~ tags) void
    }

    class User {
    }

    class Category {
    }

    class Comment {
    }

    class Tag {
    }

    Post --|> UserDateAudit : 继承
    Post --> User : 多对一关联\n(user_id)
    Post --> Category : 多对一关联\n(category_id)
    Post --> Comment : 一对多关联\n(comments)
    Post --> Tag : 多对多关联\n(post_tag)
```

这段代码定义了一个名为Post的JPA实体类，继承自UserDateAudit抽象类。Post类包含id、title、body等基本字段，并与User、Category、Comment和Tag等实体建立关联关系。其中与User和Category是多对一关系，与Comment是一对多关系，与Tag是多对多关系（通过中间表post_tag实现）。类中提供了getter/setter方法，并对集合字段进行了空值处理和不可变列表封装。


### 内部方法调用关系图

```mermaid
graph TD
    A["类Post"]
    B["继承: UserDateAudit"]
    C["注解: @Entity, @Data等"]
    D["属性: Long id"]
    E["属性: String title"]
    F["属性: String body"]
    G["关联: User user"]
    H["关联: Category category"]
    I["关联: List<Comment> comments"]
    J["关联: List<Tag> tags"]
    K["方法: getUser()"]
    L["方法: setUser(User)"]
    M["方法: getComments()"]
    N["方法: setComments(List<Comment>)"]
    O["方法: getTags()"]
    P["方法: setTags(List<Tag>)"]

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
```

这段代码定义了一个名为Post的JPA实体类，继承自UserDateAudit，包含id、title、body等基本属性，并通过注解实现了与User、Category、Comment和Tag等实体的关联关系。类中提供了getter和setter方法，并对集合类型的属性进行了空值处理和不可变封装。该实体映射到数据库中的posts表，具有唯一性约束和JSON序列化配置。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| tags | List<Tag> | 多对多懒加载关联，通过中间表post_tag连接post_id和tag_id。 |
| title | String | 数据库字段映射：title对应私有字符串变量title。 |
| category | Category | 多对一懒加载关联，外键列为category_id，指向Category实体。 |
| body | String | 数据库字段映射：body列对应String类型body属性。 |
| id | Long | 实体类主键字段，使用自增策略生成唯一ID。 |
| serialVersionUID = 1L | long | 定义了一个私有静态常量serialVersionUID，值为1L，用于序列化版本控制。 |
| user | User | 多对一关联，懒加载，外键列名为user_id，关联User实体。 |
| comments | List<Comment> | 该代码定义了一个与Comment实体的一对多关系，通过post字段映射，级联所有操作并自动移除孤儿数据。使用JsonIgnore避免序列化。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getTags | List<Tag> | 该方法返回标签列表的副本，若原列表为null则返回null。 |
| setUser | void | 这是一个Java方法，用于设置当前对象的用户属性。方法接收一个User类型的参数，并将其赋值给当前对象的user字段。 |
| getComments | List<Comment> | 该方法返回评论列表的副本，若原列表为null则返回null，确保外部修改不影响内部数据。 |
| getUser | User | 忽略JSON序列化的User对象获取方法。 |
| setTags | void | 方法setTags接收标签列表，若为空则置空，否则转为不可修改列表并赋值给成员变量tags。 |
| setComments | void | 设置评论列表，若输入为空则置空，否则转为不可修改列表。 |




