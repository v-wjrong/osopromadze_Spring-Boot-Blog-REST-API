# 基础信息

|      |      |
|------|------|
| 名称 | RestControllerExceptionHandler |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/exception/RestControllerExceptionHandler.java |
| 包名 | com.sopromadze.blogapi.exception |
| 依赖项 | ['com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.ExceptionResponse', 'org.springframework.http.HttpStatus', 'org.springframework.http.ResponseEntity', 'org.springframework.http.converter.HttpMessageNotReadableException', 'org.springframework.validation.FieldError', 'org.springframework.web.HttpRequestMethodNotSupportedException', 'org.springframework.web.bind.MethodArgumentNotValidException', 'org.springframework.web.bind.annotation.ControllerAdvice', 'org.springframework.web.bind.annotation.ExceptionHandler', 'org.springframework.web.bind.annotation.ResponseBody', 'org.springframework.web.bind.annotation.ResponseStatus', 'org.springframework.web.method.annotation.MethodArgumentTypeMismatchException', 'java.util.ArrayList', 'java.util.List', 'java.util.Objects'] |
| 概述说明 | 全局异常处理器，处理多种异常并返回统一格式的响应，包括BlogapiException、未授权、请求错误、资源未找到、访问拒绝、参数校验失败、参数类型不匹配、请求方法不支持及JSON格式错误等。 |

# 说明

RestControllerExceptionHandler类是一个全局异常处理器，用于捕获并处理多种类型的异常。它针对不同类型的异常返回相应的HTTP状态码和错误信息。主要处理BlogapiException、UnauthorizedException、BadRequestException、ResourceNotFoundException、AccessDeniedException等自定义异常，以及MethodArgumentNotValidException、MethodArgumentTypeMismatchException、HttpRequestMethodNotSupportedException、HttpMessageNotReadableException等Spring框架异常。对于每种异常，它都会构造包含错误信息的ApiResponse或ExceptionResponse对象，并返回适当的HTTP状态码，如400、401、403、404、405等。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| RestControllerExceptionHandler | class | 全局异常处理器，处理多种异常如未授权、请求错误、资源未找到等，返回统一格式的API响应和对应HTTP状态码。 |



## 类 RestControllerExceptionHandler

|      |      |
|------|------|
| 访问范围 | @ControllerAdvice;public |
| 类型 | class |
| 名称 | RestControllerExceptionHandler |
| 说明 | 全局异常处理器，处理多种异常如未授权、请求错误、资源未找到等，返回统一格式的API响应和对应HTTP状态码。 |


### UML类图

```mermaid
classDiagram
    class RestControllerExceptionHandler {
        +resolveException(BlogapiException exception) ResponseEntity~ApiResponse~
        +resolveException(UnauthorizedException exception) ResponseEntity~ApiResponse~
        +resolveException(BadRequestException exception) ResponseEntity~ApiResponse~
        +resolveException(ResourceNotFoundException exception) ResponseEntity~ApiResponse~
        +resolveException(AccessDeniedException exception) ResponseEntity~ApiResponse~
        +resolveException(MethodArgumentNotValidException ex) ResponseEntity~ExceptionResponse~
        +resolveException(MethodArgumentTypeMismatchException ex) ResponseEntity~ExceptionResponse~
        +resolveException(HttpRequestMethodNotSupportedException ex) ResponseEntity~ExceptionResponse~
        +resolveException(HttpMessageNotReadableException ex) ResponseEntity~ExceptionResponse~
    }

    class ApiResponse {
        -Boolean success
        -String message
        +setSuccess(Boolean success)
        +setMessage(String message)
    }

    class ExceptionResponse {
        -List~String~ messages
        -String error
        -int status
        +ExceptionResponse(List~String~ messages, String error, int status)
    }

    class BlogapiException {
        <<Exception>>
        -String message
        -HttpStatus status
        +getMessage() String
        +getStatus() HttpStatus
    }

    class UnauthorizedException {
        <<Exception>>
        -ApiResponse apiResponse
        +getApiResponse() ApiResponse
    }

    class BadRequestException {
        <<Exception>>
        -ApiResponse apiResponse
        +getApiResponse() ApiResponse
    }

    class ResourceNotFoundException {
        <<Exception>>
        -ApiResponse apiResponse
        +getApiResponse() ApiResponse
    }

    class AccessDeniedException {
        <<Exception>>
        -ApiResponse apiResponse
        +getApiResponse() ApiResponse
    }

    RestControllerExceptionHandler --> ApiResponse : 构造
    RestControllerExceptionHandler --> ExceptionResponse : 构造
    RestControllerExceptionHandler --> BlogapiException : 处理
    RestControllerExceptionHandler --> UnauthorizedException : 处理
    RestControllerExceptionHandler --> BadRequestException : 处理
    RestControllerExceptionHandler --> ResourceNotFoundException : 处理
    RestControllerExceptionHandler --> AccessDeniedException : 处理
```

