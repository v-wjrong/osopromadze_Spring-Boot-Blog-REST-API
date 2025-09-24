# 基础信息

|      |      |
|------|------|
| 名称 | Photo |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/Photo.java |
| 包名 | com.sopromadze.blogapi.model |
| 依赖项 | ['com.fasterxml.jackson.annotation.JsonIgnore', 'com.sopromadze.blogapi.model.audit.UserDateAudit', 'lombok.Data', 'lombok.EqualsAndHashCode', 'lombok.NoArgsConstructor', 'javax.persistence.Column', 'javax.persistence.Entity', 'javax.persistence.FetchType', 'javax.persistence.GeneratedValue', 'javax.persistence.GenerationType', 'javax.persistence.Id', 'javax.persistence.JoinColumn', 'javax.persistence.ManyToOne', 'javax.persistence.Table', 'javax.persistence.UniqueConstraint', 'javax.validation.constraints.NotBlank'] |
| 概述说明 | Photo实体类继承UserDateAudit，包含id、title、url、thumbnailUrl字段，与Album多对一关联，title唯一约束。 |

# 说明

这是一个名为Photo的Java实体类，映射到数据库的photos表。它继承自UserDateAudit类，使用Lombok注解生成常用方法。包含id（主键自增）、title（非空且唯一）、url（非空）、thumbnailUrl（非空）等字段，并通过外键关联到Album实体。类中提供了全参构造函数，并通过@JsonIgnore注解避免序列化时暴露album属性。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| Photo | class | Photo实体类继承UserDateAudit，包含id、title、url、thumbnailUrl字段，与Album多对一关联，title唯一约束。 |



## 类 Photo

|      |      |
|------|------|
| 访问范围 | @EqualsAndHashCode(callSuper = true);@Entity;@Data;@NoArgsConstructor;@Table(name = "photos", uniqueConstraints = { @UniqueConstraint(columnNames = { "title" }) });public |
| 类型 | class |
| 名称 | Photo |
| 说明 | Photo实体类继承UserDateAudit，包含id、title、url、thumbnailUrl字段，与Album多对一关联，title唯一约束。 |


### UML类图

```mermaid
classDiagram
    class UserDateAudit {
        <<Abstract>>
    }
    
    class Photo {
        -Long id
        -String title
        -String url
        -String thumbnailUrl
        -Album album
        +Photo(String title, String url, String thumbnailUrl, Album album)
        +Album getAlbum()$@JsonIgnore
    }
    
    class Album {
        // 关联实体类
    }
    
    UserDateAudit <|-- Photo : 继承
    Photo "1" --> "0..1" Album : 关联
```

类图描述：该图展示了一个JPA实体类Photo的结构及其关系。Photo继承自抽象基类UserDateAudit，包含id、title、url等私有字段，并通过构造方法初始化。与Album类存在多对一关联关系（FetchType.LAZY），通过@JsonIgnore注解标记getAlbum()方法以避免JSON序列化时的循环引用。注解@EqualsAndHashCode和@Data表明该类自动生成equals/hashCode/toString等方法。


### 内部方法调用关系图

```mermaid
graph TD
    A["类Photo"]
    B["继承自: UserDateAudit"]
    C["注解: @Entity @Data @NoArgsConstructor"]
    D["表约束: @Table(name='photos', uniqueConstraints=@UniqueConstraint(columnNames='title'))"]
    E["序列化ID: serialVersionUID = 1L"]
    F["主键: @Id @GeneratedValue Long id"]
    G["非空字段: @NotBlank String title"]
    H["非空字段: @NotBlank String url"]
    I["非空字段: @NotBlank String thumbnailUrl"]
    J["关联字段: @ManyToOne Album album"]
    K["构造方法: Photo(String title, String url, String thumbnailUrl, Album album)"]
    L["@JsonIgnore方法: Album getAlbum()"]

    A -->|继承| B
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

这段代码定义了一个JPA实体类Photo，继承自UserDateAudit类，包含id、title、url等基础字段和与Album的多对一关联关系。类使用了Lombok注解简化代码，通过@Table注解定义了数据库表约束，@JsonIgnore注解防止序列化时出现循环引用。流程图清晰展示了类结构、继承关系、字段定义和方法组成，特别突出了JPA和Lombok的关键注解配置。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| url | String | 字段url不能为空，对应数据库列名url，类型为String。 |
| id | Long | 实体类主键字段，使用自增策略生成唯一ID。 |
| thumbnailUrl | String | 字段thumbnailUrl不能为空，数据库列名为thumbnail_url，存储缩略图URL。 |
| title | String | 非空数据库字段title，类型为String。 |
| serialVersionUID = 1L | long | 声明一个私有静态不可变的序列化版本ID，初始值为1L。 |
| album | Album | 这段代码定义了一个多对一关系，使用懒加载方式关联到Album实体，通过album_id字段进行连接。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getAlbum | Album | 忽略JSON序列化的Album对象获取方法。 |




