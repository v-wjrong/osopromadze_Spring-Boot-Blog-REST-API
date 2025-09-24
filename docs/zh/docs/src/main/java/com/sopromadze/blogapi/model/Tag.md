# 基础信息

|      |      |
|------|------|
| 名称 | Tag |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/Tag.java |
| 包名 | com.sopromadze.blogapi.model |
| 依赖项 | ['com.fasterxml.jackson.annotation.JsonIgnore', 'com.sopromadze.blogapi.model.audit.UserDateAudit', 'com.sopromadze.blogapi.model.Post', 'lombok.Data', 'lombok.EqualsAndHashCode', 'lombok.NoArgsConstructor', 'javax.persistence.Column', 'javax.persistence.Entity', 'javax.persistence.FetchType', 'javax.persistence.GeneratedValue', 'javax.persistence.GenerationType', 'javax.persistence.Id', 'javax.persistence.JoinColumn', 'javax.persistence.JoinTable', 'javax.persistence.ManyToMany', 'javax.persistence.Table', 'java.util.ArrayList', 'java.util.Collections', 'java.util.List'] |
| 概述说明 | Java实体类Tag，继承UserDateAudit，包含id、name字段及与Post的多对多关系，使用JPA和Lombok注解简化代码。 |

# 说明

这是一个Java类Tag，使用JPA注解标记为实体类，对应数据库表tags。类继承UserDateAudit，包含id（主键自增）、name字段，以及与Post类的多对多关联关系（通过中间表post_tag实现）。类使用Lombok注解简化代码，包含构造方法、getter/setter，并确保posts集合的不可变性。序列化时忽略posts字段，避免循环引用。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| Tag | class | Java实体类Tag，继承UserDateAudit，包含id、name字段及与Post的多对多关系，使用JPA和Lombok注解。 |



## 类 Tag

|      |      |
|------|------|
| 访问范围 | @EqualsAndHashCode(callSuper = true);@Entity;@Data;@NoArgsConstructor;@Table(name = "tags");//@JsonIdentityInfo(generator = ObjectIdGenerators.PropertyGenerator.class, property = "id");public |
| 类型 | class |
| 名称 | Tag |
| 说明 | Java实体类Tag，继承UserDateAudit，包含id、name字段及与Post的多对多关系，使用JPA和Lombok注解。 |


### UML类图

```mermaid
classDiagram
    class UserDateAudit {
        <<Abstract>>
    }
    
    class Tag {
        -Long id
        -String name
        -List~Post~ posts
        +Tag(String name)
        +List~Post~ getPosts()
        +void setPosts(List~Post~ posts)
    }
    
    class Post {
        <<Entity>>
    }
    
    UserDateAudit <|-- Tag : 继承
    Tag "1" --> "0..*" Post : 关联
```

类图描述：Tag类继承自抽象基类UserDateAudit，包含id、name属性和与Post类的多对多关联关系。通过@ManyToMany注解实现与Post的关联，使用@JoinTable配置中间表post_tag。Tag类提供了不可变集合的posts访问方法，确保集合安全性。整体展示了JPA实体间的继承和关联关系。


### 内部方法调用关系图

```mermaid
graph TD
    A["类Tag"]
    B["继承: UserDateAudit"]
    C["注解: @Entity @Data @NoArgsConstructor"]
    D["表映射: @Table(name='tags')"]
    E["属性: Long id"]
    F["属性: String name"]
    G["属性: List<Post> posts"]
    H["构造方法: Tag(String name)"]
    I["方法: getPosts()"]
    J["方法: setPosts(List<Post>)"]
    K["ID生成策略: @GeneratedValue"]
    L["多对多关联: @ManyToMany"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    A --> J
    E --> K
    G --> L
```

该流程图展示了Tag类的完整结构，它是一个JPA实体类，继承自UserDateAudit基类，包含id、name和posts三个核心属性。其中id使用自增策略生成，posts通过@ManyToMany与Post类建立关联关系。类中提供了构造方法和安全的集合操作方法，通过@Data注解自动生成常用方法，整体设计符合JPA规范且注重数据安全性。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| serialVersionUID = -5298707266367331514L | long | 定义了一个私有静态不可变长整型序列化版本号，值为-5298707266367331514L。 |
| id | Long | 实体类主键字段，使用自增策略生成唯一ID。 |
| name | String | 数据库字段映射：name列对应私有字符串变量name。 |
| posts | List<Post> | 定义多对多关系，关联表为post_tag，通过tag_id和post_id关联Post实体列表，忽略JSON序列化，立即加载。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getPosts | List<Post> | 该方法返回帖子列表的副本，若原列表为空则返回空值，确保外部修改不影响内部数据。 |
| setPosts | void | 设置不可修改的帖子列表，若输入为空则设为null。 |




