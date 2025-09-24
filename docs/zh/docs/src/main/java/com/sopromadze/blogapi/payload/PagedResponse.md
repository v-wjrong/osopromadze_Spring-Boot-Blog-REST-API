# 基础信息

|      |      |
|------|------|
| 名称 | PagedResponse |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/PagedResponse.java |
| 包名 | com.sopromadze.blogapi.payload |
| 依赖项 | ['lombok.Data', 'java.util.ArrayList', 'java.util.Collections', 'java.util.List'] |
| 概述说明 | 分页响应类，包含内容列表、页码、每页大小、总元素数、总页数和是否末页标志。内容列表设为不可修改。 |

# 说明

PagedResponse是一个泛型类，用于封装分页查询结果。包含不可修改的内容列表content、当前页码page、每页大小size、总元素数totalElements、总页数totalPages以及标识是否为最后一页的last标志。通过构造函数和setter方法初始化属性，getContent()返回内容副本，setContent()设置不可修改列表。提供isLast()方法检查是否为末页。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| PagedResponse | class | 分页响应类，包含内容列表、页码、页大小、总元素数、总页数和是否末页标志。内容列表不可修改。 |



## 类 PagedResponse

|      |      |
|------|------|
| 访问范围 | @Data;public |
| 类型 | class |
| 名称 | PagedResponse |
| 说明 | 分页响应类，包含内容列表、页码、页大小、总元素数、总页数和是否末页标志。内容列表不可修改。 |


### UML类图

```mermaid
classDiagram
    class PagedResponse~T~ {
        -List~T~ content
        -int page
        -int size
        -long totalElements
        -int totalPages
        -boolean last
        +PagedResponse()
        +PagedResponse(List~T~ content, int page, int size, long totalElements, int totalPages, boolean last)
        +List~T~ getContent()
        +void setContent(List~T~ content)
        +boolean isLast()
    }
```

该代码定义了一个泛型类`PagedResponse<T>`，用于封装分页查询结果。它包含内容列表(content)、当前页码(page)、每页大小(size)、总元素数(totalElements)、总页数(totalPages)和是否最后一页(last)等属性。类中提供了构造方法和getter/setter方法，其中setContent方法会对输入列表进行不可修改处理，getContent方法返回列表的拷贝以确保数据安全性。这个类常用于Web应用的分页数据返回场景。


### 内部方法调用关系图

```mermaid
graph TD
    A["类PagedResponse<T>"]
    B["属性: List<T> content"]
    C["属性: int page"]
    D["属性: int size"]
    E["属性: long totalElements"]
    F["属性: int totalPages"]
    G["属性: boolean last"]
    H["默认构造方法: PagedResponse()"]
    I["带参构造方法: PagedResponse(List<T>, int, int, long, int, boolean)"]
    J["方法: getContent()"]
    K["方法: setContent(List<T>)"]
    L["方法: isLast()"]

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
    A --> L
    I --> K
    I --> C
    I --> D
    I --> E
    I --> F
    I --> G
```

该流程图展示了泛型类PagedResponse<T>的结构，包含6个核心属性（分页内容、页码、页大小等）、2个构造方法（默认构造和全参数构造）以及3个关键方法。特别注意setContent()方法实现了内容不可修改的封装逻辑，而getContent()返回内容副本确保数据安全。构造方法通过箭头明确显示了对setContent()的调用和直接属性赋值两种初始化方式。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| content | List<T> | 私有泛型列表变量content，存储类型为T的元素。 |
| last | boolean | 布尔变量last，表示是否为最后一项。 |
| page | int | 私有整型变量page，用于存储页码或页面编号。 |
| totalElements | long | 私有长整型变量，记录元素总数。 |
| totalPages | int | 私有整型变量totalPages，用于存储总页数。 |
| size | int | 私有整型变量size，用于存储大小信息。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| isLast | boolean | 判断是否为最后一个元素的方法，返回布尔值last。 |
| setContent | void | 设置不可修改的列表内容，若输入为null则置空。 |
| getContent | List<T> | 返回内容列表的副本，若原列表为空则返回null。 |




