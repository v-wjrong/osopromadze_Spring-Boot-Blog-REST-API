# 基础信息

|      |      |
|------|------|
| 名称 | ApiResponse |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/ApiResponse.java |
| 包名 | com.sopromadze.blogapi.payload |
| 依赖项 | ['com.fasterxml.jackson.annotation.JsonIgnore', 'com.fasterxml.jackson.annotation.JsonProperty', 'com.fasterxml.jackson.annotation.JsonPropertyOrder', 'lombok.Data', 'org.springframework.http.HttpStatus', 'java.io.Serializable'] |
| 概述说明 | 定义了一个名为ApiResponse的Java类，用于封装API响应数据，包含success、message和status字段，支持序列化。 |

# 说明

该内容描述了一个名为ApiResponse的Java类，用于封装API响应数据。类使用@Data注解自动生成getter/setter方法，并通过@JsonPropertyOrder指定JSON字段顺序。类包含三个主要属性：布尔类型的success表示操作是否成功，字符串类型的message存储响应消息，以及被@JsonIgnore忽略的HttpStatus类型status字段。类实现了Serializable接口并定义了serialVersionUID。提供了三个构造函数：无参构造、带success和message参数的构造、以及额外包含status参数的构造。整个类设计用于标准化API响应格式。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| ApiResponse | class | Java类ApiResponse用于API响应，包含success、message字段和隐藏的status字段，支持序列化。 |



## 类 ApiResponse

|      |      |
|------|------|
| 访问范围 | @Data;@JsonPropertyOrder({;		"success",;		"message";});public |
| 类型 | class |
| 名称 | ApiResponse |
| 说明 | Java类ApiResponse用于API响应，包含success、message字段和隐藏的status字段，支持序列化。 |


### UML类图

```mermaid
classDiagram
    class ApiResponse {
        <<Serializable>>
        -static Long serialVersionUID
        -Boolean success
        -String message
        -HttpStatus status
        +ApiResponse()
        +ApiResponse(Boolean success, String message)
        +ApiResponse(Boolean success, String message, HttpStatus httpStatus)
    }
    // ApiResponse实现了Serializable接口
    // 使用@JsonProperty标注JSON序列化字段，@JsonIgnore标注忽略序列化的字段
```

这段代码定义了一个名为ApiResponse的类，主要用于封装API的响应数据。该类实现了Serializable接口以支持序列化，包含三个主要字段：success表示操作是否成功，message存储响应消息，status保存HTTP状态码（但不参与序列化）。类提供了三个构造函数，分别支持不同参数组合的初始化方式。通过Lombok的@Data注解自动生成getter/setter等方法，简化了代码。


### 内部方法调用关系图

```mermaid
graph TD
    A["类ApiResponse"]
    B["静态属性: serialVersionUID"]
    C["实例属性: Boolean success"]
    D["实例属性: String message"]
    E["实例属性: HttpStatus status"]
    F["默认构造方法: ApiResponse()"]
    G["双参构造方法: ApiResponse(Boolean, String)"]
    H["三参构造方法: ApiResponse(Boolean, String, HttpStatus)"]
    I["Lombok注解: @Data"]
    J["JSON注解: @JsonPropertyOrder"]
    K["JSON注解: @JsonProperty"]
    L["JSON注解: @JsonIgnore"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A -.-> I
    A -.-> J
    C -.-> K
    D -.-> K
    B -.-> L
    E -.-> L
```

这段代码定义了一个名为ApiResponse的Java类，主要用于封装API的响应数据。类中包含三个主要属性：success表示操作是否成功，message存储响应消息，status记录HTTP状态码（但不序列化）。通过Lombok的@Data注解自动生成getter/setter方法，并使用Jackson注解控制JSON序列化行为。类提供了三个构造方法，支持不同粒度的初始化方式，其中status属性被@JsonIgnore标记以避免序列化。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| serialVersionUID = 7702134516418120340L | long | 忽略JSON序列化的静态长整型序列化ID。 |
| success | Boolean | 属性success，使用@JsonProperty注解映射JSON字段"success"，类型为Boolean。 |
| message | String | 定义了一个私有字符串变量message，使用JsonProperty注解标记为JSON属性"message"。 |
| status | HttpStatus | 忽略JSON序列化的HTTP状态字段。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|




