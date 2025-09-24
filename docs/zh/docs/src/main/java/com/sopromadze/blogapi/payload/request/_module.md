# 基础信息

|      |      |
|------|------|
| 名称 | request |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/request |
| 包名 | docs.src.main.java.com.sopromadze.blogapi.payload.request |
| 概述说明 | AlbumRequest类包含ID、标题、用户和照片列表，提供获取和设置照片的方法，确保照片列表不可变。 |

# 说明

AlbumRequest类是一个继承自UserDateAuditPayload的数据传输对象，用于处理相册相关请求。该类包含四个主要字段：id表示相册唯一标识，title存储相册标题，user关联所属用户，photo保存照片列表。通过getPhoto方法获取照片列表时会返回新创建的ArrayList副本，确保原始列表不被修改。setPhoto方法在设置照片列表时，会将其转换为不可修改的列表以保证数据安全性。整个类使用@Data注解自动生成常用方法。


### 包内部结构视图

```mermaid
graph TD
    request --> AlbumRequest.java
```

该流程图展示了Spring Boot博客API项目中请求负载模块的简单结构。根节点"request"表示请求负载包路径，其下包含一个具体的请求类文件"AlbumRequest.java"。这种结构体现了典型的Spring Boot项目中请求负载处理模块的组织方式，其中请求类用于封装前端传入的JSON数据。

# 文件列表

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| [AlbumRequest.java](AlbumRequest.md) | file | AlbumRequest类包含ID、标题、用户和照片列表，提供获取和设置照片的方法，确保照片列表不可变。 |


