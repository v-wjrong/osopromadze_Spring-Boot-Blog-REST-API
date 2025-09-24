# Basic Information

|      |      |
|------|------|
| Name | AppUtils |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/utils/AppUtils.java |
| Package Name | com.sopromadze.blogapi.utils |
| Dependencies | ['com.sopromadze.blogapi.exception.BlogapiException', 'org.springframework.http.HttpStatus'] |
| Brief Description | The `validatePageNumberAndSize` method in the `AppUtils` class is used to validate the page number and size, ensuring that the page number is not less than 0 and the size is not less than 0 nor exceeds `MAX_PAGE_SIZE`; otherwise, it throws an exception. |

# Description

The `validatePageNumberAndSize` method in the `AppUtils` class is used to validate the pagination parameters `page` and `size`. If `page` is less than 0, it throws an exception indicating that the page number cannot be negative; if `size` is less than 0, it throws an exception indicating that the page size cannot be negative; if `size` exceeds the predefined maximum value `MAX_PAGE_SIZE`, it throws an exception indicating that the page size cannot exceed this maximum value. All exceptions are encapsulated using `BlogapiException` and return an HTTP 400 status code.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| AppUtils | class | The validatePageNumberAndSize method in the AppUtils class is used to validate page numbers and sizes, ensuring they are not less than zero and the size does not exceed the maximum limit; otherwise, an exception is thrown. |



## Class AppUtils

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | AppUtils |
| Description | The validatePageNumberAndSize method in the AppUtils class is used to validate page numbers and sizes, ensuring they are not less than zero and the size does not exceed the maximum limit; otherwise, an exception is thrown. |


### UML Class Diagram

```mermaid
classDiagram
    class AppUtils {
        +validatePageNumberAndSize(int page, int size) void
    }

    class BlogapiException {
        +BlogapiException(HttpStatus status, String message)
    }

    class AppConstants {
        <<final>>
        +MAX_PAGE_SIZE int
    }

    class HttpStatus {
        <<enumeration>>
        BAD_REQUEST
        // other enum values...
    }

    AppUtils --> BlogapiException : throws
    AppUtils --> AppConstants : uses
    BlogapiException --> HttpStatus : uses
```

Class Diagram Description: This diagram illustrates the relationships between the AppUtils utility class and other classes. AppUtils validates page numbers and sizes through the validatePageNumberAndSize method, throwing a BlogapiException when parameters are invalid. The exception class relies on the HttpStatus enumeration to represent status codes, while the utility class references the MAX_PAGE_SIZE constant from AppConstants for boundary checks. Together, they form a simple parameter validation logic structure.


### Internal Method Call Graph

```mermaid
graph TD
    A["Method: validatePageNumberAndSize(int page, int size)"]
    B["Condition: page < 0"]
    C["Throw exception: 'Page number cannot be less than zero.'"]
    D["Condition: size < 0"]
    E["Throw exception: 'Size number cannot be less than zero.'"]
    F["Condition: size > MAX_PAGE_SIZE"]
    G["Throw exception: 'Page size must not be greater than MAX_PAGE_SIZE'"]

    A --> B
    B -- Yes --> C
    B -- No --> D
    D -- Yes --> E
    D -- No --> F
    F -- Yes --> G
```

This flowchart illustrates the logical flow of the `validatePageNumberAndSize` method in the `AppUtils` class. The method sequentially checks whether the page number and page size are negative, and whether the page size exceeds the maximum limit. If any condition is met, it throws a `BlogapiException` with a specific error message. The process clearly demonstrates three consecutive validation steps and their corresponding exception handling paths, suitable for pagination parameter validation scenarios.

### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| validatePageNumberAndSize | void | Verify page number and size: the page number should not be less than 0, and the size should not be less than 0 or exceed the maximum limit; otherwise, an exception will be thrown. |




