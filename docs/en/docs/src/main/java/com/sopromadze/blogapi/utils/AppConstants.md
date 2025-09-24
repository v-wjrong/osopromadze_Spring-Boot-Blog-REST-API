# Basic Information

|      |      |
|------|------|
| Name | AppConstants |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/utils/AppConstants.java |
| Package Name | com.sopromadze.blogapi.utils |
| Dependencies | [] |
| Brief Description | Define application constants: default pagination parameters, entity names, and permission prompts. |

# Description

This is a public class named AppConstants, which contains multiple static constant fields. These constants define default pagination parameters (page number 0 and page size 30), a maximum pagination limit of 30, as well as several entity name string constants such as Photo, Album, User, etc. It also includes the creation time field name createdAt, the ID field name id, the username username, and a permission error message string. These constants are primarily used to uniformly manage fixed values and configuration parameters within the application.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| AppConstants | class | The AppConstants class defines default pagination parameters, common field names, and model name constants, including page number, page count, creation time, ID, and various model names such as albums, users, etc. It also contains prompt messages for unauthorized operations. |



## Class AppConstants

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | AppConstants |
| Description | The AppConstants class defines default pagination parameters, common field names, and model name constants, including page number, page count, creation time, ID, and various model names such as albums, users, etc. It also contains prompt messages for unauthorized operations. |


### UML Class Diagram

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

This code defines a public class named `AppConstants`, which contains multiple static constant fields used to store commonly used string and numerical constants within the application. These constants include default values for pagination parameters, entity names, and permission error messages, facilitating unified reference and maintenance in the code. Since all fields are `public static final`, this indicates an immutable utility class primarily designed for centralized management of global constants.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class AppConstants"]
    B["Constant: DEFAULT_PAGE_NUMBER = '0'"]
    C["Constant: DEFAULT_PAGE_SIZE = '30'"]
    D["Constant: MAX_PAGE_SIZE = 30"]
    E["Constant: CREATED_AT = 'createdAt'"]
    F["Constant: ID = 'id'"]
    G["Constant: PHOTO = 'Photo'"]
    H["Constant: ALBUM = 'Album'"]
    I["Constant: USERNAME = 'username'"]
    J["Constant: USER = 'User'"]
    K["Constant: CATEGORY = 'Category'"]
    L["Constant: TAG = 'Tag'"]
    M["Constant: POST = 'Post'"]
    N["Constant: TODO = 'ToDo'"]
    O["Constant: YOU_DON_T_HAVE_PERMISSION... = 'You don't have permission...'"]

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

This code defines a public class named AppConstants containing 15 static constant fields, primarily used to store various configuration values and string constants within the application. These constants include pagination defaults (e.g., DEFAULT_PAGE_NUMBER), maximum page size limits (MAX_PAGE_SIZE), various model names (e.g., USER, PHOTO), and permission error messages. These constants can be directly referenced throughout the application, eliminating the use of magic numbers and improving code maintainability and readability.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| ALBUM = "Album" | String | Defined a public static constant string ALBUM with the value "Album". |
| DEFAULT_PAGE_NUMBER = "0" | String | Define a static constant DEFAULT_PAGE_NUMBER with a default value of the string "0". |
| TODO = "ToDo" | String | Define a static constant string TODO with the value "ToDo". |
| USERNAME = "username" | String | Defined a public static constant string USERNAME with the value "username". |
| CREATED_AT = "createdAt" | String | Define a static constant string CREATED_AT with the value "createdAt". |
| POST = "Post" | String | Defined a public static constant string POST with the value "Post". |
| DEFAULT_PAGE_SIZE = "30" | String | The code defines a public static constant DEFAULT_PAGE_SIZE with the value of string "30". |
| ID = "id" | String | Defined a public static constant string ID with the value "id". |
| YOU_DON_T_HAVE_PERMISSION_TO_MAKE_THIS_OPERATION = "You don't have permission to make this operation" | String | Static constant string representing the error message for unauthorized operation attempts. |
| PHOTO = "Photo" | String | Define a static constant PHOTO with the value "Photo". |
| TAG = "Tag" | String | Define a static constant string TAG with the value "Tag". |
| MAX_PAGE_SIZE = 30 | int | Define a static constant MAX_PAGE_SIZE with a value of 30, representing the maximum page size. |
| CATEGORY = "Category" | String | Defined a public static constant string CATEGORY with the value "Category". |
| USER = "User" | String | Defined a public static constant string USER with the value "User". |

### Method List

| Name  | Type  | Description |
|-------|-------|------|




