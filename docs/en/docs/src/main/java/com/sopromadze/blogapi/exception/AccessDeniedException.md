# Basic Information

|      |      |
|------|------|
| Name | AccessDeniedException |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/exception/AccessDeniedException.java |
| Package Name | com.sopromadze.blogapi.exception |
| Dependencies | ['com.sopromadze.blogapi.payload.ApiResponse', 'org.springframework.http.HttpStatus', 'org.springframework.web.bind.annotation.ResponseStatus'] |
| Brief Description | Defined an AccessDeniedException class that extends RuntimeException, containing ApiResponse and message attributes, providing multiple constructors, and marked with HTTP 401 status. |

# Description

This is a custom AccessDeniedException class that extends RuntimeException. It uses the @ResponseStatus annotation to return an HTTP 401 Unauthorized status code when the exception is thrown. The class contains two main attributes: apiResponse and message, which store API response information and exception messages, respectively. It provides three constructors: one that accepts an ApiResponse parameter, one that accepts a String message parameter, and one that accepts both a message and a Throwable cause. It also includes getter and setter methods for these attributes. This class is primarily used to handle exceptions when access is denied.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| AccessDeniedException | class | Defined an AccessDeniedException exception class, inheriting from RuntimeException, containing ApiResponse and message attributes, providing multiple constructors for handling unauthorized access. |



## Class AccessDeniedException

|      |      |
|------|------|
| Access Modifier | @ResponseStatus(code = HttpStatus.UNAUTHORIZED);public |
| Type | class |
| Name | AccessDeniedException |
| Description | Defined an AccessDeniedException exception class, inheriting from RuntimeException, containing ApiResponse and message attributes, providing multiple constructors for handling unauthorized access. |


### UML Class Diagram

```mermaid
classDiagram
    class AccessDeniedException {
        -ApiResponse apiResponse
        -String message
        -static long serialVersionUID
        +AccessDeniedException(ApiResponse apiResponse)
        +AccessDeniedException(String message)
        +AccessDeniedException(String message, Throwable cause)
        +ApiResponse getApiResponse()
        +void setApiResponse(ApiResponse apiResponse)
        +String getMessage()
        +void setMessage(String message)
    }

    class ApiResponse {
        <<Interface>>
    }

    AccessDeniedException --> ApiResponse : depends
```

Class diagram description: AccessDeniedException is a custom runtime exception class that extends RuntimeException, used to handle unauthorized access scenarios. It contains two main private fields: apiResponse of type ApiResponse interface and message of type String, along with a static serialization ID. It provides three constructors accepting ApiResponse, String, or String+Throwable parameters respectively. Field access is managed via getter/setter methods, and it maintains a dependency relationship with the ApiResponse interface.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class AccessDeniedException"]
    B["Annotation: @ResponseStatus(code=HttpStatus.UNAUTHORIZED)"]
    C["Field: serialVersionUID = 1L"]
    D["Field: ApiResponse apiResponse"]
    E["Field: String message"]
    F["Constructor: AccessDeniedException(ApiResponse)"]
    G["Constructor: AccessDeniedException(String)"]
    H["Constructor: AccessDeniedException(String, Throwable)"]
    I["Method: getApiResponse()"]
    J["Method: setApiResponse(ApiResponse)"]
    K["Method: getMessage()"]
    L["Method: setMessage(String)"]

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
```

This flowchart illustrates the complete structure of the AccessDeniedException class, including class-level annotations, field attributes, three overloaded constructors, and four member methods. This custom exception class is marked with the @ResponseStatus annotation as HTTP 401 Unauthorized status, provides two ways to store exception information (direct string or ApiResponse object), and adheres to Java exception handling specifications. The flowchart clearly presents the hierarchical relationships between class members, particularly highlighting the design of constructor overloading and property accessors.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| message | String | Declare a private string variable named message. |
| apiResponse | ApiResponse | The private variable apiResponse is of type ApiResponse. |
| serialVersionUID = 1L | long | Declare a private static final serial version UID with a value of 1L. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getApiResponse | ApiResponse | Methods to obtain apiResponse, returns an ApiResponse object. |
| setApiResponse | void | Method for setting the API response object, which assigns the passed apiResponse to the apiResponse property of the current object. |
| getMessage | String | This is a Java method that returns the value of the string-type message variable. |
| setMessage | void | Methods for setting message content, which assign the input string to the class's member variable `message`. |




