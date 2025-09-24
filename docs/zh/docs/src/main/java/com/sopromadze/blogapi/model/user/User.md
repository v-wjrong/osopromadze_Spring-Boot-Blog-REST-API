# 基础信息

|      |      |
|------|------|
| 名称 | User |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/user/User.java |
| 包名 | com.sopromadze.blogapi.model.user |
| 依赖项 | ['com.fasterxml.jackson.annotation.JsonIgnore', 'com.fasterxml.jackson.annotation.JsonProperty', 'com.sopromadze.blogapi.model.Album', 'com.sopromadze.blogapi.model.audit.DateAudit', 'com.sopromadze.blogapi.model.Comment', 'com.sopromadze.blogapi.model.Post', 'com.sopromadze.blogapi.model.role.Role', 'com.sopromadze.blogapi.model.Todo', 'lombok.Data', 'lombok.EqualsAndHashCode', 'lombok.NoArgsConstructor', 'org.hibernate.annotations.NaturalId', 'javax.persistence.CascadeType', 'javax.persistence.Column', 'javax.persistence.Entity', 'javax.persistence.FetchType', 'javax.persistence.GeneratedValue', 'javax.persistence.GenerationType', 'javax.persistence.Id', 'javax.persistence.JoinColumn', 'javax.persistence.JoinTable', 'javax.persistence.ManyToMany', 'javax.persistence.OneToMany', 'javax.persistence.OneToOne', 'javax.persistence.Table', 'javax.persistence.UniqueConstraint', 'javax.validation.constraints.Email', 'javax.validation.constraints.NotBlank', 'javax.validation.constraints.Size', 'java.util.ArrayList', 'java.util.Collections', 'java.util.List'] |
| 概述说明 | 用户实体类，包含基本信息、地址、角色及关联数据（待办、相册、帖子、评论等），使用JPA注解定义表结构和约束。 |

# 说明

这是一个名为User的Java实体类，继承自DateAudit类，用于表示用户信息。类中包含用户的基本属性如id、姓名、用户名、密码、邮箱等，并通过注解与数据库表users进行映射。用户名和邮箱字段设置了唯一约束。类中还定义了与地址、角色、待办事项、相册、帖子、评论和公司等实体的一对一或一对多关联关系。提供了构造函数和多个getter/setter方法，其中集合类型的setter方法会将传入的列表转换为不可修改的列表。类上使用了Lombok注解简化代码，包括自动生成equals和hashCode方法、getter/setter方法以及无参构造函数。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| User | class | 用户实体类，包含基本信息、唯一约束、关联关系和不可变集合管理。 |



## 类 User

|      |      |
|------|------|
| 访问范围 | @EqualsAndHashCode(callSuper = true);@Entity;@Data;@NoArgsConstructor;@Table(name = "users", uniqueConstraints = { @UniqueConstraint(columnNames = { "username" }),;		@UniqueConstraint(columnNames = { "email" }) });public |
| 类型 | class |
| 名称 | User |
| 说明 | 用户实体类，包含基本信息、唯一约束、关联关系和不可变集合管理。 |


### UML类图

```mermaid
classDiagram
    class DateAudit {
        <<Abstract>>
    }

    class User {
        -Long id
        -String firstName
        -String lastName
        -String username
        -String password
        -String email
        -String phone
        -String website
        -Address address
        -Company company
        -List~Role~ roles
        -List~Todo~ todos
        -List~Album~ albums
        -List~Post~ posts
        -List~Comment~ comments
        +User(String firstName, String lastName, String username, String email, String password)
        +List~Todo~ getTodos()
        +void setTodos(List~Todo~ todos)
        +List~Album~ getAlbums()
        +void setAlbums(List~Album~ albums)
        +List~Post~ getPosts()
        +void setPosts(List~Post~ posts)
        +List~Role~ getRoles()
        +void setRoles(List~Role~ roles)
        +List~Comment~ getComments()
        +void setComments(List~Comment~ comments)
    }

    class Role {
        <<Entity>>
    }

    class Todo {
        <<Entity>>
    }

    class Album {
        <<Entity>>
    }

    class Post {
        <<Entity>>
    }

    class Comment {
        <<Entity>>
    }

    class Address {
        <<Entity>>
    }

    class Company {
        <<Entity>>
    }

    User --|> DateAudit : 继承
    User "1" *-- "1" Address : 拥有
    User "1" *-- "1" Company : 拥有
    User "1" *-- "0..*" Role : 关联
    User "1" *-- "0..*" Todo : 拥有
    User "1" *-- "0..*" Album : 拥有
    User "1" *-- "0..*" Post : 拥有
    User "1" *-- "0..*" Comment : 拥有
```

该类图展示了一个用户管理系统中的核心实体`User`及其关联关系。`User`继承自`DateAudit`抽象类，包含基本个人信息和认证信息，并通过多种关联关系（一对一、一对多、多对多）与`Address`、`Company`、`Role`、`Todo`、`Album`、`Post`、`Comment`等实体建立联系。所有集合属性都通过防御性拷贝和不可变列表确保数据安全，体现了严格的封装性设计。


