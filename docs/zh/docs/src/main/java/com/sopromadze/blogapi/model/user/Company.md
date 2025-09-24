# 基础信息

|      |      |
|------|------|
| 名称 | Company |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/user/Company.java |
| 包名 | com.sopromadze.blogapi.model.user |
| 依赖项 | ['com.fasterxml.jackson.annotation.JsonIgnore', 'com.sopromadze.blogapi.model.audit.UserDateAudit', 'lombok.Data', 'lombok.EqualsAndHashCode', 'lombok.NoArgsConstructor', 'javax.persistence.Column', 'javax.persistence.Entity', 'javax.persistence.GeneratedValue', 'javax.persistence.GenerationType', 'javax.persistence.Id', 'javax.persistence.OneToOne', 'javax.persistence.Table', 'java.time.Instant'] |
| 概述说明 | Java实体类Company，继承UserDateAudit，包含id、name、catchPhrase、bs字段，与User一对一关联，使用Lombok注解简化代码。 |

# 说明

这是一个名为Company的Java类，继承自UserDateAudit类，用于表示公司实体。该类使用JPA注解标记为数据库实体，对应表名为company。包含id、name、catchPhrase和bs字段，其中id为主键且自增。与User类有一对一关系。提供了无参构造器和带参构造器。重写了equals和hashCode方法，并继承了父类的审计字段（创建人、更新人、创建时间、更新时间），但这些字段都被@JsonIgnore标记以避免序列化。类上使用了Lombok注解简化代码。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| Company | class | Java实体类Company，继承UserDateAudit，包含id、name、catchPhrase、bs字段，与User一对一关联，使用Lombok注解简化代码。 |



## 类 Company

|      |      |
|------|------|
| 访问范围 | @EqualsAndHashCode(callSuper = true);@Entity;@Data;@NoArgsConstructor;@Table(name = "company");public |
| 类型 | class |
| 名称 | Company |
| 说明 | Java实体类Company，继承UserDateAudit，包含id、name、catchPhrase、bs字段，与User一对一关联，使用Lombok注解简化代码。 |


### UML类图

```mermaid
classDiagram
    class UserDateAudit {
        <<Interface>>
        +Long getCreatedBy()
        +void setCreatedBy(Long createdBy)
        +Long getUpdatedBy()
        +void setUpdatedBy(Long updatedBy)
        +Instant getCreatedAt()
        +void setCreatedAt(Instant createdAt)
        +Instant getUpdatedAt()
        +void setUpdatedAt(Instant updatedAt)
    }

    class Company {
        -Long id
        -String name
        -String catchPhrase
        -String bs
        -User user
        +Company(String name, String catchPhrase, String bs)
        +Long getId()
        +void setId(Long id)
        +Long getCreatedBy()
        +void setCreatedBy(Long createdBy)
        +Long getUpdatedBy()
        +void setUpdatedBy(Long updatedBy)
        +Instant getCreatedAt()
        +void setCreatedAt(Instant createdAt)
        +Instant getUpdatedAt()
        +void setUpdatedAt(Instant updatedAt)
    }

    class User {
        // 关联关系占位
    }

    Company --|> UserDateAudit : 继承
    Company --> User : 1..1
```

类图描述：该图展示了一个公司管理系统中的核心实体关系。Company类继承自UserDateAudit接口，实现了审计字段的通用管理，包含id、名称、标语等基础属性，并通过一对一关联与User类建立关系。所有审计字段方法均标注@JsonIgnore，表明这些字段不参与JSON序列化。类结构体现了JPA实体与审计功能的典型结合方式。


### 内部方法调用关系图

```mermaid
graph TD
    A["类Company"]
    B["继承: UserDateAudit"]
    C["注解: @Entity @Data @NoArgsConstructor"]
    D["表映射: @Table(name='company')"]
    E["属性: Long id @Id"]
    F["属性: String name @Column"]
    G["属性: String catchPhrase @Column"]
    H["属性: String bs @Column"]
    I["关联: User user @OneToOne"]
    J["构造方法: Company(String name, String catchPhrase, String bs)"]
    K["方法: getId/setId @JsonIgnore"]
    L["重写方法: getCreatedBy/setCreatedBy @JsonIgnore"]
    M["重写方法: getUpdatedBy/setUpdatedBy @JsonIgnore"]
    N["重写方法: getCreatedAt/setCreatedAt @JsonIgnore"]
    O["重写方法: getUpdatedAt/setUpdatedAt @JsonIgnore"]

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
```

该流程图展示了Company类的完整结构，包括其继承关系、JPA实体注解、数据库表映射、字段属性定义以及与User的关联关系。特别突出了@JsonIgnore标注的方法和从UserDateAudit继承的审计字段重写方法，体现了该实体类同时具备数据持久化和JSON序列化控制的特性。所有箭头清晰地表示了类成员与类主体的从属关系。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| user | User | 一对一关联，由User的company属性维护关联关系。 |
| name | String | 数据库字段映射：name列对应私有字符串变量name。 |
| serialVersionUID = 1L | long | 声明一个静态不可变的序列化版本号1L，用于类版本控制。 |
| catchPhrase | String | 数据库字段映射：私有字符串类型变量catchPhrase对应表中列名catch_phrase。 |
| id | Long | 实体类主键字段，使用自增策略生成唯一ID。 |
| bs | String | 数据库表字段映射，列名"bs"，类型String，私有变量bs。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| setCreatedAt | void | 忽略JSON序列化的createdAt属性设置方法，调用父类实现。 |
| setId | void | 设置对象ID的方法，将参数id赋值给当前对象的id属性。 |
| getCreatedBy | Long | 忽略JSON序列化的创建者ID获取方法，直接调用父类实现。 |
| getId | Long | 忽略JSON序列化的ID获取方法，返回长整型ID。 |
| setUpdatedBy | void | 该方法使用@JsonIgnore注解忽略JSON序列化，重写setUpdatedBy方法并调用父类实现。 |
| getCreatedAt | Instant | 忽略JSON序列化的创建时间方法，直接返回父类值。 |
| setCreatedBy | void | 忽略JSON序列化的创建者设置方法，调用父类实现。 |
| getUpdatedBy | Long | 忽略JSON序列化的更新者ID获取方法，直接调用父类实现。 |
| getUpdatedAt | Instant | 忽略JSON序列化的更新时间方法，直接返回父类值。 |
| setUpdatedAt | void | 忽略JSON序列化的更新时间设置方法，调用父类实现。 |




