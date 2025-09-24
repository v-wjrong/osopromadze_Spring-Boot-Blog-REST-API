# 基础信息

|      |      |
|------|------|
| 名称 | exception |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/exception |
| 包名 | docs.src.main.java.com.sopromadze.blogapi.exception |
| 概述说明 | 描述多个自定义异常类，包括ResponseEntityErrorException、BlogapiException、BadRequestException、UnauthorizedException、AccessDeniedException、AppException和ResourceNotFoundException，均继承RuntimeException，用于处理不同HTTP状态码的API异常。RestControllerExceptionHandler作为全局异常处理器统一处理这些异常。 |

# 说明

## 概述  
该模块是Spring Boot博客API的异常处理体系，核心职责是统一封装各类业务异常和系统异常，提供标准化的错误响应格式。接口规范遵循Spring的异常处理机制，通过@ResponseStatus注解关联HTTP状态码，并支持传递ApiResponse对象或自定义错误信息。关键数据结构包括ApiResponse（封装错误详情）、ExceptionResponse（基础异常响应）及各异常类的状态码/消息字段。外部依赖仅Spring框架（如Web模块）。例如BadRequestException返回400状态码，ResourceNotFoundException包含资源定位信息。

## 主要业务场景  
模块采用类似AOP的全局异常处理模式，RestControllerExceptionHandler作为中枢捕获所有异常并转换为标准化响应。业务流程涵盖输入校验（如MethodArgumentNotValidException）、权限控制（如AccessDeniedException）、资源操作（如ResourceNotFoundException）等场景。典型交互是通过抛出特定异常触发对应HTTP状态码，例如未授权操作返回401。API集成案例包括表单校验失败返回400，系统错误返回500。功能完整性体现在覆盖从客户端错误到服务端故障的全链路异常处理。


### 包内部结构视图

```mermaid
graph TD
    exception --> ResponseEntityErrorException.java
    exception --> BlogapiException.java
    exception --> BadRequestException.java
    exception --> UnauthorizedException.java
    exception --> AccessDeniedException.java
    exception --> AppException.java
    exception --> RestControllerExceptionHandler.java
    exception --> ResourceNotFoundException.java
```

该流程图展示了Spring Boot博客API项目中异常处理相关的类文件结构。所有异常类都直接位于exception目录下，包括8个具体的异常处理类，如资源未找到异常(ResourceNotFoundException)、权限异常(AccessDeniedException)等，这些类共同构成了项目的异常处理体系。

# 文件列表

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| [ResponseEntityErrorException.java](ResponseEntityErrorException.md) | file | 自定义运行时异常，封装包含ApiResponse的ResponseEntity对象，提供构造和获取方法。 |
| [BlogapiException.java](BlogapiException.md) | file | 自定义异常类BlogapiException继承RuntimeException，包含HTTP状态码和错误信息，提供两种构造方法。 |
| [BadRequestException.java](BadRequestException.md) | file | 这是一个自定义的BadRequestException类，继承自RuntimeException，用于处理HTTP 400错误请求。它包含一个ApiResponse对象和多个构造方法，支持传递错误消息和原因。 |
| [UnauthorizedException.java](UnauthorizedException.md) | file | 定义了一个未授权异常类，继承RuntimeException，包含ApiResponse和message属性，提供多种构造方法和访问器。 |
| [AccessDeniedException.java](AccessDeniedException.md) | file | 定义了一个AccessDeniedException异常类，继承RuntimeException，包含ApiResponse和message属性，提供多种构造方法，标记为HTTP 401状态。 |
| [AppException.java](AppException.md) | file | 自定义异常类AppException，继承RuntimeException，标记为500错误，提供带消息和原因链的构造方法。 |
| [RestControllerExceptionHandler.java](RestControllerExceptionHandler.md) | file | 全局异常处理器，处理多种异常并返回统一格式的响应，包括BlogapiException、未授权、请求错误、资源未找到、访问拒绝、参数校验失败、参数类型不匹配、请求方法不支持及JSON格式错误等。 |
| [ResourceNotFoundException.java](ResourceNotFoundException.md) | file | ResourceNotFoundException类用于处理资源未找到异常，包含资源名、字段名和字段值，自动生成错误消息并返回ApiResponse响应。 |


