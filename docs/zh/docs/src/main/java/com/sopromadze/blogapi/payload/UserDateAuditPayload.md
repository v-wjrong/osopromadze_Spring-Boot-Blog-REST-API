# 基础信息

|      |      |
|------|------|
| 名称 | UserDateAuditPayload |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/UserDateAuditPayload.java |
| 包名 | com.sopromadze.blogapi.payload |
| 依赖项 | ['lombok.Data', 'lombok.EqualsAndHashCode'] |
| 概述说明 | 抽象类UserDateAuditPayload继承DateAuditPayload，包含创建者和更新者字段，使用Lombok注解自动生成equals、hashCode和getter/setter方法。 |

# 说明

该内容描述了一个名为UserDateAuditPayload的抽象Java类，继承自DateAuditPayload类。该类使用Lombok注解@Data自动生成getter、setter等方法，并通过@EqualsAndHashCode(callSuper = true)确保在生成equals和hashCode方法时包含父类属性。类中包含两个Long类型属性：createdBy和updatedBy，分别用于记录创建者和更新者的标识。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| UserDateAuditPayload | class | 抽象类UserDateAuditPayload继承DateAuditPayload，包含createdBy和updatedBy字段，使用Lombok注解自动生成equals、hashCode和数据方法。 |



## 类 UserDateAuditPayload

|      |      |
|------|------|
| 访问范围 | @EqualsAndHashCode(callSuper = true);@Data;public abstract |
| 类型 | class |
| 名称 | UserDateAuditPayload |
| 说明 | 抽象类UserDateAuditPayload继承DateAuditPayload，包含createdBy和updatedBy字段，使用Lombok注解自动生成equals、hashCode和数据方法。 |


### UML类图

```mermaid
classDiagram
    class DateAuditPayload {
        <<Abstract>>
    }
    
    class UserDateAuditPayload {
        <<Abstract>>
        -Long createdBy
        -Long updatedBy
    }
    
    DateAuditPayload <|-- UserDateAuditPayload : 继承
```

这段类图展示了一个继承关系，其中抽象类`UserDateAuditPayload`继承自`DateAuditPayload`。`UserDateAuditPayload`添加了两个私有属性：`createdBy`和`updatedBy`，用于记录创建和更新操作的用户ID。由于使用了Lombok的`@Data`和`@EqualsAndHashCode`注解，该类会自动生成getter/setter、equals和hashCode等方法。通过`callSuper=true`配置，这些方法会考虑父类的字段。该设计常用于审计跟踪场景，扩展基础时间审计功能以包含用户操作信息。


### 内部方法调用关系图

```mermaid
graph TD
    A["抽象类UserDateAuditPayload"]
    B["继承自: DateAuditPayload"]
    C["属性: Long createdBy"]
    D["属性: Long updatedBy"]
    E["Lombok注解: @EqualsAndHashCode(callSuper=true)"]
    F["Lombok注解: @Data"]

    A -->|继承| B
    A --> C
    A --> D
    A -.-> E
    A -.-> F
```

该流程图展示了UserDateAuditPayload抽象类的结构，它继承自DateAuditPayload基类，包含createdBy和updatedBy两个Long类型属性，并使用Lombok的@Data注解自动生成getter/setter方法，@EqualsAndHashCode注解实现带父类字段的相等性比较。类设计用于记录实体创建和更新者的用户ID，是典型的审计跟踪功能实现。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| updatedBy | Long | 字段updatedBy为长整型，记录最后更新者ID。 |
| createdBy | Long | 私有长整型变量，记录创建者ID。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|




