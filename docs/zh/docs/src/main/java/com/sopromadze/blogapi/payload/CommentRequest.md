# 基础信息

|      |      |
|------|------|
| 名称 | CommentRequest |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/CommentRequest.java |
| 包名 | com.sopromadze.blogapi.payload |
| 依赖项 | ['lombok.Data', 'javax.validation.constraints.NotBlank', 'javax.validation.constraints.Size'] |
| 概述说明 | CommentRequest类包含一个非空且最小长度为10字符的body字段。 |

# 说明

该内容定义了一个名为CommentRequest的Java类，使用@Data注解自动生成getter、setter等方法。类中包含一个私有字符串字段body，通过@NotBlank注解确保该字段不能为空，同时使用@Size注解限制body字段的最小长度为10个字符，若不符合要求会显示提示信息"Comment body must be minimum 10 characters"。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| CommentRequest | class | CommentRequest类包含一个非空且最小长度为10的body字符串字段。 |



## 类 CommentRequest

|      |      |
|------|------|
| 访问范围 | @Data;public |
| 类型 | class |
| 名称 | CommentRequest |
| 说明 | CommentRequest类包含一个非空且最小长度为10的body字符串字段。 |


### UML类图

```mermaid
classDiagram
    class CommentRequest {
        -String body
        +String getBody()
        +void setBody(String body)
    }
    // 使用Lombok的@Data注解自动生成getter/setter
    // 包含JSR-303校验注解：@NotBlank和@Size
```

类图描述：该图展示了一个简单的数据传输对象CommentRequest，使用Lombok的@Data注解自动生成getter/setter方法。类中包含私有字段body，并通过JSR-303校验注解@NotBlank和@Size实现参数校验，要求body字段非空且最小长度为10字符。这种设计常用于Spring Boot等框架的请求参数接收场景。


### 内部方法调用关系图

```mermaid
graph TD
    A["类CommentRequest"]
    B["注解: @Data"]
    C["属性: String body"]
    D["注解: @NotBlank"]
    E["注解: @Size(min=10, message='Comment body must be minimum 10 characters')"]

    A --> B
    A --> C
    C --> D
    C --> E
```

该流程图展示了`CommentRequest`类的结构，它是一个使用Lombok `@Data`注解的POJO类，包含一个`String`类型的`body`属性。`body`属性上标注了`@NotBlank`和`@Size`两个验证注解，分别用于确保字段非空且长度至少为10个字符。通过注解驱动的设计，该类实现了简洁的数据校验逻辑。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| body | String | 字段body不能为空且长度至少10字符。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|




