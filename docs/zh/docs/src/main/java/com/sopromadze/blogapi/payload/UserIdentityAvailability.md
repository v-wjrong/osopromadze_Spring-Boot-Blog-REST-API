# 基础信息

|      |      |
|------|------|
| 名称 | UserIdentityAvailability |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/UserIdentityAvailability.java |
| 包名 | com.sopromadze.blogapi.payload |
| 依赖项 | ['lombok.AllArgsConstructor', 'lombok.Data'] |
| 概述说明 | 这是一个Java类UserIdentityAvailability，使用Lombok注解@Data和@AllArgsConstructor，包含一个布尔类型字段available表示可用性。 |

# 说明

这是一个名为UserIdentityAvailability的Java类，使用Lombok库的@Data和@AllArgsConstructor注解。类中包含一个布尔类型的available字段，表示用户身份是否可用。@Data注解自动生成getter、setter、toString等方法，@AllArgsConstructor生成全参构造函数。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| UserIdentityAvailability | class | 类UserIdentityAvailability用@Data和@AllArgsConstructor注解，包含一个布尔类型字段available，表示用户身份可用性。 |



## 类 UserIdentityAvailability

|      |      |
|------|------|
| 访问范围 | @Data;@AllArgsConstructor;public |
| 类型 | class |
| 名称 | UserIdentityAvailability |
| 说明 | 类UserIdentityAvailability用@Data和@AllArgsConstructor注解，包含一个布尔类型字段available，表示用户身份可用性。 |


### UML类图

```mermaid
classDiagram
    class UserIdentityAvailability {
        -Boolean available
        +UserIdentityAvailability(Boolean available)
        +Boolean getAvailable()
        +void setAvailable(Boolean available)
        +boolean equals(Object o)
        +int hashCode()
        +String toString()
    }
```

这段类图展示了一个简单的`UserIdentityAvailability`类，使用Lombok注解自动生成getter/setter、构造方法、equals/hashCode和toString方法。该类只有一个私有布尔类型字段`available`，用于表示用户身份可用性状态。通过@Data和@AllArgsConstructor注解，简化了Java样板代码的编写，使类结构更加简洁。


### 内部方法调用关系图

```mermaid
graph TD
    A["类UserIdentityAvailability"]
    B["注解: @Data"]
    C["注解: @AllArgsConstructor"]
    D["属性: Boolean available"]
    E["自动生成方法: getAvailable()"]
    F["自动生成方法: setAvailable()"]
    G["自动生成方法: equals()"]
    H["自动生成方法: hashCode()"]
    I["自动生成方法: toString()"]
    J["自动生成构造方法: UserIdentityAvailability(Boolean available)"]

    A --> B
    A --> C
    A --> D
    B --> E
    B --> F
    B --> G
    B --> H
    B --> I
    C --> J
```

这段代码定义了一个使用Lombok注解的UserIdentityAvailability类，通过@Data自动生成getter/setter、equals、hashCode和toString方法，@AllArgsConstructor生成全参构造方法。核心功能是封装一个Boolean类型的available属性，用于表示用户身份可用性状态。流程图展示了类结构与Lombok自动生成的方法关联关系。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| available | Boolean | 布尔类型字段available，表示可用状态。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|




