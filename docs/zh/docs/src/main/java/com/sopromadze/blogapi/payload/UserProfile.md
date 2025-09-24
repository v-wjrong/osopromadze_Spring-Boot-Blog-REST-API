# 基础信息

|      |      |
|------|------|
| 名称 | UserProfile |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/UserProfile.java |
| 包名 | com.sopromadze.blogapi.payload |
| 依赖项 | ['com.sopromadze.blogapi.model.user.Address', 'com.sopromadze.blogapi.model.user.Company', 'lombok.AllArgsConstructor', 'lombok.Data', 'lombok.NoArgsConstructor', 'java.time.Instant'] |
| 概述说明 | UserProfile类包含用户ID、用户名、姓名、加入时间、邮箱、地址、电话、网站、公司信息和帖子数量等字段。 |

# 说明

这是一个名为UserProfile的Java类，用于表示用户个人资料信息。该类包含多个字段：唯一标识id、用户名username、名字firstName、姓氏lastName、加入时间joinedAt、电子邮件email、地址address对象、电话号码phone、个人网站website、所属公司company对象以及发帖数量postCount。类使用了Lombok库的@Data注解自动生成getter/setter方法，同时提供了全参数和无参数的构造函数注解。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| UserProfile | class | UserProfile类包含用户ID、姓名、用户名、邮箱、地址、电话、网站、公司信息、加入时间和帖子数量等字段。 |



## 类 UserProfile

|      |      |
|------|------|
| 访问范围 | @Data;@AllArgsConstructor;@NoArgsConstructor;public |
| 类型 | class |
| 名称 | UserProfile |
| 说明 | UserProfile类包含用户ID、姓名、用户名、邮箱、地址、电话、网站、公司信息、加入时间和帖子数量等字段。 |


### UML类图

```mermaid
classDiagram
    class UserProfile {
        -Long id
        -String username
        -String firstName
        -String lastName
        -Instant joinedAt
        -String email
        -Address address
        -String phone
        -String website
        -Company company
        -Long postCount
        +UserProfile()
        +UserProfile(Long, String, String, String, Instant, String, Address, String, String, Company, Long)
        // Lombok自动生成getter/setter/equals/hashCode/toString
    }

    class Address {
        <<未定义细节>>
    }

    class Company {
        <<未定义细节>>
    }

    UserProfile --> Address : 包含
    UserProfile --> Company : 包含
```

这段类图展示了`UserProfile`实体类结构，包含11个私有字段（如用户ID、姓名、联系方式等）和两个构造器，通过Lombok注解自动生成标准方法。该类聚合了`Address`和`Company`组件类，形成用户档案的完整数据结构，适用于存储用户社交资料或业务系统账户信息。图中虚线框表示关联类未在此定义具体属性。


### 内部方法调用关系图

```mermaid
graph TD
    A["类UserProfile"]
    B["属性: Long id"]
    C["属性: String username"]
    D["属性: String firstName"]
    E["属性: String lastName"]
    F["属性: Instant joinedAt"]
    G["属性: String email"]
    H["属性: Address address"]
    I["属性: String phone"]
    J["属性: String website"]
    K["属性: Company company"]
    L["属性: Long postCount"]
    M["Lombok注解: @Data"]
    N["Lombok注解: @AllArgsConstructor"]
    O["Lombok注解: @NoArgsConstructor"]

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
    A -.-> M
    A -.-> N
    A -.-> O
```

该流程图展示了UserProfile类的完整结构，包含12个私有属性和3个Lombok注解。@Data注解自动生成getter/setter/equals等方法，@AllArgsConstructor和@NoArgsConstructor分别生成全参和无参构造方法。所有属性均通过标准箭头连接，Lombok注解用虚线箭头表示其修饰关系，清晰呈现了用户配置实体的数据结构。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| id | Long | 私有长整型ID字段。 |
| lastName | String | 私有字符串类型变量lastName |
| phone | String | 私有字符串类型变量phone。 |
| company | Company | 私有成员变量company，类型为Company。 |
| postCount | Long | 定义了一个长整型私有变量postCount，用于存储帖子数量。 |
| address | Address | 私有地址对象。 |
| email | String | 声明一个私有字符串变量email。 |
| firstName | String | 声明一个私有字符串变量firstName。 |
| joinedAt | Instant | 私有成员变量，类型为Instant，表示加入时间。 |
| website | String | 声明一个私有字符串变量website。 |
| username | String | 声明一个私有字符串变量username。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|




