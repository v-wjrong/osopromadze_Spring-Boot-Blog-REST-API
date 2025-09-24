# 基础信息

|      |      |
|------|------|
| 名称 | PhotoResponse |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/PhotoResponse.java |
| 包名 | com.sopromadze.blogapi.payload |
| 依赖项 | ['lombok.Data'] |
| 概述说明 | PhotoResponse类包含照片ID、标题、URL、缩略图URL和相册ID字段，用于封装照片响应数据。 |

# 说明

PhotoResponse是一个Java类，用于表示照片的响应数据。该类包含五个私有字段：id（唯一标识符）、title（照片标题）、url（照片链接）、thumbnailUrl（缩略图链接）和albumId（所属相册ID）。通过@Data注解自动生成getter、setter等方法。类中定义了一个构造函数，用于初始化所有字段值。该结构主要用于封装照片相关数据，便于在系统中传递和处理。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| PhotoResponse | class | PhotoResponse类包含照片ID、标题、URL、缩略图URL和所属相册ID，使用@Data注解简化代码。 |



## 类 PhotoResponse

|      |      |
|------|------|
| 访问范围 | @Data;public |
| 类型 | class |
| 名称 | PhotoResponse |
| 说明 | PhotoResponse类包含照片ID、标题、URL、缩略图URL和所属相册ID，使用@Data注解简化代码。 |


### UML类图

```mermaid
classDiagram
    class PhotoResponse {
        -Long id
        -String title
        -String url
        -String thumbnailUrl
        -Long albumId
        +PhotoResponse(Long id, String title, String url, String thumbnailUrl, Long albumId)
        +Long getId()
        +String getTitle()
        +String getUrl()
        +String getThumbnailUrl()
        +Long getAlbumId()
        +void setId(Long id)
        +void setTitle(String title)
        +void setUrl(String url)
        +void setThumbnailUrl(String thumbnailUrl)
        +void setAlbumId(Long albumId)
    }
```

这段类图描述了一个照片响应实体PhotoResponse，包含id、标题、url、缩略图url和相册id五个私有属性，通过@Data注解自动生成getter/setter方法。类图清晰展示了该数据类的完整结构，包括构造函数和所有属性访问方法，适用于照片信息的封装和传输场景。


### 内部方法调用关系图

```mermaid
graph TD
    A["类PhotoResponse"]
    B["属性: Long id"]
    C["属性: String title"]
    D["属性: String url"]
    E["属性: String thumbnailUrl"]
    F["属性: Long albumId"]
    G["构造方法: PhotoResponse(Long id, String title, String url, String thumbnailUrl, Long albumId)"]
    H["Lombok注解: @Data"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A -.-> H
```

这段代码定义了一个名为PhotoResponse的类，用于封装照片相关的响应数据。类中包含五个私有属性：id、title、url、thumbnailUrl和albumId，分别表示照片的唯一标识、标题、原始图片URL、缩略图URL和所属相册ID。通过@Data注解自动生成getter/setter等方法，并提供了一个全参数构造方法用于初始化所有属性。该设计简洁地实现了照片数据的封装和传递功能。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| title | String | 声明一个私有的字符串类型变量title。 |
| thumbnailUrl | String | 定义私有字符串变量thumbnailUrl，用于存储缩略图URL。 |
| url | String | 定义私有字符串变量url。 |
| id | Long | 私有长整型变量id。 |
| albumId | Long | 定义长整型私有变量albumId，用于存储专辑ID。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|




