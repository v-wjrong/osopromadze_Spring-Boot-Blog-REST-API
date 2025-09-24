# 基础信息

|      |      |
|------|------|
| 名称 | AlbumRequest |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/request/AlbumRequest.java |
| 包名 | com.sopromadze.blogapi.payload.request |
| 依赖项 | ['com.sopromadze.blogapi.model.Photo', 'com.sopromadze.blogapi.model.user.User', 'com.sopromadze.blogapi.payload.UserDateAuditPayload', 'lombok.Data', 'java.util.ArrayList', 'java.util.Collections', 'java.util.List'] |
| 概述说明 | AlbumRequest类包含ID、标题、用户和照片列表，提供获取和设置照片的方法，确保照片列表不可变。 |

# 说明

AlbumRequest类是一个继承自UserDateAuditPayload的数据传输对象，用于处理相册相关请求。该类包含四个主要字段：id表示相册唯一标识，title存储相册标题，user关联所属用户，photo保存照片列表。通过getPhoto方法获取照片列表时会返回新创建的ArrayList副本，确保原始列表不被修改。setPhoto方法在设置照片列表时，会将其转换为不可修改的列表以保证数据安全性。整个类使用@Data注解自动生成常用方法。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| AlbumRequest | class | AlbumRequest类继承UserDateAuditPayload，包含id、title、user和photo字段，提供不可变photo列表的get/set方法。 |



## 类 AlbumRequest

|      |      |
|------|------|
| 访问范围 | @Data;public |
| 类型 | class |
| 名称 | AlbumRequest |
| 说明 | AlbumRequest类继承UserDateAuditPayload，包含id、title、user和photo字段，提供不可变photo列表的get/set方法。 |


### UML类图

```mermaid
classDiagram
    class UserDateAuditPayload {
        <<Interface>>
    }
    
    class AlbumRequest {
        -Long id
        -String title
        -User user
        -List~Photo~ photo
        +List~Photo~ getPhoto()
        +void setPhoto(List~Photo~ photo)
    }
    
    class User {
    }
    
    class Photo {
    }
    
    AlbumRequest --|> UserDateAuditPayload : 继承
    AlbumRequest --> User : 关联
    AlbumRequest --> Photo : 关联
```

这段类图展示了AlbumRequest类继承自UserDateAuditPayload接口，并包含User和Photo类的关联关系。AlbumRequest具有id、title等私有属性，以及处理photo列表的公有方法，其中setPhoto方法会将输入列表转为不可修改列表，getPhoto方法返回列表副本。类结构体现了数据封装和不变性设计原则。


### 内部方法调用关系图

```mermaid
graph TD
    A["类AlbumRequest"]
    B["继承: UserDateAuditPayload"]
    C["属性: Long id"]
    D["属性: String title"]
    E["属性: User user"]
    F["属性: List<Photo> photo"]
    G["方法: getPhoto()"]
    H["方法: setPhoto(List<Photo>)"]
    I["逻辑: 返回不可修改的副本"]
    J["逻辑: 处理null值"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    G --> I
    H --> J
```

这段代码定义了一个`AlbumRequest`类，继承自`UserDateAuditPayload`，包含四个属性：`id`、`title`、`user`和`photo`。其中`photo`属性的getter方法会返回一个不可修改的副本，setter方法会处理null值并将列表设置为不可修改。类使用了`@Data`注解，自动生成常用方法如`equals`、`hashCode`和`toString`。流程图展示了类的继承关系、属性结构以及关键方法逻辑，特别突出了对`photo`属性的保护性拷贝和不可变处理机制。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| user | User | 私有用户对象变量。 |
| id | Long | 私有长整型ID字段。 |
| title | String | 声明一个私有的字符串类型变量title。 |
| photo | List<Photo> | 私有照片列表。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getPhoto | List<Photo> | 方法返回照片列表，若原列表为空则返回null，否则返回其副本。 |
| setPhoto | void | 方法setPhoto接收Photo列表参数，若为空则设为null，否则设为不可修改列表。 |




