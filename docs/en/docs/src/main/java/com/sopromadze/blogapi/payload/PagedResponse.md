# Basic Information

|      |      |
|------|------|
| Name | PagedResponse |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/PagedResponse.java |
| Package Name | com.sopromadze.blogapi.payload |
| Dependencies | ['lombok.Data', 'java.util.ArrayList', 'java.util.Collections', 'java.util.List'] |
| Brief Description | Pagination response class, containing a list of content, page number, page size, total number of elements, total number of pages, and an end-of-page flag. The content list is set to be unmodifiable. |

# Description

PagedResponse is a generic class used to encapsulate paginated query results. It contains an unmodifiable content list `content`, the current page number `page`, the page size `size`, the total number of elements `totalElements`, the total number of pages `totalPages`, and a `last` flag indicating whether it is the last page. Properties are initialized via the constructor and setter methods, `getContent()` returns a copy of the content, and `setContent()` sets an unmodifiable list. The `isLast()` method is provided to check if it is the final page.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| PagedResponse | class | Pagination response class, containing a content list, page number, page size, total element count, total page count, and an end-of-page flag. The content list is immutable. |



## Class PagedResponse

|      |      |
|------|------|
| Access Modifier | @Data;public |
| Type | class |
| Name | PagedResponse |
| Description | Pagination response class, containing a content list, page number, page size, total element count, total page count, and an end-of-page flag. The content list is immutable. |


### UML Class Diagram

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

This code defines a generic class `PagedResponse<T>` for encapsulating paginated query results. It contains attributes such as content list (content), current page number (page), page size (size), total elements count (totalElements), total pages count (totalPages), and whether it's the last page (last). The class provides constructor methods and getter/setter methods, where the setContent method processes the input list to make it unmodifiable, and the getContent method returns a copy of the list to ensure data security. This class is commonly used in web applications for returning paginated data.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class PagedResponse<T>"]
    B["Property: List<T> content"]
    C["Property: int page"]
    D["Property: int size"]
    E["Property: long totalElements"]
    F["Property: int totalPages"]
    G["Property: boolean last"]
    H["Default Constructor: PagedResponse()"]
    I["Parameterized Constructor: PagedResponse(List<T>, int, int, long, int, boolean)"]
    J["Method: getContent()"]
    K["Method: setContent(List<T>)"]
    L["Method: isLast()"]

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

This flowchart illustrates the structure of the generic class PagedResponse<T>, which includes 6 core properties (paged content, page number, page size, etc.), 2 constructors (default and full-parameter), and 3 key methods. Special attention should be paid to the setContent() method implementing immutable encapsulation logic, while getContent() returns a content copy to ensure data security. The constructor arrows clearly demonstrate two initialization approaches: calling setContent() and direct property assignment.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| content | List<T> | A private generic list variable `content`, storing elements of type T. |
| last | boolean | The boolean variable `last` indicates whether it is the last item. |
| page | int | The private integer variable `page` is used to store the page number or page identifier. |
| totalElements | long | Private long integer variable, recording the total number of elements. |
| totalPages | int | Private integer variable totalPages, used to store the total number of pages. |
| size | int | Private integer variable `size`, used to store size information. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| isLast | boolean | Method to determine if it is the last element, returns a boolean value `last`. |
| setContent | void | Set the list content to be unmodifiable. If the input is null, set it to empty. |
| getContent | List<T> | Returns a copy of the content list, or null if the original list is empty. |




