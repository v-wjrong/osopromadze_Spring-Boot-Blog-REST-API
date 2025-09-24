# 基础信息

|      |      |
|------|------|
| 名称 | DateAuditPayload |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/DateAuditPayload.java |
| 包名 | com.sopromadze.blogapi.payload |
| 依赖项 | ['java.time.Instant'] |
| 概述说明 | 抽象类DateAuditPayload包含创建和更新时间字段及其getter和setter方法。 |

# 说明

这是一个名为DateAuditPayload的抽象类，用于记录时间审计信息。它包含两个核心属性：createdAt表示创建时间，updatedAt表示最后更新时间。两个属性均为Instant类型，分别通过getter和setter方法进行访问和修改。该类提供了基本的时间跟踪功能，可被其他类继承以实现具体的时间审计需求。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| DateAuditPayload | class | 抽象类DateAuditPayload包含创建时间和更新时间属性及其getter和setter方法。 |



## 类 DateAuditPayload

|      |      |
|------|------|
| 访问范围 | public abstract |
| 类型 | class |
| 名称 | DateAuditPayload |
| 说明 | 抽象类DateAuditPayload包含创建时间和更新时间属性及其getter和setter方法。 |


### UML类图

```mermaid
classDiagram
    class DateAuditPayload {
        <<Abstract>>
        -Instant createdAt
        -Instant updatedAt
        +Instant getCreatedAt()
        +void setCreatedAt(Instant createdAt)
        +Instant getUpdatedAt()
        +void setUpdatedAt(Instant updatedAt)
    }
```

该代码定义了一个抽象类`DateAuditPayload`，用于记录时间审计信息，包含创建时间(`createdAt`)和更新时间(`updatedAt`)两个私有属性，并提供了对应的getter和setter方法。类被标记为抽象类(`<<Abstract>>`)，表明需要子类继承实现具体功能，适用于需要跟踪对象创建和修改时间的场景。


### 内部方法调用关系图

```mermaid
graph TD
    A["抽象类DateAuditPayload"]
    B["属性: Instant createdAt"]
    C["属性: Instant updatedAt"]
    D["方法: getCreatedAt()"]
    E["方法: setCreatedAt(Instant)"]
    F["方法: getUpdatedAt()"]
    G["方法: setUpdatedAt(Instant)"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
```

这段代码定义了一个抽象类`DateAuditPayload`，包含两个`Instant`类型的属性`createdAt`和`updatedAt`，分别表示创建时间和更新时间。类中提供了四个方法：`getCreatedAt()`和`getUpdatedAt()`用于获取属性值，`setCreatedAt(Instant)`和`setUpdatedAt(Instant)`用于设置属性值。由于是抽象类，不能被直接实例化，主要用于其他类的继承。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| createdAt | Instant | 私有成员变量，类型为Instant，表示创建时间。 |
| updatedAt | Instant | 私有变量updatedAt，类型为Instant，表示更新时间戳。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getUpdatedAt | Instant | 获取更新时间的方法，返回Instant类型的updatedAt字段值。 |
| getCreatedAt | Instant | 获取创建时间的Instant对象。 |
| setCreatedAt | void | 设置创建时间的方法，参数为Instant类型，赋值给成员变量createdAt。 |
| setUpdatedAt | void | 这是一个Java方法，用于设置对象的updatedAt属性，参数为Instant类型的updatedAt。方法将传入的值赋给对象的成员变量。 |




