# 基础信息

|      |      |
|------|------|
| 名称 | ResourceNotFoundException |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/exception/ResourceNotFoundException.java |
| 包名 | com.sopromadze.blogapi.exception |
| 依赖项 | ['com.sopromadze.blogapi.payload.ApiResponse', 'org.springframework.http.HttpStatus', 'org.springframework.web.bind.annotation.ResponseStatus'] |
| 概述说明 | ResourceNotFoundException类用于处理资源未找到异常，包含资源名、字段名和字段值，自动生成错误消息并返回ApiResponse响应。 |

# 说明

这是一个名为ResourceNotFoundException的自定义异常类，继承自RuntimeException。它用于处理资源未找到的情况，并带有HTTP状态码404。类中包含资源名称、字段名和字段值三个属性，以及对应的getter方法。还包含一个ApiResponse类型的属性，通过私有方法setApiResponse生成包含错误信息的响应对象。异常信息会格式化显示未找到的资源详情。该类实现了序列化接口，并定义了序列化版本UID。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| ResourceNotFoundException | class | ResourceNotFoundException类用于资源未找到异常，包含资源名、字段名和值，自动生成错误消息并返回ApiResponse响应。 |



## 类 ResourceNotFoundException

|      |      |
|------|------|
| 访问范围 | @ResponseStatus(value = HttpStatus.NOT_FOUND);public |
| 类型 | class |
| 名称 | ResourceNotFoundException |
| 说明 | ResourceNotFoundException类用于资源未找到异常，包含资源名、字段名和值，自动生成错误消息并返回ApiResponse响应。 |


### UML类图

```mermaid
classDiagram
    class ResourceNotFoundException {
        -ApiResponse apiResponse
        -String resourceName
        -String fieldName
        -Object fieldValue
        +ResourceNotFoundException(String resourceName, String fieldName, Object fieldValue)
        +String getResourceName()
        +String getFieldName()
        +Object getFieldValue()
        +ApiResponse getApiResponse()
        -void setApiResponse()
    }

    class ApiResponse {
        <<Interface>>
        +Boolean success
        +String message
    }

    ResourceNotFoundException --> ApiResponse : 依赖
```

这段代码定义了一个ResourceNotFoundException类，它是一个运行时异常，用于表示资源未找到的情况。该类包含资源名称、字段名和字段值等属性，并通过setApiResponse方法生成包含错误信息的ApiResponse对象。ApiResponse是一个接口，用于封装响应状态和消息。该类图清晰地展示了ResourceNotFoundException与ApiResponse之间的依赖关系。


### 内部方法调用关系图

```mermaid
graph TD
    A["类ResourceNotFoundException"]
    B["注解: @ResponseStatus(HttpStatus.NOT_FOUND)"]
    C["属性: serialVersionUID = 1L"]
    D["属性: transient ApiResponse apiResponse"]
    E["属性: String resourceName"]
    F["属性: String fieldName"]
    G["属性: Object fieldValue"]
    H["构造方法: ResourceNotFoundException(resourceName, fieldName, fieldValue)"]
    I["方法: getResourceName()"]
    J["方法: getFieldName()"]
    K["方法: getFieldValue()"]
    L["方法: getApiResponse()"]
    M["私有方法: setApiResponse()"]
    N["创建消息: String.format(...)"]
    O["初始化: apiResponse = new ApiResponse(false, message)"]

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
    A -.-> M
    M --> N
    M --> O
```

这段代码定义了一个自定义异常类`ResourceNotFoundException`，用于处理资源未找到的情况。流程图展示了类的结构，包括注解、属性、构造方法和各个方法。其中`setApiResponse()`私有方法会格式化错误消息并初始化`apiResponse`对象，其他方法用于获取异常相关的资源名称、字段名和字段值等信息。这个异常类通过`@ResponseStatus`注解标记为HTTP 404状态码响应。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| apiResponse | ApiResponse | 私有临时变量apiResponse，类型为ApiResponse。 |
| fieldValue | Object | 私有字段fieldValue，类型为Object。 |
| resourceName | String | 私有字符串变量resourceName。 |
| serialVersionUID = 1L | long | 声明一个私有静态不可变的长整型序列化版本号，初始值为1L。 |
| fieldName | String | 私有字符串类型字段fieldName。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getResourceName | String | 获取资源名称的方法，返回字符串类型的resourceName。 |
| getFieldName | String | 这是一个Java方法，返回字符串类型的字段名fieldName。 |
| getApiResponse | ApiResponse | 获取apiResponse的公共方法，返回ApiResponse类型对象。 |
| getFieldValue | Object | 方法返回字段fieldValue的值。 |
| setApiResponse | void | 方法setApiResponse创建错误消息并赋值给apiResponse，消息格式为“资源未找到：字段值”。 |




