# 基础信息

|      |      |
|------|------|
| 名称 | BadRequestException |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/exception/BadRequestException.java |
| 包名 | com.sopromadze.blogapi.exception |
| 依赖项 | ['com.sopromadze.blogapi.payload.ApiResponse', 'org.springframework.http.HttpStatus', 'org.springframework.web.bind.annotation.ResponseStatus'] |
| 概述说明 | 这是一个自定义的BadRequestException类，继承自RuntimeException，用于处理HTTP 400错误请求。它包含一个ApiResponse对象和多个构造方法，支持传递错误消息和原因。 |

# 说明

该内容定义了一个名为BadRequestException的异常类，继承自RuntimeException。类上标注了@ResponseStatus(HttpStatus.BAD_REQUEST)，表示触发该异常时会返回400状态码。类中包含一个serialVersionUID字段和ApiResponse类型的apiResponse字段。提供了三个构造函数：一个接收ApiResponse参数，一个接收String消息参数，另一个接收String消息和Throwable原因参数。还包含一个获取apiResponse的getter方法。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| BadRequestException | class | BadRequestException是自定义运行时异常，标记为400错误，支持ApiResponse或消息字符串构造，可包含异常原因。 |



## 类 BadRequestException

|      |      |
|------|------|
| 访问范围 | @ResponseStatus(HttpStatus.BAD_REQUEST);public |
| 类型 | class |
| 名称 | BadRequestException |
| 说明 | BadRequestException是自定义运行时异常，标记为400错误，支持ApiResponse或消息字符串构造，可包含异常原因。 |


### UML类图

```mermaid
classDiagram
    class BadRequestException {
        -ApiResponse apiResponse
        -static long serialVersionUID
        +BadRequestException(ApiResponse apiResponse)
        +BadRequestException(String message)
        +BadRequestException(String message, Throwable cause)
        +ApiResponse getApiResponse()
    }
    class ApiResponse {
        <<Interface>>
    }
    BadRequestException --> ApiResponse : 包含
```

这段代码定义了一个BadRequestException类，它继承自RuntimeException，用于处理HTTP 400错误请求。该类包含一个ApiResponse接口类型的私有成员变量，提供了三种构造方法分别用于不同场景的异常创建，并提供了一个获取ApiResponse的方法。类图清晰地展示了BadRequestException与ApiResponse之间的依赖关系，体现了异常处理与API响应之间的关联性。


### 内部方法调用关系图

```mermaid
graph TD
    A["类BadRequestException"]
    B["注解: @ResponseStatus(HttpStatus.BAD_REQUEST)"]
    C["属性: serialVersionUID = 1L"]
    D["属性: ApiResponse apiResponse"]
    E["构造方法: BadRequestException(ApiResponse)"]
    F["构造方法: BadRequestException(String)"]
    G["构造方法: BadRequestException(String, Throwable)"]
    H["方法: getApiResponse()"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
```

该流程图展示了BadRequestException类的结构，这是一个继承自RuntimeException的自定义异常类。类包含三个构造方法，分别接收ApiResponse对象、错误消息字符串或同时接收消息和异常原因。通过@ResponseStatus注解标记为HTTP 400错误状态，并提供了获取内部ApiResponse对象的方法。流程图清晰呈现了类成员与继承关系，适用于API错误处理场景。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| apiResponse | ApiResponse | 私有变量apiResponse，类型为ApiResponse。 |
| serialVersionUID = 1L | long | 定义序列化版本号1L，确保类版本兼容性。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getApiResponse | ApiResponse | 获取apiResponse的公共方法。 |




