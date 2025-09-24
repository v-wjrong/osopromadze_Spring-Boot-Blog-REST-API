# 基础信息

|      |      |
|------|------|
| 名称 | Category |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/Category.java |
| 包名 | com.sopromadze.blogapi.model |
| 依赖项 | ['com.fasterxml.jackson.annotation.JsonIdentityInfo', 'com.fasterxml.jackson.annotation.ObjectIdGenerators', 'com.sopromadze.blogapi.model.audit.UserDateAudit', 'lombok.Data', 'lombok.EqualsAndHashCode', 'lombok.NoArgsConstructor', 'javax.persistence.CascadeType', 'javax.persistence.Column', 'javax.persistence.Entity', 'javax.persistence.GeneratedValue', 'javax.persistence.GenerationType', 'javax.persistence.Id', 'javax.persistence.OneToMany', 'javax.persistence.Table', 'java.util.ArrayList', 'java.util.Collections', 'java.util.List'] |
| 概述说明 | Java实体类Category，继承UserDateAudit，包含id、name字段及与Post的一对多关系，使用JPA和Lombok注解。 |

# 说明

这是一个名为Category的Java类，用于表示分类实体。它继承了UserDateAudit类，使用JPA注解标记为数据库实体，对应表名为categories。类中包含id（主键自增）和name字段，以及与Post实体的一对多关联关系（级联操作和孤儿删除）。提供了构造方法、getter/setter方法，并重写了equals和hashCode方法。通过Lombok简化了代码，同时确保posts列表的不可变性和空值安全处理。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| Category | class | Java实体类Category，继承UserDateAudit，包含id、name字段及与Post的一对多关系，使用JPA和Lombok注解实现数据表映射和基本操作。 |



## 类 Category

|      |      |
|------|------|
| 访问范围 | @EqualsAndHashCode(callSuper = true);@Entity;@Data;@NoArgsConstructor;@Table(name = "categories");@JsonIdentityInfo(generator = ObjectIdGenerators.PropertyGenerator.class, property = "id");public |
| 类型 | class |
| 名称 | Category |
| 说明 | Java实体类Category，继承UserDateAudit，包含id、name字段及与Post的一对多关系，使用JPA和Lombok注解实现数据表映射和基本操作。 |


### UML类图

```mermaid
classDiagram
    class UserDateAudit {
        <<Interface>>
    }

    class Category {
        -Long id
        -String name
        -List~Post~ posts
        +Category(String name)
        +List~Post~ getPosts()
        +void setPosts(List~Post~ posts)
    }

    class Post {
    }

    UserDateAudit <|-- Category : 继承
    Category "1" --> "0..*" Post : 关联
```

该代码定义了一个Category类，继承自UserDateAudit接口，并与Post类形成一对多关联关系。Category类包含id、name和posts三个私有字段，其中posts是Post对象的列表。通过@OneToMany注解建立了与Post的关联关系，并提供了构造方法和getter/setter方法。类图清晰地展示了继承关系和类之间的关联，Category可以包含多个Post实例，而每个Post实例属于一个Category。


### 内部方法调用关系图

```mermaid
graph TD
    A["类Category"]
    B["继承: UserDateAudit"]
    C["注解: @Entity @Data等"]
    D["属性: Long id"]
    E["属性: String name"]
    F["属性: List<Post> posts"]
    G["构造方法: Category(String name)"]
    H["方法: getPosts()"]
    I["方法: setPosts(List<Post>)"]
    J["序列化ID: serialVersionUID"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    A --> J
    H --> F
    I --> F
```

该流程图展示了Category类的完整结构，它是一个继承UserDateAudit的JPA实体类，包含id、name和posts三个核心属性。通过Lombok注解简化了代码，实现了构造方法、getter/setter方法以及集合的防御性拷贝控制。特别展示了posts集合的不可变特性处理逻辑，同时标注了类级的重要注解和序列化标识。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| id | Long | 实体类主键字段，使用自增策略生成唯一ID。 |
| serialVersionUID = 1L | long | 声明一个静态不可变的序列化版本ID，值为1L。 |
| name | String | 数据库字段映射：name列对应私有字符串变量name。 |
| posts | List<Post> | 一对多关联，由category字段映射，级联所有操作，自动移除孤儿记录。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getPosts | List<Post> | 该方法返回帖子列表的副本，若原列表为空则返回null。确保外部修改不影响内部数据。 |
| setPosts | void | 该方法用于设置不可修改的帖子列表，若输入为null则设为null，否则转为不可变列表。 |




