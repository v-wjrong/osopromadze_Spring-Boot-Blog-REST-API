# Basic Information

|      |      |
|------|------|
| Name | BlogapiException |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/exception/BlogapiException.java |
| Package Name | com.sopromadze.blogapi.exception |
| Dependencies | ['org.springframework.http.HttpStatus'] |
| Brief Description | The custom exception class `BlogapiException` extends `RuntimeException`, including an HTTP status code and error message, and provides two constructors. |

# Description

The content describes a custom exception class named BlogapiException, which extends RuntimeException. This class includes two main attributes: status represents the HTTP status code, and message stores the exception information. It provides two constructors: one accepts only the status code and message, while the other additionally accepts a Throwable parameter for passing underlying exceptions. It also offers public methods to retrieve the status and message. This class is used to handle exceptional cases in the blog API.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| BlogapiException | class | Custom exception class BlogapiException, extending RuntimeException, containing HTTP status code and error message, providing two constructor methods. |



## Class BlogapiException

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | BlogapiException |
| Description | Custom exception class BlogapiException, extending RuntimeException, containing HTTP status code and error message, providing two constructor methods. |


### UML Class Diagram

```mermaid
classDiagram
    class BlogapiException {
        -HttpStatus status
        -String message
        -serialVersionUID: long = -6593330219878485669L
        +BlogapiException(HttpStatus status, String message)
        +BlogapiException(HttpStatus status, String message, Throwable exception)
        +HttpStatus getStatus()
        +String getMessage()
    }
    BlogapiException --|> RuntimeException : extends
```

This code defines a `BlogapiException` class that extends `RuntimeException`, representing custom exceptions in the blog API. The class includes two private attributes: `status` (HTTP status code) and `message` (exception message), along with two constructors (supporting basic exceptions and exceptions with causes) and corresponding getter methods. By inheriting from the runtime exception, this class can be used to handle error scenarios in the blog API while carrying HTTP status codes and custom error messages.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class BlogapiException"]
    B["Inherits: RuntimeException"]
    C["Property: HttpStatus status"]
    D["Property: String message"]
    E["Constructor: BlogapiException(HttpStatus, String)"]
    F["Constructor: BlogapiException(HttpStatus, String, Throwable)"]
    G["Method: HttpStatus getStatus()"]
    H["Method: String getMessage()"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
```

This code defines a custom exception class `BlogapiException`, which inherits from `RuntimeException`. It includes two main properties: `status` of type `HttpStatus` and `message` of type `String`. Two constructors are provided for creating exceptions in different scenarios, along with corresponding getter methods to retrieve exception information. This class is primarily used to encapsulate HTTP status codes and error messages, facilitating unified exception handling in blog APIs.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| serialVersionUID = -6593330219878485669L | long | Declare a private static final long serialVersionUID with a value of -6593330219878485669. |
| status | HttpStatus | Private immutable HttpStatus state variable. |
| message | String | Private immutable string variable message. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getStatus | HttpStatus | Methods to Obtain HTTP Status Codes. |
| getMessage | String | This is a Java method that returns the value of a string-type message variable. |




