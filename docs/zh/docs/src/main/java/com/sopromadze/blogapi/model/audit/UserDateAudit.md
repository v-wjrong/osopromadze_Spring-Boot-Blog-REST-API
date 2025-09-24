# 基础信息

|      |      |
|------|------|
| 名称 | UserDateAudit |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/audit/UserDateAudit.java |
| 包名 | com.sopromadze.blogapi.model.audit |
| 依赖项 | ['com.fasterxml.jackson.annotation.JsonIgnoreProperties', 'lombok.Data', 'lombok.EqualsAndHashCode', 'org.springframework.data.annotation.CreatedBy', 'org.springframework.data.annotation.LastModifiedBy', 'javax.persistence.Column', 'javax.persistence.MappedSuperclass'] |
| 概述说明 | 抽象类UserDateAudit继承DateAudit，使用Lombok注解简化代码，包含创建者和更新者字段，忽略JSON序列化中的这两个字段但允许反序列化。 |

# 说明

这段代码定义了一个名为UserDateAudit的抽象类，继承自DateAudit类。它使用了Lombok注解@Data自动生成getter、setter等方法，并通过@EqualsAndHashCode确保包含父类字段的equals和hashCode方法。类上标注了@MappedSuperclass表示这是一个JPA实体基类。通过@JsonIgnoreProperties忽略createdBy和updatedBy字段的序列化，但允许反序列化。类中包含两个字段：createdBy和updatedBy，分别用@CreatedBy和@LastModifiedBy标注，表示创建和最后修改用户ID，其中createdBy字段设置为不可更新。该类实现了Serializable接口并定义了serialVersionUID。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| UserDateAudit | class | 抽象类UserDateAudit继承DateAudit，使用Lombok注解实现数据方法，包含创建和更新人字段，忽略部分JSON属性。 |



## 类 UserDateAudit

|      |      |
|------|------|
| 访问范围 | @EqualsAndHashCode(callSuper = true);@MappedSuperclass;@Data;@JsonIgnoreProperties(;		value = { "createdBY", "updatedBy" },;		allowGetters = true;);public abstract |
| 类型 | class |
| 名称 | UserDateAudit |
| 说明 | 抽象类UserDateAudit继承DateAudit，使用Lombok注解实现数据方法，包含创建和更新人字段，忽略部分JSON属性。 |


### UML类图

```mermaid
classDiagram
    class DateAudit {
        <<Abstract>>
        // 基础审计时间字段类
    }

    class UserDateAudit {
        <<Abstract>>
        -Long createdBy
        -Long updatedBy
        ~static final long serialVersionUID
        // 扩展用户操作审计功能
    }

    DateAudit <|-- UserDateAudit : 继承
    UserDateAudit --> "@CreatedBy" : 使用
    UserDateAudit --> "@LastModifiedBy" : 使用
```

类图描述：  
UserDateAudit是一个抽象类，继承自DateAudit基类，用于扩展用户操作审计功能。它包含createdBy和updatedBy两个私有字段，分别通过JPA的@CreatedBy和@LastModifiedBy注解实现创建者和修改者的自动记录。类上标注了Lombok的@Data、@EqualsAndHashCode等注解，并配置了JSON序列化规则。该设计实现了审计信息的标准化存储，适用于需要追踪操作人员的业务场景。


### 内部方法调用关系图

```mermaid
graph TD
    A["抽象类UserDateAudit"]
    B["继承自: DateAudit"]
    C["注解: @EqualsAndHashCode(callSuper=true)"]
    D["注解: @MappedSuperclass"]
    E["注解: @Data"]
    F["注解: @JsonIgnoreProperties"]
    G["属性: Long createdBy"]
    H["属性: Long updatedBy"]
    I["常量: serialVersionUID=1L"]

    A -->|继承| B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    G -->|注解| J["@CreatedBy"]
    G -->|注解| K["@Column(updatable=false)"]
    H -->|注解| L["@LastModifiedBy"]
```

该流程图展示了UserDateAudit抽象类的结构，它继承自DateAudit类，并包含两个审计字段createdBy和updatedBy。类上标注了Lombok的@Data、@EqualsAndHashCode注解，JPA的@MappedSuperclass注解，以及Jackson的@JsonIgnoreProperties注解。createdBy字段被标记为不可更新(@Column)且自动填充创建人(@CreatedBy)，updatedBy字段则标记为最后修改人(@LastModifiedBy)。整个类实现了序列化接口并定义了版本号serialVersionUID。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| createdBy | Long | 字段createdBy，类型Long，不可更新，记录创建者信息。 |
| serialVersionUID = 1L | long | 声明一个私有静态不可变的序列化版本号1L，用于类版本控制。 |
| updatedBy | Long | 字段updatedBy记录最后修改者ID，类型为Long。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|




