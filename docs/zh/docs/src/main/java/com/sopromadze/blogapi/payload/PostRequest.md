# 基础信息

|      |      |
|------|------|
| 名称 | PostRequest |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/PostRequest.java |
| 包名 | com.sopromadze.blogapi.payload |
| 依赖项 | ['lombok.Data', 'javax.validation.constraints.NotBlank', 'javax.validation.constraints.NotNull', 'javax.validation.constraints.Size', 'java.util.ArrayList', 'java.util.Collections', 'java.util.List'] |
| 概述说明 | PostRequest类包含标题、正文、分类ID和标签字段，标题需至少10字符，正文至少50字符，分类ID非空，标签列表不可修改且非空时返回副本。 |

# 说明

PostRequest类是一个数据模型，包含标题、正文、分类ID和标签列表字段。标题字段使用@NotBlank和@Size注解确保非空且最小长度为10。正文字段同样要求非空且最小长度为50。分类ID字段使用@NotNull注解确保非空。标签字段通过getTags方法返回空列表或副本，setTags方法将输入列表设为不可修改或null。整体设计注重数据验证和不可变性。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| PostRequest | class | PostRequest类包含标题、正文、分类ID和标签字段，标题需至少10字符，正文至少50字符，分类ID非空，标签列表不可修改且非空时返回副本。 |



## 类 PostRequest

|      |      |
|------|------|
| 访问范围 | @Data;public |
| 类型 | class |
| 名称 | PostRequest |
| 说明 | PostRequest类包含标题、正文、分类ID和标签字段，标题需至少10字符，正文至少50字符，分类ID非空，标签列表不可修改且非空时返回副本。 |


### UML类图

```mermaid
classDiagram
    class PostRequest {
        -@NotBlank @Size(min=10) String title
        -@NotBlank @Size(min=50) String body
        -@NotNull Long categoryId
        -List~String~ tags
        +List~String~ getTags()
        +void setTags(List~String~ tags)
    }
    // 使用@Data注解自动生成getter/setter/toString等方法
    // @NotBlank和@Size是参数校验注解，确保字段符合业务规则
    // tags字段通过getTags()实现空安全，setTags()实现不可变集合
```

这段代码定义了一个PostRequest数据传输对象，包含标题、正文、分类ID和标签列表字段。类通过Lombok的@Data注解自动生成基础方法，同时手动实现了tags字段的特殊处理逻辑：getTags()返回空安全副本，setTags()强制转换为不可变集合。字段上的校验注解确保标题至少10字符、正文至少50字符且分类ID非空，体现了对API请求参数的严格校验机制。


### 内部方法调用关系图

```mermaid
graph TD
    A["类PostRequest"]
    B["属性: @NotBlank @Size(min=10) String title"]
    C["属性: @NotBlank @Size(min=50) String body"]
    D["属性: @NotNull Long categoryId"]
    E["属性: List<String> tags"]
    F["方法: getTags()"]
    G["方法: setTags(List<String> tags)"]
    H["逻辑: return tags判空处理"]
    I["逻辑: setter防御性拷贝"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    F --> H
    G --> I
```

该流程图展示了PostRequest类的结构，包含四个核心属性和两个关键方法。特别注意getTags()方法实现了空列表安全返回，setTags()方法通过Collections.unmodifiableList实现了不可变集合的防御性编程。注解@NotBlank和@Size标记了字段的验证约束，体现了数据校验与业务逻辑的分离设计。整体结构清晰地反映了请求体的数据封装和线程安全处理机制。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| title | String | 代码定义了一个非空且最小长度为10的字符串类型私有变量title。 |
| categoryId | Long | 非空长整型分类ID |
| body | String | 代码定义了一个非空字符串字段body，最小长度为50字符。 |
| tags | List<String> | 私有字符串列表tags，用于存储标签信息。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getTags | List<String> | 该方法返回一个字符串列表，若tags为空则返回空列表，否则返回tags的副本。 |
| setTags | void | 该方法用于设置标签列表。若输入为null，则置空；否则转为不可修改列表存储。 |




