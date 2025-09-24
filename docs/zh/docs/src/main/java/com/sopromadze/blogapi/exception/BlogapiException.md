# 基础信息

|      |      |
|------|------|
| 名称 | BlogapiException |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/exception/BlogapiException.java |
| 包名 | com.sopromadze.blogapi.exception |
| 依赖项 | ['org.springframework.http.HttpStatus'] |
| 概述说明 | 自定义异常类BlogapiException继承RuntimeException，包含HTTP状态码和错误信息，提供两种构造方法。 |

# 说明

该内容描述了一个名为BlogapiException的自定义异常类，继承自RuntimeException。该类包含两个主要属性：status表示HTTP状态码，message存储异常信息。提供了两个构造函数，一个仅接受状态码和消息，另一个额外接受Throwable参数用于传递底层异常。同时提供了获取status和message的公共方法。该类用于在博客API中处理异常情况。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| BlogapiException | class | 自定义异常类BlogapiException，继承RuntimeException，包含HTTP状态码和错误信息，提供两种构造方法。 |



## 类 BlogapiException

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | BlogapiException |
| 说明 | 自定义异常类BlogapiException，继承RuntimeException，包含HTTP状态码和错误信息，提供两种构造方法。 |


### UML类图

```mermaid
classDiagram
    class BlogapiException {
        -HttpStatus status
        -String message
        -serialVersionUID: long = -6593330219878485669L
        +BlogapiException(HttpStatus status, String message)
        +BlogapiException(HttpStatus status, String message, Throwable exception)
        +HttpStatus getStatus()
        +String getMessage()
    }
    BlogapiException --|> RuntimeException : 继承
```

这段代码定义了一个`BlogapiException`类，继承自`RuntimeException`，用于表示博客API中的自定义异常。该类包含两个私有属性：`status`（HTTP状态码）和`message`（异常信息），以及两个构造方法（分别支持基础异常和带原因的异常）和对应的getter方法。通过继承运行时异常，该类可用于处理博客API中的错误情况，同时携带HTTP状态码和自定义错误信息。


### 内部方法调用关系图

```mermaid
graph TD
    A["类BlogapiException"]
    B["继承: RuntimeException"]
    C["属性: HttpStatus status"]
    D["属性: String message"]
    E["构造方法: BlogapiException(HttpStatus, String)"]
    F["构造方法: BlogapiException(HttpStatus, String, Throwable)"]
    G["方法: HttpStatus getStatus()"]
    H["方法: String getMessage()"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
```

这段代码定义了一个自定义异常类`BlogapiException`，继承自`RuntimeException`。它包含两个主要属性：`HttpStatus`类型的`status`和`String`类型的`message`，提供了两个构造方法分别用于不同场景的异常创建，以及对应的getter方法用于获取异常信息。该类主要用于封装HTTP状态码和错误信息，便于在博客API中统一处理异常情况。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| serialVersionUID = -6593330219878485669L | long | 声明一个私有静态不可变长整型序列化版本ID，值为-6593330219878485669。 |
| status | HttpStatus | 私有不可变的HttpStatus状态变量。 |
| message | String | 私有不可变字符串变量message。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getStatus | HttpStatus | 获取HTTP状态码的方法。 |
| getMessage | String | 这是一个Java方法，返回字符串类型的message变量值。 |




