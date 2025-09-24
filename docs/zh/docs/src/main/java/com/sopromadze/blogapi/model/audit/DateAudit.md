# 基础信息

|      |      |
|------|------|
| 名称 | DateAudit |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/audit/DateAudit.java |
| 包名 | com.sopromadze.blogapi.model.audit |
| 依赖项 | ['com.fasterxml.jackson.annotation.JsonIgnoreProperties', 'lombok.Data', 'org.springframework.data.annotation.CreatedDate', 'org.springframework.data.annotation.LastModifiedDate', 'org.springframework.data.jpa.domain.support.AuditingEntityListener', 'javax.persistence.Column', 'javax.persistence.EntityListeners', 'javax.persistence.MappedSuperclass', 'java.io.Serializable', 'java.time.Instant'] |
| 概述说明 | 抽象类DateAudit用于审计时间，包含不可更新的创建时间和可更新的修改时间，忽略JSON序列化中的这两个字段但允许反序列化。 |

# 说明

这是一个名为DateAudit的抽象Java类，用于实现实体审计功能。该类使用@MappedSuperclass注解表示作为其他实体的父类，包含两个审计字段：createdAt记录创建时间，使用@CreatedDate注解且不可更新；updatedAt记录最后修改时间，使用@LastModifiedDate注解。类实现了Serializable接口并定义了序列化ID。通过@EntityListeners启用审计监听，并使用@JsonIgnoreProperties在JSON序列化时忽略这两个字段的序列化（但允许反序列化）。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| DateAudit | class | 抽象类DateAudit用于审计时间，包含创建和更新时间字段，自动管理且不可更新创建时间，序列化支持，忽略JSON中的时间字段但允许获取。 |



## 类 DateAudit

|      |      |
|------|------|
| 访问范围 | @MappedSuperclass;@Data;@EntityListeners(AuditingEntityListener.class);@JsonIgnoreProperties(;		value = { "createdAt", "updatedAt" },;		allowGetters = true;);public abstract |
| 类型 | class |
| 名称 | DateAudit |
| 说明 | 抽象类DateAudit用于审计时间，包含创建和更新时间字段，自动管理且不可更新创建时间，序列化支持，忽略JSON中的时间字段但允许获取。 |


### UML类图

```mermaid
classDiagram
    class DateAudit {
        <<Abstract>>
        -Instant createdAt
        -Instant updatedAt
        +Serializable serialVersionUID
    }
    class AuditingEntityListener {
        <<Interface>>
    }
    DateAudit --|> Serializable : 实现
    DateAudit ..|> AuditingEntityListener : 监听
    class JsonIgnoreProperties {
        <<Annotation>>
    }
    DateAudit .. JsonIgnoreProperties : 标注
    class MappedSuperclass {
        <<Annotation>>
    }
    DateAudit .. MappedSuperclass : 标注
    class CreatedDate {
        <<Annotation>>
    }
    DateAudit .. CreatedDate : 标注
    class LastModifiedDate {
        <<Annotation>>
    }
    DateAudit .. LastModifiedDate : 标注
    class EntityListeners {
        <<Annotation>>
    }
    DateAudit .. EntityListeners : 标注
```

类图描述：
DateAudit是一个抽象基类，用于实现实体类的创建时间和更新时间自动审计功能。它通过@MappedSuperclass标注可被JPA实体继承，使用@EntityListeners绑定AuditingEntityListener实现审计字段自动填充。类中包含createdAt和updatedAt两个Instant类型字段，分别用@CreatedDate和@LastModifiedDate标注，并通过@JsonIgnoreProperties控制JSON序列化行为。该类实现了Serializable接口并定义了serialVersionUID字段以保证序列化兼容性。


### 内部方法调用关系图

```mermaid
graph TD
    A["抽象类DateAudit"]
    B["注解: @MappedSuperclass"]
    C["注解: @Data"]
    D["注解: @EntityListeners(AuditingEntityListener.class)"]
    E["注解: @JsonIgnoreProperties"]
    F["属性: private static long serialVersionUID"]
    G["属性: @CreatedDate Instant createdAt"]
    H["属性: @LastModifiedDate Instant updatedAt"]
    I["注解参数: value='createdAt,updatedAt'"]
    J["注解参数: allowGetters=true"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    E --> I
    E --> J
    G -->|"@Column nullable=false, updatable=false"| G
    H -->|"@Column nullable=false"| H
```

该流程图展示了DateAudit抽象类的核心结构和注解关系。类通过@MappedSuperclass标识为JPA实体基类，使用@Data自动生成getter/setter，并通过@EntityListeners实现审计功能。@JsonIgnoreProperties控制JSON序列化行为，两个Instant类型字段分别标记创建时间和更新时间，且通过@Column设置数据库约束条件。整体设计实现了实体类的审计追踪和序列化控制功能。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| serialVersionUID = 1L | long | 声明一个私有静态不可变的序列化版本号，初始值为1L。 |
| createdAt | Instant | 实体创建时间字段，不可为空且不可更新，类型为Instant。 |
| updatedAt | Instant | 实体类字段，使用@LastModifiedDate注解自动更新修改时间，@Column设置数据库列非空约束，Instant类型记录更新时间。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|




