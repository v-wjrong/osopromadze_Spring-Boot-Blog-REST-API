# 基础信息

|      |      |
|------|------|
| 名称 | UserSummary |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/UserSummary.java |
| 包名 | com.sopromadze.blogapi.payload |
| 依赖项 | ['lombok.AllArgsConstructor', 'lombok.Data'] |
| 概述说明 | UserSummary类包含用户ID、用户名、姓氏和名字字段，使用Lombok注解简化代码。 |

# 说明

这是一个名为UserSummary的Java类，使用了Lombok库的@Data和@AllArgsConstructor注解。类中包含四个私有属性：id（Long类型）、username（String类型）、firstName（String类型）和lastName（String类型）。这些注解会自动生成getter、setter、equals、hashCode、toString方法以及全参数构造函数。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| UserSummary | class | UserSummary类包含用户ID、用户名、姓氏和名字的字段，使用Lombok注解简化代码。 |



## 类 UserSummary

|      |      |
|------|------|
| 访问范围 | @Data;@AllArgsConstructor;public |
| 类型 | class |
| 名称 | UserSummary |
| 说明 | UserSummary类包含用户ID、用户名、姓氏和名字的字段，使用Lombok注解简化代码。 |


### UML类图

```mermaid
classDiagram
    class UserSummary {
        -Long id
        -String username
        -String firstName
        -String lastName
        <<Data>>
        <<AllArgsConstructor>>
    }
```

这段代码定义了一个名为UserSummary的类，使用了Lombok的@Data和@AllArgsConstructor注解。该类包含四个私有字段：id（Long类型）、username（String类型）、firstName（String类型）和lastName（String类型）。@Data注解会自动生成getter、setter、equals、hashCode和toString方法，而@AllArgsConstructor会生成一个包含所有字段的构造函数。这个类通常用于表示用户摘要信息，适合在DTO（数据传输对象）场景中使用。


### 内部方法调用关系图

```mermaid
graph TD
    A["类UserSummary"]
    B["属性: Long id"]
    C["属性: String username"]
    D["属性: String firstName"]
    E["属性: String lastName"]
    F["Lombok注解: @Data"]
    G["Lombok注解: @AllArgsConstructor"]

    A --> B
    A --> C
    A --> D
    A --> E
    A -.-> F
    A -.-> G
```

该流程图展示了`UserSummary`类的结构，包含四个私有属性（id、username、firstName、lastName）和两个Lombok注解（@Data和@AllArgsConstructor）。@Data注解自动生成getter、setter、equals、hashCode和toString方法，@AllArgsConstructor生成全参数构造函数。图中用实线箭头表示类与属性的直接关联，虚线箭头表示类与注解的间接关联。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| username | String | 声明一个私有字符串变量username。 |
| id | Long | 私有长整型ID字段。 |
| firstName | String | 声明一个私有字符串变量firstName。 |
| lastName | String | 声明一个私有字符串变量lastName。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|




