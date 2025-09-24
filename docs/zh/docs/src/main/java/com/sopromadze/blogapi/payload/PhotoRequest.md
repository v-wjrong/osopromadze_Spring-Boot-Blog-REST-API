# 基础信息

|      |      |
|------|------|
| 名称 | PhotoRequest |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/PhotoRequest.java |
| 包名 | com.sopromadze.blogapi.payload |
| 依赖项 | ['lombok.Data', 'javax.validation.constraints.NotBlank', 'javax.validation.constraints.NotNull', 'javax.validation.constraints.Size'] |
| 概述说明 | PhotoRequest类包含标题、URL、缩略图URL和相册ID字段，均有非空和长度验证。 |

# 说明

这是一个名为PhotoRequest的Java类，用于封装照片相关请求数据。类中包含四个字段：title表示照片标题，要求非空且长度至少3个字符；url表示照片链接，要求非空且长度至少10个字符；thumbnailUrl表示缩略图链接，要求与url相同；albumId表示所属相册ID，要求非空且为Long类型。该类使用了Lombok的@Data注解自动生成getter、setter等方法。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| PhotoRequest | class | PhotoRequest类包含标题、URL、缩略图URL和相册ID字段，均有非空和长度验证。 |



## 类 PhotoRequest

|      |      |
|------|------|
| 访问范围 | @Data;public |
| 类型 | class |
| 名称 | PhotoRequest |
| 说明 | PhotoRequest类包含标题、URL、缩略图URL和相册ID字段，均有非空和长度验证。 |


### UML类图

```mermaid
classDiagram
    class PhotoRequest {
        -String title
        -String url
        -String thumbnailUrl
        -Long albumId
        +String getTitle()
        +void setTitle(String title)
        +String getUrl()
        +void setUrl(String url)
        +String getThumbnailUrl()
        +void setThumbnailUrl(String thumbnailUrl)
        +Long getAlbumId()
        +void setAlbumId(Long albumId)
    }
```

这段类图展示了一个名为PhotoRequest的数据传输对象（DTO），包含四个私有字段：title、url、thumbnailUrl和albumId。通过Lombok的@Data注解自动生成了所有字段的getter和setter方法。类中的字段使用了JSR 303验证注解（@NotBlank、@Size、@NotNull）来确保数据有效性，其中title长度至少3字符，url和thumbnailUrl至少10字符，albumId不能为null。这个类主要用于接收客户端上传的照片相关数据。


### 内部方法调用关系图

```mermaid
graph TD
    A["类PhotoRequest"]
    B["属性: String title"]
    C["注解: @NotBlank"]
    D["注解: @Size(min=3)"]
    E["属性: String url"]
    F["注解: @NotBlank"]
    G["注解: @Size(min=10)"]
    H["属性: String thumbnailUrl"]
    I["注解: @NotBlank"]
    J["注解: @Size(min=10)"]
    K["属性: Long albumId"]
    L["注解: @NotNull"]
    M["Lombok注解: @Data"]

    A --> B
    B --> C
    B --> D
    A --> E
    E --> F
    E --> G
    A --> H
    H --> I
    H --> J
    A --> K
    K --> L
    A -.-> M
```

这段代码定义了一个使用Lombok @Data注解的PhotoRequest类，包含四个属性：title、url、thumbnailUrl和albumId。每个属性都有相应的验证注解：title需非空且最小长度3，url和thumbnailUrl需非空且最小长度10，albumId不能为null。流程图清晰地展示了类结构与注解的层级关系，@Data注解会隐式生成getter/setter等方法。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| url | String | 代码定义了一个非空且最小长度为10的字符串变量url。 |
| title | String | 代码定义了一个私有字符串变量title，要求非空且长度至少为3个字符。 |
| thumbnailUrl | String | 该代码定义了一个非空且最小长度为10的字符串变量thumbnailUrl。 |
| albumId | Long | 非空长整型专辑ID |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|




