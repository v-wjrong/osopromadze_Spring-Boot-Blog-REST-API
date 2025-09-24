# 基础信息

|      |      |
|------|------|
| 名称 | AccessDeniedException |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/exception/AccessDeniedException.java |
| 包名 | com.sopromadze.blogapi.exception |
| 依赖项 | ['com.sopromadze.blogapi.payload.ApiResponse', 'org.springframework.http.HttpStatus', 'org.springframework.web.bind.annotation.ResponseStatus'] |
| 概述说明 | 定义了一个AccessDeniedException异常类，继承RuntimeException，包含ApiResponse和message属性，提供多种构造方法，标记为HTTP 401状态。 |

# 说明

这是一个自定义的AccessDeniedException异常类，继承自RuntimeException。它使用了@ResponseStatus注解，当抛出该异常时会返回HTTP 401未授权状态码。类中包含两个主要属性：apiResponse和message，分别用于存储API响应信息和异常消息。提供了三个构造函数：一个接收ApiResponse参数，一个接收String消息参数，以及一个同时接收消息和Throwable原因的构造函数。同时提供了这些属性的getter和setter方法。该类主要用于处理访问被拒绝时的异常情况。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| AccessDeniedException | class | 定义了一个AccessDeniedException异常类，继承RuntimeException，包含ApiResponse和message属性，提供多种构造方法，用于处理未授权访问。 |



## 类 AccessDeniedException

|      |      |
|------|------|
| 访问范围 | @ResponseStatus(code = HttpStatus.UNAUTHORIZED);public |
| 类型 | class |
| 名称 | AccessDeniedException |
| 说明 | 定义了一个AccessDeniedException异常类，继承RuntimeException，包含ApiResponse和message属性，提供多种构造方法，用于处理未授权访问。 |


### UML类图

```mermaid
classDiagram
    class AccessDeniedException {
        -ApiResponse apiResponse
        -String message
        -static long serialVersionUID
        +AccessDeniedException(ApiResponse apiResponse)
        +AccessDeniedException(String message)
        +AccessDeniedException(String message, Throwable cause)
        +ApiResponse getApiResponse()
        +void setApiResponse(ApiResponse apiResponse)
        +String getMessage()
        +void setMessage(String message)
    }

    class ApiResponse {
        <<Interface>>
    }

    AccessDeniedException --> ApiResponse : 依赖
```

类图描述：AccessDeniedException 是一个自定义运行时异常类，继承自 RuntimeException，用于处理未授权访问场景。它包含两个主要私有字段：ApiResponse 接口类型的 apiResponse 和 String 类型的 message，以及一个静态序列化ID。提供三种构造方法，分别接受ApiResponse、String或String+Throwable参数。通过getter/setter方法管理字段访问，与ApiResponse接口存在依赖关系。


### 内部方法调用关系图

```mermaid
graph TD
    A["类AccessDeniedException"]
    B["注解: @ResponseStatus(code=HttpStatus.UNAUTHORIZED)"]
    C["属性: serialVersionUID = 1L"]
    D["属性: ApiResponse apiResponse"]
    E["属性: String message"]
    F["构造方法: AccessDeniedException(ApiResponse)"]
    G["构造方法: AccessDeniedException(String)"]
    H["构造方法: AccessDeniedException(String, Throwable)"]
    I["方法: getApiResponse()"]
    J["方法: setApiResponse(ApiResponse)"]
    K["方法: getMessage()"]
    L["方法: setMessage(String)"]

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
```

该流程图展示了AccessDeniedException类的完整结构，包括类级别的注解、属性字段、三种重载构造方法以及四个成员方法。这个自定义异常类通过@ResponseStatus注解标记为HTTP 401未授权状态，提供两种异常信息存储方式（直接字符串或ApiResponse对象），并遵循Java异常处理规范。流程图清晰呈现了类成员之间的层级关系，特别突出了构造方法重载和属性访问器的设计。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| message | String | 声明一个私有字符串变量message。 |
| apiResponse | ApiResponse | 私有变量apiResponse，类型为ApiResponse。 |
| serialVersionUID = 1L | long | 声明一个私有静态不可变的序列化版本号，值为1L。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getApiResponse | ApiResponse | 获取apiResponse的方法，返回ApiResponse对象。 |
| setApiResponse | void | 设置API响应对象的方法，将传入的apiResponse赋值给当前对象的apiResponse属性。 |
| getMessage | String | 这是一个Java方法，返回字符串类型的message变量值。 |
| setMessage | void | 设置消息内容的方法，将输入字符串赋值给类的message成员变量。 |




