# 基础信息

|      |      |
|------|------|
| 名称 | JwtAuthenticationResponse |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/JwtAuthenticationResponse.java |
| 包名 | com.sopromadze.blogapi.payload |
| 依赖项 | ['lombok.Data'] |
| 概述说明 | JwtAuthenticationResponse类包含accessToken和tokenType字段，构造函数接收accessToken参数，tokenType默认值为Bearer。 |

# 说明

这是一个名为JwtAuthenticationResponse的Java类，用于封装JWT认证响应数据。该类包含两个字段：accessToken用于存储访问令牌字符串，tokenType默认值为"Bearer"表示令牌类型。类通过Lombok的@Data注解自动生成getter/setter等方法，并通过构造函数接收accessToken参数进行初始化。整个类结构简洁，专门用于传输JWT认证后的令牌信息。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| JwtAuthenticationResponse | class | JwtAuthenticationResponse类包含accessToken和tokenType字段，tokenType默认为Bearer，构造函数接收accessToken参数。 |



## 类 JwtAuthenticationResponse

|      |      |
|------|------|
| 访问范围 | @Data;public |
| 类型 | class |
| 名称 | JwtAuthenticationResponse |
| 说明 | JwtAuthenticationResponse类包含accessToken和tokenType字段，tokenType默认为Bearer，构造函数接收accessToken参数。 |


### UML类图

```mermaid
classDiagram
    class JwtAuthenticationResponse {
        -String accessToken
        -String tokenType = "Bearer"
        +JwtAuthenticationResponse(String accessToken)
        +String getAccessToken()
        +void setAccessToken(String accessToken)
        +String getTokenType()
        +void setTokenType(String tokenType)
    }
```

该类图展示了一个JWT认证响应类，包含两个私有字段：accessToken（访问令牌）和tokenType（令牌类型，默认值为"Bearer"）。通过Lombok的@Data注解自动生成getter/setter方法，并提供一个构造函数用于初始化accessToken。这个类主要用于封装JWT认证成功后返回给客户端的令牌数据，其中tokenType字段固定为Bearer类型，符合OAuth 2.0标准规范。


### 内部方法调用关系图

```mermaid
graph TD
    A["类JwtAuthenticationResponse"]
    B["属性: String accessToken"]
    C["属性: String tokenType = 'Bearer'"]
    D["构造方法: JwtAuthenticationResponse(String accessToken)"]
    E["Lombok注解: @Data生成getter/setter/equals等"]

    A --> B
    A --> C
    A --> D
    A -.-> E
```

该流程图展示了JwtAuthenticationResponse类的结构，包含两个字符串属性（accessToken和默认值为"Bearer"的tokenType），一个接收accessToken参数的构造函数，以及由Lombok的@Data注解自动生成的标准方法。类设计用于封装JWT认证响应数据，其中tokenType固定为Bearer类型，而accessToken通过构造函数动态注入。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| tokenType = "Bearer" | String | tokenType是一个私有字符串变量，初始值为"Bearer"。 |
| accessToken | String | 私有字符串变量accessToken，用于存储访问令牌。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|




