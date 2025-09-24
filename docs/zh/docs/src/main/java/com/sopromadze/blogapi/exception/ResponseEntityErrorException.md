# 基础信息

|      |      |
|------|------|
| 名称 | ResponseEntityErrorException |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/exception/ResponseEntityErrorException.java |
| 包名 | com.sopromadze.blogapi.exception |
| 依赖项 | ['com.sopromadze.blogapi.payload.ApiResponse', 'org.springframework.http.ResponseEntity'] |
| 概述说明 | 自定义运行时异常，封装包含ApiResponse的ResponseEntity对象，提供构造和获取方法。 |

# 说明

ResponseEntityErrorException是一个继承自RuntimeException的自定义异常类，用于封装包含ApiResponse的ResponseEntity对象。该类包含一个私有的、标记为transient的apiResponse字段，通过构造方法初始化，并提供了getApiResponse方法用于获取该字段值。序列化版本UID为-3156815846745801694L。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| ResponseEntityErrorException | class | 自定义异常类ResponseEntityErrorException，继承RuntimeException，包含ResponseEntity<ApiResponse>成员，提供构造方法和获取apiResponse的方法。 |



## 类 ResponseEntityErrorException

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | ResponseEntityErrorException |
| 说明 | 自定义异常类ResponseEntityErrorException，继承RuntimeException，包含ResponseEntity<ApiResponse>成员，提供构造方法和获取apiResponse的方法。 |


### UML类图

```mermaid
classDiagram
    class ResponseEntityErrorException {
        -long serialVersionUID
        -transient ResponseEntity~ApiResponse~ apiResponse
        +ResponseEntityErrorException(ResponseEntity~ApiResponse~ apiResponse)
        +ResponseEntity~ApiResponse~ getApiResponse()
    }

    class ResponseEntity~T~ {
        <<Generic>>
    }

    class ApiResponse {
        <<Data Transfer Object>>
    }

    ResponseEntityErrorException --> ResponseEntity : 包含
    ResponseEntity --> ApiResponse : 泛型参数
```

这段类图展示了ResponseEntityErrorException异常类的结构，它继承自RuntimeException，包含一个泛型ResponseEntity<ApiResponse>类型的私有成员apiResponse。ResponseEntity是一个泛型类，其类型参数为ApiResponse（数据传输对象）。该异常通过构造函数接收并存储API响应，提供getter方法获取响应内容，适用于处理HTTP请求时封装错误响应的场景。


### 内部方法调用关系图

```mermaid
graph TD
    A["类ResponseEntityErrorException"]
    B["继承: RuntimeException"]
    C["静态属性: long serialVersionUID"]
    D["私有属性: transient ResponseEntity<ApiResponse> apiResponse"]
    E["构造方法: ResponseEntityErrorException(ResponseEntity<ApiResponse>)"]
    F["方法: getApiResponse()"]

    A --> B
    A --> C
    A --> D
    A --> E
    E --> D
    A --> F
    F --> D
```

该流程图展示了ResponseEntityErrorException类的结构，它是一个继承自RuntimeException的自定义异常类。图中清晰呈现了类的主要组成部分：静态序列化ID、存储API错误响应的transient字段、接收响应实体的构造函数以及获取该响应实体的getter方法。所有元素通过正确层级关系连接，突出了异常类对响应数据的封装特性。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| serialVersionUID = -3156815846745801694L | long | 声明一个私有静态不可变的长整型序列化版本号，值为-3156815846745801694。 |
| apiResponse | ResponseEntity<ApiResponse> | 私有临时变量apiResponse，类型为ResponseEntity<ApiResponse>，用于存储API响应。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getApiResponse | ResponseEntity<ApiResponse> | 返回API响应实体对象。 |




