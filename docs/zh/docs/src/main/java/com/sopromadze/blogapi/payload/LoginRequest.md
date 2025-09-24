# 基础信息

|      |      |
|------|------|
| 名称 | LoginRequest |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/LoginRequest.java |
| 包名 | com.sopromadze.blogapi.payload |
| 依赖项 | ['lombok.Data', 'javax.validation.constraints.NotBlank'] |
| 概述说明 | 登录请求类，包含用户名或邮箱和密码字段，均不可为空。 |

# 说明

该内容定义了一个名为LoginRequest的Java类，用于处理登录请求数据。类中包含两个必填字段：usernameOrEmail表示用户名或邮箱地址，password表示密码。两个字段都使用了@NotBlank注解，确保输入值不能为空或仅包含空白字符。类级别使用了@Data注解，表明这是一个自动生成getter、setter等方法的POJO类。整个结构简洁地描述了登录功能所需的基本数据模型。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| LoginRequest | class | 登录请求类，包含用户名或邮箱和密码字段，均不可为空。 |



## 类 LoginRequest

|      |      |
|------|------|
| 访问范围 | @Data;public |
| 类型 | class |
| 名称 | LoginRequest |
| 说明 | 登录请求类，包含用户名或邮箱和密码字段，均不可为空。 |


### UML类图

```mermaid
classDiagram
    class LoginRequest {
        -String usernameOrEmail
        -String password
        +String getUsernameOrEmail()
        +void setUsernameOrEmail(String usernameOrEmail)
        +String getPassword()
        +void setPassword(String password)
        +boolean equals(Object o)
        +int hashCode()
        +String toString()
    }
    <<Data>> LoginRequest
```

这段代码定义了一个名为`LoginRequest`的数据传输对象（DTO），使用Lombok的`@Data`注解自动生成getter/setter、equals、hashCode和toString方法。类包含两个私有字段：`usernameOrEmail`和`password`，分别用`@NotBlank`注解确保非空校验。该设计用于封装用户登录请求的凭证信息，适合在Spring等框架中作为控制器参数接收JSON数据。


### 内部方法调用关系图

```mermaid
graph TD
    A["类LoginRequest"]
    B["注解: @Data"]
    C["属性: @NotBlank String usernameOrEmail"]
    D["属性: @NotBlank String password"]
    
    A --> B
    A --> C
    A --> D
```

该流程图展示了`LoginRequest`类的结构，它是一个使用Lombok的`@Data`注解的POJO类，包含两个带有`@NotBlank`验证注解的字符串属性：`usernameOrEmail`和`password`。`@Data`注解会自动生成getter、setter、toString等方法，而`@NotBlank`确保字段值非空且非纯空格。整个类用于封装用户登录请求的凭证数据。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| password | String | 密码字段，非空验证。 |
| usernameOrEmail | String | 字段usernameOrEmail不能为空，用于存储用户名或邮箱。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|




