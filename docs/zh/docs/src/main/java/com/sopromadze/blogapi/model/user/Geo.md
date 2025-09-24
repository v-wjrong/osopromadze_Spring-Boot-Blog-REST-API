# 基础信息

|      |      |
|------|------|
| 名称 | Geo |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/user/Geo.java |
| 包名 | com.sopromadze.blogapi.model.user |
| 依赖项 | ['com.fasterxml.jackson.annotation.JsonIgnore', 'com.sopromadze.blogapi.model.audit.UserDateAudit', 'lombok.Data', 'lombok.EqualsAndHashCode', 'lombok.NoArgsConstructor', 'javax.persistence.Column', 'javax.persistence.Entity', 'javax.persistence.GeneratedValue', 'javax.persistence.GenerationType', 'javax.persistence.Id', 'javax.persistence.OneToOne', 'javax.persistence.Table', 'java.time.Instant'] |
| 概述说明 | Geo实体类继承UserDateAudit，包含经纬度字段，与Address一对一关联，使用JPA注解进行ORM映射，忽略审计字段的JSON序列化。 |

# 说明

这是一个名为Geo的Java实体类，继承自UserDateAudit类，用于表示地理位置信息。该类使用Lombok注解简化代码，包含id、纬度lat和经度lng字段，其中id是自增主键。Geo与Address是一对一关系，通过address字段关联。类中重写了父类的审计字段方法（创建人、更新人、创建时间、更新时间），并用@JsonIgnore忽略这些字段的序列化。提供了无参构造器和带经纬度的构造器。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| Geo | class | Geo实体类继承UserDateAudit，包含经纬度字段(lat,lng)，与Address一对一关联，使用JPA注解实现ORM映射，忽略审计字段的JSON序列化。 |



## 类 Geo

|      |      |
|------|------|
| 访问范围 | @EqualsAndHashCode(callSuper = true);@Entity;@Data;@NoArgsConstructor;@Table(name = "geo");public |
| 类型 | class |
| 名称 | Geo |
| 说明 | Geo实体类继承UserDateAudit，包含经纬度字段(lat,lng)，与Address一对一关联，使用JPA注解实现ORM映射，忽略审计字段的JSON序列化。 |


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
        -Long id
        -String lat
        -String lng
        -Address address
        +Geo(String lat, String lng)
        +Long getCreatedBy()
        +void setCreatedBy(Long createdBy)
        +Long getUpdatedBy()
        +void setUpdatedBy(Long updatedBy)
        +Instant getCreatedAt()
        +void setCreatedAt(Instant createdAt)
        +Instant getUpdatedAt()
        +void setUpdatedAt(Instant updatedAt)
    }

    class Address {
        // Address类未完全定义，仅展示关系
    }

    Geo --|> UserDateAudit : 继承
    Geo --> Address : 1对1关联
```

这段代码定义了一个Geo实体类，继承自UserDateAudit接口，包含地理位置信息(lat/lng)并与Address类形成一对一关联。Geo类通过Lombok注解实现了数据对象的基本功能，同时重写了UserDateAudit接口的审计字段访问方法，并用@JsonIgnore忽略这些字段的JSON序列化。类图清晰地展示了继承关系和类间关联。


### 内部方法调用关系图

```mermaid
graph TD
    A["类Geo"]
    B["继承: UserDateAudit"]
    C["注解: @Entity @Data @NoArgsConstructor"]
    D["表映射: @Table(name='geo')"]
    E["属性: Long id"]
    F["属性: String lat"]
    G["属性: String lng"]
    H["关联: Address address"]
    I["构造方法: Geo(String lat, String lng)"]
    J["方法组: 重写UserDateAudit的审计字段方法"]

    A -->|继承| B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    A -.-> J
    J --> K["getCreatedBy/setCreatedBy"]
    J --> L["getUpdatedBy/setUpdatedBy"]
    J --> M["getCreatedAt/setCreatedAt"]
    J --> N["getUpdatedAt/setUpdatedAt"]
```

该流程图展示了Geo类的完整结构，这是一个使用Lombok注解和JPA规范的实体类。核心部分包括：继承UserDateAudit基类获得审计字段、通过@Entity声明持久化实体、包含经纬度基础属性(lat/lng)和与Address的一对一关联。特别突出了对父类审计字段方法的重写逻辑，所有重写方法均添加了@JsonIgnore注解以避免序列化。类结构清晰体现了JPA实体与审计功能的结合设计。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| lat | String | 数据库表字段映射：lat列对应String类型的lat变量。 |
| id | Long | 忽略JSON序列化的自增主键ID字段。 |
| address | Address | 这段代码定义了一个一对一关联关系，Address实体通过geo属性反向映射到当前实体。 |
| lng | String | 数据库表字段映射：lng对应私有字符串类型变量。 |
| serialVersionUID = 1L | long | 声明一个私有静态不可变的序列化版本号1L，用于类版本控制。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getUpdatedBy | Long | 忽略JSON序列化的更新者ID获取方法，直接返回父类值。 |
| getCreatedAt | Instant | 忽略JSON序列化的创建时间方法，直接返回父类值。 |
| setCreatedAt | void | 忽略JSON序列化的setCreatedAt方法，调用父类方法设置创建时间。 |
| getUpdatedAt | Instant | 忽略JSON序列化的更新时间字段，直接返回父类值。 |
| setUpdatedAt | void | 方法重写父类的setUpdatedAt，使用@JsonIgnore忽略JSON序列化，参数为Instant类型的updatedAt。 |
| setUpdatedBy | void | 忽略JSON序列化的更新者设置方法，直接调用父类实现。 |
| setCreatedBy | void | 忽略JSON序列化的createdBy字段设置方法，直接调用父类实现。 |
| getCreatedBy | Long | 忽略JSON序列化的创建者字段，直接返回父类值。 |




