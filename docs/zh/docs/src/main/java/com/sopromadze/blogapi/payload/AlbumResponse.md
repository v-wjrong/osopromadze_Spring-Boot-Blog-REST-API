# 基础信息

|      |      |
|------|------|
| 名称 | AlbumResponse |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/AlbumResponse.java |
| 包名 | com.sopromadze.blogapi.payload |
| 依赖项 | ['com.fasterxml.jackson.annotation.JsonInclude', 'com.fasterxml.jackson.annotation.JsonInclude.Include', 'com.sopromadze.blogapi.model.Photo', 'com.sopromadze.blogapi.model.user.User', 'lombok.Data', 'lombok.EqualsAndHashCode', 'java.util.ArrayList', 'java.util.Collections', 'java.util.List'] |
| 概述说明 | AlbumResponse类继承UserDateAuditPayload，包含id、title、user和photo字段，photo使用不可变列表保护数据。 |

# 说明

该代码定义了一个名为AlbumResponse的Java类，继承自UserDateAuditPayload。类中包含id、title、user和photo四个属性，分别表示相册ID、标题、所属用户和照片列表。通过Lombok注解实现了equals、hashCode和getter/setter方法，并使用Jackson注解确保JSON序列化时忽略null值。photo属性的getter方法返回防御性拷贝的列表，setter方法则将输入列表转为不可修改列表以确保数据不可变性。整个类设计注重数据封装和安全性。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| AlbumResponse | class | AlbumResponse类继承UserDateAuditPayload，包含id、title、user和photo属性，photo使用不可变列表保护数据。 |



## 类 AlbumResponse

|      |      |
|------|------|
| 访问范围 | @EqualsAndHashCode(callSuper = true);@Data;@JsonInclude(Include.NON_NULL);public |
| 类型 | class |
| 名称 | AlbumResponse |
| 说明 | AlbumResponse类继承UserDateAuditPayload，包含id、title、user和photo属性，photo使用不可变列表保护数据。 |


### UML类图

```mermaid
classDiagram
    class UserDateAuditPayload {
        <<Interface>>
    }

    class AlbumResponse {
        -Long id
        -String title
        -User user
        -List~Photo~ photo
        +AlbumResponse()
        +List~Photo~ getPhoto()
        +void setPhoto(List~Photo~ photo)
    }

    class User {
    }

    class Photo {
    }

    AlbumResponse --|> UserDateAuditPayload : 继承
    AlbumResponse --> User : 关联
    AlbumResponse --> Photo : 聚合
```

类图描述：AlbumResponse类继承自UserDateAuditPayload接口，包含id、title等私有字段，以及管理不可修改照片列表的方法。通过聚合关系包含Photo对象，并关联User对象。注解表明该类自动生成equals/hashCode方法，且JSON序列化时忽略空值字段。


### 内部方法调用关系图

```mermaid
graph TD
    A["类AlbumResponse"]
    B["继承: UserDateAuditPayload"]
    C["注解: @EqualsAndHashCode(callSuper=true)"]
    D["注解: @Data"]
    E["注解: @JsonInclude(Include.NON_NULL)"]
    F["属性: Long id"]
    G["属性: String title"]
    H["属性: User user"]
    I["属性: List<Photo> photo"]
    J["方法: getPhoto()"]
    K["方法: setPhoto(List<Photo>)"]
    L["逻辑: 返回photo的防御性拷贝"]
    M["逻辑: 设置不可修改的photo列表"]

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
    J --> L
    K --> M
```

该流程图展示了AlbumResponse类的完整结构，包含继承关系、类注解、属性声明和核心方法逻辑。重点呈现了getPhoto()的防御性拷贝机制和setPhoto()的不可变列表处理，体现了数据安全性和不变性设计原则。通过注解标注了Lombok和Jackson的功能支持，整体结构清晰反映了响应对象的封装特性。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| title | String | 声明一个私有字符串变量title。 |
| photo | List<Photo> | 私有照片列表。 |
| user | User | 私有用户对象实例变量。 |
| id | Long | 私有长整型ID字段。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getPhoto | List<Photo> | 该方法返回照片列表，若原列表为空则返回null，否则返回其副本。 |
| setPhoto | void | 方法setPhoto接收Photo列表参数，若参数为null则设photo字段为null，否则设为不可修改的列表副本。 |




