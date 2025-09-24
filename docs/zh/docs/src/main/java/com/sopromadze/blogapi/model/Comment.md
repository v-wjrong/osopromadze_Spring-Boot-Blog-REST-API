# 基础信息

|      |      |
|------|------|
| 名称 | Comment |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/Comment.java |
| 包名 | com.sopromadze.blogapi.model |
| 依赖项 | ['com.fasterxml.jackson.annotation.JsonIgnore', 'com.sopromadze.blogapi.model.audit.UserDateAudit', 'com.sopromadze.blogapi.model.user.User', 'lombok.Data', 'lombok.EqualsAndHashCode', 'lombok.NoArgsConstructor', 'javax.persistence.Column', 'javax.persistence.Entity', 'javax.persistence.FetchType', 'javax.persistence.GeneratedValue', 'javax.persistence.GenerationType', 'javax.persistence.Id', 'javax.persistence.JoinColumn', 'javax.persistence.ManyToOne', 'javax.persistence.Table', 'javax.validation.constraints.Email', 'javax.validation.constraints.NotBlank', 'javax.validation.constraints.Size'] |
| 概述说明 | Java实体类Comment，包含ID、名称、邮箱、内容字段，关联Post和User，使用Lombok简化代码，实现数据校验和审计功能。 |

# 说明

这是一个名为Comment的Java实体类，用于表示评论数据。它继承了UserDateAudit类，具有id、name、email和body字段，其中name和email有长度限制且不能为空，body必须至少10个字符。该类与Post和User实体通过多对一关系关联，使用懒加载策略。提供了无参构造函数和带body参数的构造函数。类上使用了Lombok注解简化代码，包括自动生成equals、hashCode、getter/setter等方法。同时标记为JPA实体，对应数据库中的comments表。部分方法使用JsonIgnore避免JSON序列化时循环引用。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| Comment | class | 评论实体类，包含ID、名称、邮箱、内容字段，关联文章和用户，验证规则严格。 |



## 类 Comment

|      |      |
|------|------|
| 访问范围 | @EqualsAndHashCode(callSuper = true);@Entity;@Data;@NoArgsConstructor;@Table(name = "comments");public |
| 类型 | class |
| 名称 | Comment |
| 说明 | 评论实体类，包含ID、名称、邮箱、内容字段，关联文章和用户，验证规则严格。 |


### UML类图

```mermaid
classDiagram
    class UserDateAudit {
        <<Interface>>
    }

    class Comment {
        -Long id
        -String name
        -String email
        -String body
        -Post post
        -User user
        +Comment(String body)
        +Post getPost()
        +User getUser()
    }

    class Post {
        // Post类定义
    }

    class User {
        // User类定义
    }

    Comment --|> UserDateAudit : 继承
    Comment --> Post : 关联
    Comment --> User : 关联
```

这段代码定义了一个`Comment`实体类，继承自`UserDateAudit`接口，包含评论的基本信息如id、name、email、body等字段，并通过`@ManyToOne`注解与`Post`和`User`实体建立关联关系。类中使用了Lombok注解简化代码，并包含参数校验注解确保数据有效性。`getPost()`和`getUser()`方法用`@JsonIgnore`标记以避免JSON序列化时循环引用。


### 内部方法调用关系图

```mermaid
graph TD
    A["类Comment"]
    B["继承: UserDateAudit"]
    C["注解: @Entity @Data @NoArgsConstructor"]
    D["表映射: @Table(name='comments')"]
    E["属性: Long id"]
    F["属性: String name"]
    G["属性: String email"]
    H["属性: String body"]
    I["关联: Post post"]
    J["关联: User user"]
    K["构造方法: Comment(String body)"]
    L["方法: Post getPost()"]
    M["方法: User getUser()"]
    N["注解: @Id @GeneratedValue"]
    O["验证: @NotBlank @Size @Email"]
    P["关联注解: @ManyToOne @JoinColumn"]
    Q["序列化控制: @JsonIgnore"]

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
    E --> N
    F --> O
    G --> O
    H --> O
    I --> P
    J --> P
    L --> Q
    M --> Q
```

该流程图展示了Comment类的完整结构，重点突出其继承关系、JPA实体注解、字段验证规则、关联映射和序列化控制。作为Spring Data JPA实体，它通过@ManyToOne实现与Post/User的多对一关联，使用@NotBlank/@Size进行字段验证，并通过@JsonIgnore控制JSON序列化。类继承UserDateAudit获得审计字段，同时遵循Lombok的@Data规范实现POJO方法。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| user | User | 这段代码定义了一个多对一关系，使用懒加载，通过user_id字段关联User实体。 |
| post | Post | 这段代码定义了一个多对一关系，使用懒加载方式关联到Post实体，通过post_id字段进行外键连接。 |
| email | String | 数据库字段email，非空且需符合邮箱格式，长度限制4到50字符。 |
| name | String | 定义名为name的字符串字段，数据库列名为name，要求非空且长度在4到50之间。 |
| body | String | 数据库字段名为body，要求非空且最小长度为10字符。 |
| id | Long | 实体类主键字段，使用自增策略生成唯一ID。 |
| serialVersionUID = 1L | long | 定义了一个静态不可变的序列化版本号1L，用于类版本控制。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getUser | User | 忽略JSON序列化的User对象获取方法。 |
| getPost | Post | 忽略JSON序列化的Post对象获取方法。 |




