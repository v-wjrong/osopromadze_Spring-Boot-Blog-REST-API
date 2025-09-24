# 基础信息

|      |      |
|------|------|
| 名称 | AppException |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/exception/AppException.java |
| 包名 | com.sopromadze.blogapi.exception |
| 依赖项 | ['org.springframework.http.HttpStatus', 'org.springframework.web.bind.annotation.ResponseStatus'] |
| 概述说明 | 自定义异常类AppException，继承RuntimeException，标记为500错误，提供带消息和原因链的构造方法。 |

# 说明

该代码定义了一个名为AppException的自定义运行时异常类，继承自RuntimeException。类上标注了@ResponseStatus注解，设置HTTP响应状态码为500（INTERNAL_SERVER_ERROR）。包含两个构造函数：一个接收字符串参数message用于设置异常信息，另一个额外接收Throwable参数cause用于设置异常原因。类中定义了serialVersionUID字段用于序列化版本控制。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| AppException | class | 自定义异常类AppException继承RuntimeException，包含两种构造方法，响应状态码为500。 |



## 类 AppException

|      |      |
|------|------|
| 访问范围 | @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR);public |
| 类型 | class |
| 名称 | AppException |
| 说明 | 自定义异常类AppException继承RuntimeException，包含两种构造方法，响应状态码为500。 |


### UML类图

```mermaid
classDiagram
    class AppException {
        -long serialVersionUID
        +AppException(String message)
        +AppException(String message, Throwable cause)
    }
    note for AppException "自定义应用异常类\n继承RuntimeException\n标注500错误状态码"
    
    AppException --|> RuntimeException : 继承
```

类图描述：AppException是一个自定义运行时异常类，继承自RuntimeException，使用@ResponseStatus标注为HTTP 500错误状态。包含两个构造方法：一个接收错误消息，另一个同时接收错误消息和原因异常。serialVersionUID用于序列化版本控制，确保异常序列化时的兼容性。


### 内部方法调用关系图

```mermaid
graph TD
    A["类AppException"]
    B["注解: @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)"]
    C["属性: static final long serialVersionUID = 1L"]
    D["构造方法: AppException(String message)"]
    E["构造方法: AppException(String message, Throwable cause)"]
    F["父类: RuntimeException"]

    A --> B
    A --> C
    A --> D
    A --> E
    A -.-> F
    D -->|调用| F["super(message)"]
    E -->|调用| F["super(message, cause)"]
```

这段代码定义了一个自定义异常类AppException，继承自RuntimeException，并标注了HTTP 500状态码响应。类中包含两个构造方法：一个接收错误消息，另一个同时接收消息和异常原因。流程图展示了类结构、注解、序列化ID属性以及构造方法对父类构造函数的调用关系，体现了异常处理的基本设计模式。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| serialVersionUID = 1L | long | 声明一个私有静态不可变的长整型序列化版本号，初始值为1L。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|




