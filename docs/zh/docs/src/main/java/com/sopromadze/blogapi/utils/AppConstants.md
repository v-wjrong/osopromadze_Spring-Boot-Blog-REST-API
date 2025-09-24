# 基础信息

|      |      |
|------|------|
| 名称 | AppConstants |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/utils/AppConstants.java |
| 包名 | com.sopromadze.blogapi.utils |
| 依赖项 | [] |
| 概述说明 | 定义应用常量：默认分页参数、实体名称及权限提示信息。 |

# 说明

这是一个名为AppConstants的公共类，包含多个静态常量字段。这些常量定义了默认分页参数（页码0和每页大小30）、最大分页限制30，以及多个实体名称字符串常量如Photo、Album、User等。还包括创建时间字段名createdAt、ID字段名id、用户名username，以及一个权限错误提示信息字符串。这些常量主要用于统一管理应用程序中的固定值和配置参数。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| AppConstants | class | AppConstants类定义了默认分页参数、常用字段名和模型名称常量，包括页码、页数、创建时间、ID及各类模型名，如相册、用户等，并包含无权限操作的提示信息。 |



## 类 AppConstants

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | AppConstants |
| 说明 | AppConstants类定义了默认分页参数、常用字段名和模型名称常量，包括页码、页数、创建时间、ID及各类模型名，如相册、用户等，并包含无权限操作的提示信息。 |


### UML类图

```mermaid
classDiagram
    class AppConstants {
        <<final>> 
        +String DEFAULT_PAGE_NUMBER = "0"
        +String DEFAULT_PAGE_SIZE = "30"
        +int MAX_PAGE_SIZE = 30
        +String CREATED_AT = "createdAt"
        +String ID = "id"
        +String PHOTO = "Photo"
        +String ALBUM = "Album"
        +String USERNAME = "username"
        +String USER = "User"
        +String CATEGORY = "Category"
        +String TAG = "Tag"
        +String POST = "Post"
        +String TODO = "ToDo"
        +String YOU_DON_T_HAVE_PERMISSION_TO_MAKE_THIS_OPERATION
    }
```

该代码定义了一个名为`AppConstants`的公共类，其中包含多个静态常量字段，用于存储应用程序中的常用字符串和数值常量。这些常量包括分页参数默认值、实体名称以及权限错误消息等，便于在代码中统一引用和维护。由于所有字段均为`public static final`，表明这是一个不可变的工具类，主要用于集中管理全局常量。


### 内部方法调用关系图

```mermaid
graph TD
    A["类AppConstants"]
    B["常量: DEFAULT_PAGE_NUMBER = '0'"]
    C["常量: DEFAULT_PAGE_SIZE = '30'"]
    D["常量: MAX_PAGE_SIZE = 30"]
    E["常量: CREATED_AT = 'createdAt'"]
    F["常量: ID = 'id'"]
    G["常量: PHOTO = 'Photo'"]
    H["常量: ALBUM = 'Album'"]
    I["常量: USERNAME = 'username'"]
    J["常量: USER = 'User'"]
    K["常量: CATEGORY = 'Category'"]
    L["常量: TAG = 'Tag'"]
    M["常量: POST = 'Post'"]
    N["常量: TODO = 'ToDo'"]
    O["常量: YOU_DON_T_HAVE_PERMISSION... = 'You don't have permission...'"]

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
    A --> M
    A --> N
    A --> O
```

这段代码定义了一个名为AppConstants的公共类，其中包含15个静态常量字段，主要用于存储应用程序中的各种配置值和字符串常量。这些常量包括分页默认值(如DEFAULT_PAGE_NUMBER)、最大页面大小限制(MAX_PAGE_SIZE)、各种模型名称(如USER、PHOTO)以及权限错误提示信息等。这些常量在整个应用程序中可以被直接引用，避免了魔法值的出现，提高了代码的可维护性和可读性。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| ALBUM = "Album" | String | 定义了一个公共静态常量字符串ALBUM，值为"Album"。 |
| DEFAULT_PAGE_NUMBER = "0" | String | 定义静态常量DEFAULT_PAGE_NUMBER，默认值为字符串"0"。 |
| TODO = "ToDo" | String | 定义静态常量字符串TODO，值为"ToDo"。 |
| USERNAME = "username" | String | 定义了一个公共静态常量字符串USERNAME，值为"username"。 |
| CREATED_AT = "createdAt" | String | 定义静态常量字符串CREATED_AT，值为"createdAt"。 |
| POST = "Post" | String | 定义了一个公共静态常量字符串POST，值为"Post"。 |
| DEFAULT_PAGE_SIZE = "30" | String | 代码定义了一个公共静态常量DEFAULT_PAGE_SIZE，值为字符串"30"。 |
| ID = "id" | String | 定义了一个公共静态常量字符串ID，值为"id"。 |
| YOU_DON_T_HAVE_PERMISSION_TO_MAKE_THIS_OPERATION = "You don't have permission to make this operation" | String | 静态常量字符串，表示无权限执行操作的错误提示信息。 |
| PHOTO = "Photo" | String | 定义静态常量PHOTO，值为"Photo"。 |
| TAG = "Tag" | String | 定义静态常量字符串TAG，值为"Tag"。 |
| MAX_PAGE_SIZE = 30 | int | 定义静态常量MAX_PAGE_SIZE，值为30，表示最大页面大小。 |
| CATEGORY = "Category" | String | 定义了一个公共静态常量字符串CATEGORY，值为"Category"。 |
| USER = "User" | String | 定义了一个公共静态常量字符串USER，值为"User"。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|




