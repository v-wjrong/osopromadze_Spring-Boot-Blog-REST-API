# 基础信息

|      |      |
|------|------|
| 名称 | SignUpRequest |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/SignUpRequest.java |
| 包名 | com.sopromadze.blogapi.payload |
| 依赖项 | ['lombok.Data', 'javax.validation.constraints.Email', 'javax.validation.constraints.NotBlank', 'javax.validation.constraints.Size'] |
| 概述说明 | 注册请求类，包含姓名、用户名、邮箱和密码字段，均有非空和长度校验，邮箱需符合格式。 |

# 说明

这是一个用户注册请求的数据模型类，包含五个必填字段。名字和姓氏字段要求非空且长度在4到40个字符之间。用户名要求非空且长度在3到15个字符之间。邮箱字段要求非空且符合邮箱格式，最大长度为40个字符。密码字段要求非空且长度在6到20个字符之间。所有字段都通过注解进行了验证约束。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| SignUpRequest | class | 注册请求类，包含姓名、用户名、邮箱和密码字段，均需非空且符合长度和格式要求。 |



## 类 SignUpRequest

|      |      |
|------|------|
| 访问范围 | @Data;public |
| 类型 | class |
| 名称 | SignUpRequest |
| 说明 | 注册请求类，包含姓名、用户名、邮箱和密码字段，均需非空且符合长度和格式要求。 |


### UML类图

```mermaid
classDiagram
    class SignUpRequest {
        -String firstName
        -String lastName
        -String username
        -String email
        -String password
        +String getFirstName()
        +void setFirstName(String firstName)
        +String getLastName()
        +void setLastName(String lastName)
        +String getUsername()
        +void setUsername(String username)
        +String getEmail()
        +void setEmail(String email)
        +String getPassword()
        +void setPassword(String password)
    }
```

这段代码定义了一个名为SignUpRequest的类，用于处理用户注册请求。该类包含五个私有字符串字段：firstName、lastName、username、email和password，每个字段都有相应的getter和setter方法（由Lombok的@Data注解自动生成）。字段上使用了JSR 303验证注解，如@NotBlank、@Size和@Email，用于确保输入数据的有效性。这个类主要用于在用户注册时接收和验证前端提交的表单数据。


### 内部方法调用关系图

```mermaid
graph TD
    A["类SignUpRequest"]
    B["属性: @NotBlank @Size String firstName"]
    C["属性: @NotBlank @Size String lastName"]
    D["属性: @NotBlank @Size String username"]
    E["属性: @NotBlank @Size @Email String email"]
    F["属性: @NotBlank @Size String password"]
    G["Lombok注解: @Data"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A -.-> G
```

该流程图展示了SignUpRequest类的结构，包含5个用注解校验的字符串属性和一个Lombok的@Data注解。每个属性都有特定的校验规则：@NotBlank确保非空，@Size限制长度范围，email属性额外有@Email格式校验。@Data注解自动生成getter/setter等方法。整个类用于封装用户注册请求数据，通过注解实现基础数据校验功能，简化了表单验证的代码量。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| firstName | String | 字段firstName：非空字符串，长度限制4到40字符。 |
| email | String | 验证邮箱字段：非空、长度不超过40、符合邮箱格式。 |
| password | String | 密码字段要求：非空且长度6到20字符。 |
| username | String | 用户名限制：非空且长度3-15字符。 |
| lastName | String | 字段lastName要求非空且长度在4到40字符之间。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|