该类图展示了Spring MVC异常处理机制的核心结构。RestControllerExceptionHandler作为统一异常处理器，通过多个重载方法处理不同类型的异常（如参数校验异常、资源未找到异常等）。每个异常类型对应特定的HTTP状态码和响应体结构（ApiResponse或ExceptionResponse）。该设计实现了REST API错误响应的标准化，将异常信息封装为结构化的JSON数据返回给客户端。


### 内部方法调用关系图

```mermaid
graph TD
    A["类RestControllerExceptionHandler"]
    B["方法: resolveException(BlogapiException)"]
    C["方法: resolveException(UnauthorizedException)"]
    D["方法: resolveException(BadRequestException)"]
    E["方法: resolveException(ResourceNotFoundException)"]
    F["方法: resolveException(AccessDeniedException)"]
    G["方法: resolveException(MethodArgumentNotValidException)"]
    H["方法: resolveException(MethodArgumentTypeMismatchException)"]
    I["方法: resolveException(HttpRequestMethodNotSupportedException)"]
    J["方法: resolveException(HttpMessageNotReadableException)"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    A --> J

    B --> B1["获取异常消息和状态码"]
    B --> B2["构建ApiResponse"]
    B --> B3["返回ResponseEntity"]

    C --> C1["获取预定义ApiResponse"]
    C --> C2["返回401响应"]

    D --> D1["获取预定义ApiResponse"]
    D --> D2["返回400响应"]

    E --> E1["获取预定义ApiResponse"]
    E --> E2["返回404响应"]

    F --> F1["获取预定义ApiResponse"]
    F --> F2["返回403响应"]

    G --> G1["提取字段错误列表"]
    G --> G2["构建错误消息集合"]
    G --> G3["返回400响应"]

    H --> H1["构造类型不匹配消息"]
    H --> H2["返回400响应"]

    I --> I1["构造方法不支持消息"]
    I --> I2["返回405响应"]

    J --> J1["构造JSON格式错误消息"]
    J --> J2["返回400响应"]
```

这段代码是Spring框架中的全局异常处理器，用于集中处理不同类型的异常并返回统一的错误响应格式。流程图展示了类中定义的9个异常处理方法，每个方法对应特定异常类型（如参数校验异常、资源未找到异常等），通过提取异常信息构建标准化响应体（ApiResponse或ExceptionResponse），最终返回带有合适HTTP状态码的ResponseEntity。所有方法遵循相似的流程模式：捕获异常→提取信息→封装响应→返回结果，但针对不同异常类型有特定的处理逻辑和状态码。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| resolveException | ResponseEntity<ExceptionResponse> | 处理HTTP方法不支持异常，返回405状态码及错误信息，包含不支持的方法和支持的方法列表。 |
| resolveException | ResponseEntity<ApiResponse> | 处理BlogapiException异常，返回包含错误信息和状态的ApiResponse响应实体。 |
| resolveException | ResponseEntity<ApiResponse> | 处理ResourceNotFoundException异常，返回包含错误信息的ApiResponse和HTTP状态码404。 |
| resolveException | ResponseEntity<ExceptionResponse> | 处理参数校验异常，收集字段错误信息并返回400状态码及错误详情。 |
| resolveException | ResponseEntity<ApiResponse> | 处理AccessDeniedException异常，返回包含ApiResponse的FORBIDDEN响应。 |
| resolveException | ResponseEntity<ApiResponse> | 处理未授权异常，返回状态码401和异常中的API响应。 |
| resolveException | ResponseEntity<ExceptionResponse> | 处理HTTP请求体解析异常，返回400状态码及错误信息，提示请求体需为有效JSON格式。 |
| resolveException | ResponseEntity<ExceptionResponse> | 处理参数类型不匹配异常，返回400错误及错误信息，包含参数名和期望类型。 |
| resolveException | ResponseEntity<ApiResponse> | 处理BadRequestException的异常处理器，返回包含错误信息的ApiResponse和400状态码。 |




