# Basic Information

|      |      |
|------|------|
| Name | BadRequestException |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/exception/BadRequestException.java |
| Package Name | com.sopromadze.blogapi.exception |
| Dependencies | ['com.sopromadze.blogapi.payload.ApiResponse', 'org.springframework.http.HttpStatus', 'org.springframework.web.bind.annotation.ResponseStatus'] |
| Brief Description | This is a custom BadRequestException class that inherits from RuntimeException, designed to handle HTTP 400 bad requests. It contains an ApiResponse object and multiple constructors, supporting the passing of error messages and causes. |

# Description

The content defines an exception class named `BadRequestException`, which extends `RuntimeException`. The class is annotated with `@ResponseStatus(HttpStatus.BAD_REQUEST)`, indicating that a 400 status code will be returned when this exception is triggered. The class includes a `serialVersionUID` field and an `ApiResponse`-type `apiResponse` field. It provides three constructors: one that accepts an `ApiResponse` parameter, one that accepts a `String` message parameter, and another that accepts both a `String` message and a `Throwable` cause parameter. It also includes a getter method to retrieve the `apiResponse`.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| BadRequestException | class | BadRequestException is a custom runtime exception, marked as a 400 error, supporting construction via ApiResponse or message string, and may include the exception cause. |



## Class BadRequestException

|      |      |
|------|------|
| Access Modifier | @ResponseStatus(HttpStatus.BAD_REQUEST);public |
| Type | class |
| Name | BadRequestException |
| Description | BadRequestException is a custom runtime exception, marked as a 400 error, supporting construction via ApiResponse or message string, and may include the exception cause. |


### UML Class Diagram

```mermaid
classDiagram
    class BadRequestException {
        -ApiResponse apiResponse
        -static long serialVersionUID
        +BadRequestException(ApiResponse apiResponse)
        +BadRequestException(String message)
        +BadRequestException(String message, Throwable cause)
        +ApiResponse getApiResponse()
    }
    class ApiResponse {
        <<Interface>>
    }
    BadRequestException --> ApiResponse : contains
```

This code defines a BadRequestException class, which extends RuntimeException and is used to handle HTTP 400 bad requests. The class includes a private member variable of type ApiResponse interface, provides three constructors for creating exceptions in different scenarios, and offers a method to retrieve the ApiResponse. The class diagram clearly illustrates the dependency relationship between BadRequestException and ApiResponse, demonstrating the connection between exception handling and API responses.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class BadRequestException"]
    B["Annotation: @ResponseStatus(HttpStatus.BAD_REQUEST)"]
    C["Field: serialVersionUID = 1L"]
    D["Field: ApiResponse apiResponse"]
    E["Constructor: BadRequestException(ApiResponse)"]
    F["Constructor: BadRequestException(String)"]
    G["Constructor: BadRequestException(String, Throwable)"]
    H["Method: getApiResponse()"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
```

This flowchart illustrates the structure of the BadRequestException class, a custom exception class inheriting from RuntimeException. The class includes three constructors accepting an ApiResponse object, an error message string, or both a message and the cause of the exception. Marked with the @ResponseStatus annotation as HTTP 400 error status, it provides a method to retrieve the internal ApiResponse object. The flowchart clearly presents class members and inheritance relationships, suitable for API error handling scenarios.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| apiResponse | ApiResponse | The private variable apiResponse, of type ApiResponse. |
| serialVersionUID = 1L | long | Define the serial version UID 1L to ensure class version compatibility. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getApiResponse | ApiResponse | Common methods for obtaining apiResponse. |




