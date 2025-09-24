# 基础信息

|      |      |
|------|------|
| 名称 | AppUtils |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/utils/AppUtils.java |
| 包名 | com.sopromadze.blogapi.utils |
| 依赖项 | ['com.sopromadze.blogapi.exception.BlogapiException', 'org.springframework.http.HttpStatus'] |
| 概述说明 | AppUtils类中的validatePageNumberAndSize方法用于验证页码和大小，确保页码不小于0，大小不小于0且不超过MAX_PAGE_SIZE，否则抛出异常。 |

# 说明

AppUtils类中的validatePageNumberAndSize方法用于验证分页参数page和size的有效性。若page小于0，抛出异常提示页码不能为负数；若size小于0，抛出异常提示每页大小不能为负数；若size超过预定义的最大值MAX_PAGE_SIZE，抛出异常提示每页大小不能超过该最大值。所有异常均使用BlogapiException封装并返回HTTP 400状态码。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| AppUtils | class | AppUtils类中的validatePageNumberAndSize方法用于验证页码和大小，确保不小于零且大小不超过最大限制，否则抛出异常。 |



## 类 AppUtils

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | AppUtils |
| 说明 | AppUtils类中的validatePageNumberAndSize方法用于验证页码和大小，确保不小于零且大小不超过最大限制，否则抛出异常。 |


### UML类图

```mermaid
classDiagram
    class AppUtils {
        +validatePageNumberAndSize(int page, int size) void
    }

    class BlogapiException {
        +BlogapiException(HttpStatus status, String message)
    }

    class AppConstants {
        <<final>>
        +MAX_PAGE_SIZE int
    }

    class HttpStatus {
        <<enumeration>>
        BAD_REQUEST
        // other enum values...
    }

    AppUtils --> BlogapiException : throws
    AppUtils --> AppConstants : uses
    BlogapiException --> HttpStatus : uses
```

类图描述：该图展示了AppUtils工具类与其它类的关系。AppUtils通过validatePageNumberAndSize方法验证页码和大小，当参数非法时抛出BlogapiException。异常类依赖HttpStatus枚举表示状态码，工具类同时引用AppConstants中的常量MAX_PAGE_SIZE进行边界检查。整体构成一个简单的参数校验逻辑结构。


### 内部方法调用关系图

```mermaid
graph TD
    A["方法: validatePageNumberAndSize(int page, int size)"]
    B["条件判断: page < 0"]
    C["抛出异常: 'Page number cannot be less than zero.'"]
    D["条件判断: size < 0"]
    E["抛出异常: 'Size number cannot be less than zero.'"]
    F["条件判断: size > MAX_PAGE_SIZE"]
    G["抛出异常: 'Page size must not be greater than MAX_PAGE_SIZE'"]

    A --> B
    B -- 是 --> C
    B -- 否 --> D
    D -- 是 --> E
    D -- 否 --> F
    F -- 是 --> G
```

该流程图描述了AppUtils类中validatePageNumberAndSize方法的逻辑流程。方法依次检查页码和页面大小是否为负数，以及页面大小是否超过最大限制。若任一条件满足，则抛出带有特定错误信息的BlogapiException。流程清晰展示了三个连续的验证步骤及其对应的异常处理路径，适用于分页参数校验场景。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| validatePageNumberAndSize | void | 验证页码和大小：页码不小于0，大小不小于0且不超过最大限制，否则抛出异常。 |