### 内部方法调用关系图

```mermaid
graph TD
    A["类User"]
    B["继承: DateAudit"]
    C["注解: @Entity @Data @NoArgsConstructor"]
    D["表约束: users表唯一约束username/email"]
    E["属性: Long id @Id @GeneratedValue"]
    F["属性: String firstName @NotBlank @Size"]
    G["属性: String lastName @NotBlank @Size"]
    H["属性: String username @NotBlank @Size"]
    I["属性: String password @NotBlank @JsonProperty"]
    J["属性: String email @NotBlank @NaturalId"]
    K["关联: Address address @OneToOne"]
    L["关联: List<Role> roles @ManyToMany"]
    M["关联: List<Todo> todos @OneToMany"]
    N["关联: List<Album> albums @OneToMany"]
    O["关联: List<Post> posts @OneToMany"]
    P["关联: List<Comment> comments @OneToMany"]
    Q["关联: Company company @OneToOne"]
    R["构造方法: User(firstName, lastName, username, email, password)"]
    S["方法: getTodos/setTodos (返回不可修改列表)"]
    T["方法: getAlbums/setAlbums (返回不可修改列表)"]
    U["方法: getPosts/setPosts (返回不可修改列表)"]
    V["方法: getRoles/setRoles (返回不可修改列表)"]
    W["方法: getComments/setComments (返回不可修改列表)"]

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
```

该流程图展示了User类的完整结构，它是一个JPA实体类，继承自DateAudit，包含基础用户信息字段和多个关联实体。类通过Lombok简化了getter/setter，并实现了严格的空值检查和集合不可修改保护。所有关联关系（如roles、todos等）都通过特定注解配置了级联操作和加载策略，其中一对多关系使用@JsonIgnore避免序列化循环引用。构造方法强制关键字段非空，所有集合访问方法都返回防御性拷贝或不可修改列表，确保数据安全性。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| comments | List<Comment> | Java实体类中用户与评论的一对多关系，使用JsonIgnore忽略序列化，级联操作和孤儿删除。 |
| posts | List<Post> | Java实体类字段，使用@JsonIgnore忽略JSON序列化，@OneToMany定义一对多关系，关联Post对象，级联操作和孤儿删除。 |
| phone | String | 数据库表字段phone映射为字符串类型phone。 |
| serialVersionUID = 1L | long | 声明一个私有静态不可变的序列化版本ID，值为1L。 |
| lastName | String | 字段lastName，非空，最大长度40，数据库列名last_name。 |
| albums | List<Album> | Java实体类字段，定义用户与相册的一对多关系，级联操作并自动删除孤儿记录，JSON序列化时忽略此字段。 |
| roles | List<Role> | 多对多关联，用户角色表，用户ID和角色ID关联。 |
| address | Address | 一对一关联，级联所有操作，自动删除孤儿数据，外键列为address_id。 |
| company | Company | 一对一关联，级联所有操作，自动删除孤儿实体，外键列为company_id。 |
| password | String | 字段password：非空字符串，最大长度100，仅写入JSON，数据库列名password。 |
| todos | List<Todo> | Java实体类字段，定义用户与待办事项的一对多关系，级联操作并自动移除孤儿条目，JSON序列化时忽略此字段。 |
| email | String | Java实体类字段email，使用注解确保非空、唯一、长度≤40、符合邮箱格式，映射到数据库列"email"。 |
| firstName | String | 字段firstName，非空，数据库列名first_name，最大长度40。 |
| id | Long | 实体类主键ID，自增策略，数据库列名id，类型Long。 |
| website | String | 实体类字段website映射到数据库表的website列，类型为字符串。 |
| username | String | 用户名字段，非空约束，数据库列名username，最大长度15字符。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getAlbums | List<Album> | 该方法返回专辑列表的副本，若原列表为空则返回null。 |
| setTodos | void | 设置待办事项列表，若输入为空则设为null，否则设为不可修改的列表。 |
| getTodos | List<Todo> | 方法getTodos返回待办事项列表，若列表为空则返回null，否则返回其副本。 |
| setAlbums | void | 设置相册列表，若输入为空则设为null，否则设为不可修改的列表。 |
| getPosts | List<Post> | 该方法返回一个帖子列表的副本，若原列表为空则返回null。 |
| setPosts | void | 方法setPosts接收Post列表参数，若为空则设为null，否则设为不可修改列表。 |
| getRoles | List<Role> | 该方法返回角色列表的副本，若原列表为空则返回null，确保外部修改不影响内部数据。 |
| setRoles | void | 方法setRoles接收角色列表，若为空则设为null，否则设为不可修改列表。 |
| getComments | List<Comment> | 该方法返回评论列表的副本，若原列表为空则返回null。 |
| setComments | void | 该方法设置评论列表，若输入为null则置空，否则转为不可修改列表。 |




