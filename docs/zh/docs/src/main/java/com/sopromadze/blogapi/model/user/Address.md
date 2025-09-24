# 基础信息

|      |      |
|------|------|
| 名称 | Address |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/user/Address.java |
| 包名 | com.sopromadze.blogapi.model.user |
| 依赖项 | ['com.fasterxml.jackson.annotation.JsonIgnore', 'com.sopromadze.blogapi.model.audit.UserDateAudit', 'lombok.AllArgsConstructor', 'lombok.Data', 'lombok.EqualsAndHashCode', 'lombok.NoArgsConstructor', 'javax.persistence.CascadeType', 'javax.persistence.Column', 'javax.persistence.Entity', 'javax.persistence.GeneratedValue', 'javax.persistence.GenerationType', 'javax.persistence.Id', 'javax.persistence.JoinColumn', 'javax.persistence.OneToOne', 'javax.persistence.Table', 'java.time.Instant'] |
| 概述说明 | 这是一个Java实体类Address，继承UserDateAudit，包含街道、套房、城市、邮编等字段，与Geo和User有一对一关系，使用Lombok简化代码，并忽略审计字段的JSON序列化。 |

# 说明

这是一个名为Address的Java实体类，继承自UserDateAudit类，用于表示地址信息。该类使用Lombok注解简化代码，包含id、街道、套房、城市、邮编等字段，并与Geo实体类建立一对一关联。同时与User实体类建立反向一对一关联。类中重写了多个父类方法并添加@JsonIgnore注解，避免序列化时暴露敏感信息。提供了无参构造器和带参构造器，用于创建地址对象。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| Address | class | Address类继承UserDateAudit，包含街道、套房、城市、邮编和地理信息字段，与User一对一关联，使用JPA注解进行ORM映射。 |



## 类 Address

|      |      |
|------|------|
| 访问范围 | @EqualsAndHashCode(callSuper = true);@Entity;@Data;@NoArgsConstructor;@Table(name = "address");public |
| 类型 | class |
| 名称 | Address |
| 说明 | Address类继承UserDateAudit，包含街道、套房、城市、邮编和地理信息字段，与User一对一关联，使用JPA注解进行ORM映射。 |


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

    class Geo {
        // Geo类未完全定义，仅作为关联引用
    }

    class User {
        // User类未完全定义，仅作为关联引用
    }

    class Address {
        -Long id
        -String street
        -String suite
        -String city
        -String zipcode
        -Geo geo
        -User user
        +Address(String street, String suite, String city, String zipcode, Geo geo)
        +Long getId()
        +String getStreet()
        +String getSuite()
        +String getCity()
        +String getZipcode()
        +Geo getGeo()
        +User getUser()
        // 以下方法继承自UserDateAudit并标记@JsonIgnore
        +Long getCreatedBy()
        +void setCreatedBy(Long createdBy)
        +Long getUpdatedBy()
        +void setUpdatedBy(Long updatedBy)
        +Instant getCreatedAt()
        +void setCreatedAt(Instant createdAt)
        +Instant getUpdatedAt()
        +void setUpdatedAt(Instant updatedAt)
    }

    Address --|> UserDateAudit : 继承
    Address --> Geo : 1对1关联
    Address --> User : 1对1反向关联
```

类图描述：Address类继承自UserDateAudit接口，包含地址基本信息字段（street、city等）和与Geo的一对一关联，同时与User类形成反向一对一关联。通过Lombok注解简化了getter/setter，并重写了UserDateAudit的审计字段方法，全部标记为@JsonIgnore以避免序列化。体现了JPA实体与审计功能的结合设计。


### 内部方法调用关系图

```mermaid
graph TD
    A["类Address"]
    B["继承: UserDateAudit"]
    C["注解: @Entity @Data"]
    D["属性: Long id"]
    E["属性: String street"]
    F["属性: String suite"]
    G["属性: String city"]
    H["属性: String zipcode"]
    I["关联: Geo geo"]
    J["关联: User user"]
    K["构造方法: Address(String, String, String, String, Geo)"]
    L["方法: Long getId()"]
    M["覆盖方法: getCreatedBy/setCreatedBy"]
    N["覆盖方法: getUpdatedBy/setUpdatedBy"]
    O["覆盖方法: getCreatedAt/setCreatedAt"]
    P["覆盖方法: getUpdatedAt/setUpdatedAt"]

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

该流程图展示了Address类的完整结构，它是一个继承UserDateAudit的JPA实体类。类中包含基础地址字段（street/suite/city/zipcode）、与Geo的一对一关联、反向关联User的映射，以及通过@JsonIgnore注解覆盖的审计字段访问方法。所有属性都标注了JPA持久化注解，并继承了父类的审计功能，体现了Spring Data JPA实体与Lombok注解的结合使用。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| user | User | 一对一映射关系，由User对象的address属性维护关联。 |
| zipcode | String | 数据库字段映射：zipcode对应私有字符串变量zipcode。 |
| id | Long | 代码定义了一个自增主键字段id，使用数据库自增策略生成。 |
| city | String | 数据库表字段映射：city对应私有字符串变量city。 |
| suite | String | 实体类字段suite，对应数据库列名suite，类型为String。 |
| street | String | 数据库表字段映射：street对应私有字符串变量street。 |
| geo | Geo | 一对一关联，级联所有操作，外键列为geo_id，关联Geo实体。 |
| serialVersionUID = 1L | long | 定义序列化版本UID为1L，确保类版本兼容性。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getId | Long | 忽略JSON序列化的ID获取方法。 |
| setUpdatedBy | void | 忽略JSON序列化的更新者设置方法，直接调用父类实现。 |
| getUpdatedBy | Long | 忽略JSON序列化的更新者ID获取方法，直接调用父类实现。 |
| setCreatedBy | void | 忽略JSON序列化的创建者设置方法，直接调用父类实现。 |
| getCreatedBy | Long | 代码片段使用@JsonIgnore注解忽略父类的getCreatedBy方法返回值，防止JSON序列化时包含该字段。 |
| getCreatedAt | Instant | 忽略JSON序列化的创建时间方法，直接返回父类值。 |
| setCreatedAt | void | 忽略JSON序列化的createdAt属性设置方法，调用父类实现。 |
| getUpdatedAt | Instant | 忽略JSON序列化的更新时间字段，直接返回父类值。 |
| setUpdatedAt | void | 代码片段定义了一个被@JsonIgnore注解标记的方法，重写了父类的setUpdatedAt方法，用于设置更新时间但不参与JSON序列化。 |




