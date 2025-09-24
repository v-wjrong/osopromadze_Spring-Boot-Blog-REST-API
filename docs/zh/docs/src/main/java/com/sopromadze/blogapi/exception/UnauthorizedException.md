# 基础信息

|      |      |
|------|------|
| 名称 | UnauthorizedException |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/exception/UnauthorizedException.java |
| 包名 | com.sopromadze.blogapi.exception |
| 依赖项 | ['com.sopromadze.blogapi.payload.ApiResponse', 'org.springframework.http.HttpStatus', 'org.springframework.web.bind.annotation.ResponseStatus'] |
| 概述说明 | 定义了一个未授权异常类，继承RuntimeException，包含ApiResponse和message属性，提供多种构造方法和访问器。 |

# 说明

这是一个名为UnauthorizedException的自定义运行时异常类，继承自RuntimeException。它用于表示HTTP 401未授权状态，通过@ResponseStatus注解标记。类中包含两个主要属性：ApiResponse类型的apiResponse和String类型的message。提供了三种构造方法：接受ApiResponse参数、接受message字符串参数、以及同时接受message和Throwable参数的构造方法。同时提供了这些属性的getter和setter方法。序列化版本ID为1L。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| UnauthorizedException | class | UnauthorizedException类表示未授权异常，继承RuntimeException，包含ApiResponse和message属性，提供多种构造方法及getter/setter。 |



## 类 UnauthorizedException

|      |      |
|------|------|
| 访问范围 | @ResponseStatus(code = HttpStatus.UNAUTHORIZED);public |
| 类型 | class |
| 名称 | UnauthorizedException |
| 说明 | UnauthorizedException类表示未授权异常，继承RuntimeException，包含ApiResponse和message属性，提供多种构造方法及getter/setter。 |


### UML类图

```mermaid
classDiagram
    class UnauthorizedException {
        -ApiResponse apiResponse
        -String message
        +UnauthorizedException(ApiResponse apiResponse)
        +UnauthorizedException(String message)
        +UnauthorizedException(String message, Throwable cause)
        +ApiResponse getApiResponse()
        +void setApiResponse(ApiResponse apiResponse)
        +String getMessage()
        +void setMessage(String message)
    }
    class ApiResponse {
        <<Interface>>
    }
    UnauthorizedException --> ApiResponse : 包含
```

这段代码定义了一个`UnauthorizedException`类，继承自`RuntimeException`，用于处理未授权异常。它包含两个主要属性：`ApiResponse`接口类型的`apiResponse`和字符串类型的`message`，提供了三种构造方法以及对应的getter和setter方法。类图展示了`UnauthorizedException`与`ApiResponse`之间的依赖关系，前者包含后者作为其成员变量。


### 内部方法调用关系图

```mermaid
graph TD
    A["类UnauthorizedException"]
    B["注解: @ResponseStatus(code=HttpStatus.UNAUTHORIZED)"]
    C["属性: serialVersionUID = 1L"]
    D["属性: ApiResponse apiResponse"]
    E["属性: String message"]
    F["构造方法: UnauthorizedException(ApiResponse)"]
    G["构造方法: UnauthorizedException(String)"]
    H["构造方法: UnauthorizedException(String, Throwable)"]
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

该流程图展示了UnauthorizedException类的完整结构，这是一个继承自RuntimeException的自定义异常类。类包含三个属性（包括一个静态常量）、三个重载构造方法（分别接收ApiResponse、String或String+Throwable参数）以及四个标准getter/setter方法。通过@ResponseStatus注解标记该类在Spring框架中触发时会返回401未授权状态码。流程图清晰呈现了异常类的核心功能和数据封装方式。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| message | String | 声明一个私有字符串变量message。 |
| apiResponse | ApiResponse | 私有变量apiResponse，类型为ApiResponse。 |
| serialVersionUID = 1L | long | 定义了一个私有静态不可变的序列化版本ID，值为1L。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| setApiResponse | void | 设置API响应对象的方法，将传入的apiResponse赋值给当前对象的apiResponse属性。 |
| getApiResponse | ApiResponse | 方法返回apiResponse对象。 |
| getMessage | String | 这是一个Java方法，返回字符串类型的message变量值。 |
| setMessage | void | 设置消息内容的方法，将输入字符串赋值给类的message成员变量。 |




