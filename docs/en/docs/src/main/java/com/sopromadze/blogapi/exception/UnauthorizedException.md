# Basic Information

|      |      |
|------|------|
| Name | UnauthorizedException |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/exception/UnauthorizedException.java |
| Package Name | com.sopromadze.blogapi.exception |
| Dependencies | ['com.sopromadze.blogapi.payload.ApiResponse', 'org.springframework.http.HttpStatus', 'org.springframework.web.bind.annotation.ResponseStatus'] |
| Brief Description | Defined an unauthorized exception class, inheriting from RuntimeException, containing ApiResponse and message attributes, providing various constructors and accessors. |

# Description

This is a custom runtime exception class named UnauthorizedException, which extends RuntimeException. It is used to represent the HTTP 401 Unauthorized status, marked by the @ResponseStatus annotation. The class contains two main attributes: an ApiResponse type apiResponse and a String type message. It provides three constructors: one accepting an ApiResponse parameter, one accepting a message string parameter, and another accepting both message and Throwable parameters. Additionally, it includes getter and setter methods for these attributes. The serial version ID is 1L.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| UnauthorizedException | class | The UnauthorizedException class represents an unauthorized exception, inheriting from RuntimeException, containing ApiResponse and message attributes, and provides multiple constructors along with getter/setter methods. |



## Class UnauthorizedException

|      |      |
|------|------|
| Access Modifier | @ResponseStatus(code = HttpStatus.UNAUTHORIZED);public |
| Type | class |
| Name | UnauthorizedException |
| Description | The UnauthorizedException class represents an unauthorized exception, inheriting from RuntimeException, containing ApiResponse and message attributes, and provides multiple constructors along with getter/setter methods. |


### UML Class Diagram

```mermaid
classDiagram
    class UnauthorizedException {
        -ApiResponse apiResponse
        -String message
        +UnauthorizedException(ApiResponse apiResponse)
        +UnauthorizedException(String message)
        +UnauthorizedException(String message, Throwable cause)
        +ApiResponse getApiResponse()
        +void setApiResponse(ApiResponse apiResponse)
        +String getMessage()
        +void setMessage(String message)
    }
    class ApiResponse {
        <<Interface>>
    }
    UnauthorizedException --> ApiResponse : contains
```

This code defines an `UnauthorizedException` class, which inherits from `RuntimeException` and is used to handle unauthorized exceptions. It contains two main attributes: `apiResponse` of the `ApiResponse` interface type and `message` of the `String` type, along with three constructor methods and corresponding getter and setter methods. The class diagram illustrates the dependency relationship between `UnauthorizedException` and `ApiResponse`, where the former contains the latter as its member variable.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class UnauthorizedException"]
    B["Annotation: @ResponseStatus(code=HttpStatus.UNAUTHORIZED)"]
    C["Field: serialVersionUID = 1L"]
    D["Field: ApiResponse apiResponse"]
    E["Field: String message"]
    F["Constructor: UnauthorizedException(ApiResponse)"]
    G["Constructor: UnauthorizedException(String)"]
    H["Constructor: UnauthorizedException(String, Throwable)"]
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

This flowchart illustrates the complete structure of the UnauthorizedException class, a custom exception class extending RuntimeException. The class contains three fields (including one static constant), three overloaded constructors (accepting ApiResponse, String, or String+Throwable parameters respectively), and four standard getter/setter methods. Marked with @ResponseStatus annotation, it triggers a 401 Unauthorized status code in Spring framework when thrown. The diagram clearly presents the core functionality and data encapsulation approach of this exception class.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| message | String | Declare a private string variable named message. |
| apiResponse | ApiResponse | The private variable apiResponse is of type ApiResponse. |
| serialVersionUID = 1L | long | Defined a private static final serial version ID with a value of 1L. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| setApiResponse | void | Method for setting the API response object, which assigns the passed apiResponse to the apiResponse property of the current object. |
| getApiResponse | ApiResponse | The method returns an apiResponse object. |
| getMessage | String | This is a Java method that returns the value of the string-type message variable. |
| setMessage | void | Methods for setting message content, assigning the input string to the message member variable of the class. |




