# 基础信息

|      |      |
|------|------|
| 名称 | ExceptionResponse |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/ExceptionResponse.java |
| 包名 | com.sopromadze.blogapi.payload |
| 依赖项 | ['lombok.Data', 'java.time.Instant', 'java.util.ArrayList', 'java.util.Collections', 'java.util.List'] |
| 概述说明 | 异常响应类，包含错误信息、状态码、消息列表和时间戳。消息列表不可修改，构造时自动生成时间戳。 |

# 说明

这是一个名为ExceptionResponse的Java类，用于封装异常响应信息。类中包含四个主要字段：error表示错误类型，status表示状态码，messages存储错误消息列表，timestamp记录异常发生时间。构造函数接收消息列表、错误类型和状态码参数，并自动设置当前时间为时间戳。getMessages方法返回消息列表的副本，setMessages方法将输入的消息列表设为不可修改列表以确保数据安全。整个类设计用于标准化异常响应格式。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| ExceptionResponse | class | 异常响应类，包含错误信息、状态码、消息列表和时间戳。消息列表设为不可修改，构造时自动生成时间戳。 |



## 类 ExceptionResponse

|      |      |
|------|------|
| 访问范围 | @Data;public |
| 类型 | class |
| 名称 | ExceptionResponse |
| 说明 | 异常响应类，包含错误信息、状态码、消息列表和时间戳。消息列表设为不可修改，构造时自动生成时间戳。 |


### UML类图

```mermaid
classDiagram
    class ExceptionResponse {
        -String error
        -Integer status
        -List~String~ messages
        -Instant timestamp
        +ExceptionResponse(List~String~ messages, String error, Integer status)
        +List~String~ getMessages()
        +void setMessages(List~String~ messages)
    }
```

该代码定义了一个异常响应类`ExceptionResponse`，用于封装异常信息。它包含错误类型、状态码、消息列表和时间戳字段。构造函数自动设置当前时间戳，并通过`setMessages`方法确保消息列表的不可修改性。`getMessages`方法返回消息列表的防御性拷贝，防止外部修改内部状态。整个设计体现了数据封装和安全性的考虑。


### 内部方法调用关系图

```mermaid
graph TD
    A["类ExceptionResponse"]
    B["属性: String error"]
    C["属性: Integer status"]
    D["属性: List<String> messages"]
    E["属性: Instant timestamp"]
    F["构造方法: ExceptionResponse(List<String>, String, Integer)"]
    G["方法: getMessages()"]
    H["方法: setMessages(List<String>)"]
    I["操作: setMessages内部逻辑"]
    J["操作: timestamp初始化"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    F --> H
    F --> J
    H --> I["检查null/创建不可变列表"]
    G --> D["防御性拷贝"]
```

流程图描述了ExceptionResponse类的结构，包含4个属性和核心方法。构造方法触发setMessages()进行不可变列表转换，同时自动记录时间戳。getMessages()实现防御性拷贝，setMessages()包含null检查和不可变列表创建逻辑，确保线程安全。整体设计体现了数据封装和不变性原则。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| messages | List<String> | 声明一个私有字符串列表变量messages。 |
| error | String | 私有字符串类型变量error，用于存储错误信息。 |
| timestamp | Instant | 私有时间戳字段，记录精确时间点。 |
| status | Integer | 私有整型状态变量。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getMessages | List<String> | 获取消息列表，若为空返回null，否则返回新ArrayList副本。 |
| setMessages | void | 设置消息列表，若输入为空则设为null，否则设为不可修改的列表。 |




