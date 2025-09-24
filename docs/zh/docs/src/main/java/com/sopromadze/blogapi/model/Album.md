# 基础信息

|      |      |
|------|------|
| 名称 | Album |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/Album.java |
| 包名 | com.sopromadze.blogapi.model |
| 依赖项 | ['com.fasterxml.jackson.annotation.JsonIgnore', 'com.sopromadze.blogapi.model.audit.UserDateAudit', 'com.sopromadze.blogapi.model.user.User', 'lombok.Data', 'lombok.EqualsAndHashCode', 'javax.persistence.CascadeType', 'javax.persistence.Column', 'javax.persistence.Entity', 'javax.persistence.FetchType', 'javax.persistence.GeneratedValue', 'javax.persistence.GenerationType', 'javax.persistence.Id', 'javax.persistence.JoinColumn', 'javax.persistence.ManyToOne', 'javax.persistence.OneToMany', 'javax.persistence.Table', 'javax.persistence.UniqueConstraint', 'javax.validation.constraints.NotBlank', 'java.util.ArrayList', 'java.util.Collections', 'java.util.List'] |
| 概述说明 | Java实体类Album，继承UserDateAudit，包含id、title、user和photo字段，使用JPA注解定义表关系及约束，title唯一，支持懒加载和级联操作。 |

# 说明

这是一个名为Album的Java类，映射到数据库的albums表，具有唯一约束确保title字段唯一。类继承UserDateAudit，包含id（主键自增）、title（非空）、user（多对一关联User类）和photo（一对多关联Photo类，级联操作和孤儿删除）字段。通过@JsonIgnore忽略getUser方法，getPhoto返回不可修改的副本，setPhoto设置不可修改的列表。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| Album | class | Java实体类Album，包含id、title、user和photo字段，使用JPA注解定义与数据库表albums的映射关系，支持级联操作和不可变列表。 |



## 类 Album

|      |      |
|------|------|
| 访问范围 | @EqualsAndHashCode(callSuper = true);@Entity;@Data;@Table(name = "albums", uniqueConstraints = { @UniqueConstraint(columnNames = { "title" }) });public |
| 类型 | class |
| 名称 | Album |
| 说明 | Java实体类Album，包含id、title、user和photo字段，使用JPA注解定义与数据库表albums的映射关系，支持级联操作和不可变列表。 |


### UML类图

```mermaid
classDiagram
    class UserDateAudit {
        <<Abstract>>
    }
    
    class Album {
        -Long id
        -String title
        -User user
        -List~Photo~ photo
        +Album()
        +User getUser()
        +List~Photo~ getPhoto()
        +void setPhoto(List~Photo~ photo)
    }
    
    class User {
        // User entity details would be defined elsewhere
    }
    
    class Photo {
        // Photo entity details would be defined elsewhere
    }
    
    UserDateAudit <|-- Album : 继承
    Album "1" *-- "0..*" Photo : 包含
    Album "1" --> "1" User : 关联
```

类图描述：该图展示了一个Album实体类继承自UserDateAudit抽象类，包含与User和Photo的关联关系。Album具有id、title等私有属性，以及获取用户和照片列表的方法。通过@OneToMany和@ManyToOne注解建立了与Photo(一对多)和User(多对一)的数据库关联关系，其中照片列表通过不可变集合进行保护性拷贝。


### 内部方法调用关系图

```mermaid
graph TD
    A["类Album"]
    B["继承: UserDateAudit"]
    C["注解: @Entity @Data"]
    D["表约束: albums表, title唯一"]
    E["属性: Long id"]
    F["属性: @NotBlank String title"]
    G["关联: @ManyToOne User user"]
    H["关联: @OneToMany List<Photo> photo"]
    I["方法: @JsonIgnore getUser()"]
    J["方法: getPhoto()防御性拷贝"]
    K["方法: setPhoto()不可变列表处理"]

    A -->|继承| B
    A -->|注解| C
    A -->|数据库| D
    A -->|主键| E
    A -->|非空| F
    A -->|多对一| G
    A -->|一对多| H
    A -->|方法| I
    A -->|方法| J
    A -->|方法| K
```

该流程图展示了Album类的完整结构，重点呈现了四个关键维度：1) 继承关系（UserDateAudit）；2) JPA实体注解与表约束配置；3) 核心字段定义（包含主键、非空约束和关联关系）；4) 关键方法逻辑（包含JSON忽略、防御性拷贝和不可变集合处理）。类通过@OneToMany和@ManyToOne实现了与Photo、User的级联关联，并通过getter/setter方法确保了数据安全性和一致性。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| serialVersionUID = 1L | long | 声明一个静态不可变的序列化版本ID，初始值为1L。 |
| title | String | 实体类字段：非空字符串title，对应数据库列名title。 |
| photo | List<Photo> | 一对多关系，关联字段为album，级联所有操作，自动删除孤儿记录。 |
| id | Long | 代码定义了一个自动生成的长整型ID字段，使用数据库自增策略。 |
| user | User | 这段代码定义了一个多对一关系，使用懒加载，关联到名为user_id的字段，指向User实体。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getUser | User | 忽略JSON序列化的User对象获取方法。 |
| getPhoto | List<Photo> | 该方法返回照片列表的副本，若原列表为空则返回null。确保外部修改不影响内部数据。 |
| setPhoto | void | 该方法用于设置照片列表，若输入为null则设为null，否则设为不可修改的列表。 |




