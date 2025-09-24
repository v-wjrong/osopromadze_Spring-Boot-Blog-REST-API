# Basic Information

|      |      |
|------|------|
| Name | RestControllerExceptionHandler |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/exception/RestControllerExceptionHandler.java |
| Package Name | com.sopromadze.blogapi.exception |
| Dependencies | ['com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.ExceptionResponse', 'org.springframework.http.HttpStatus', 'org.springframework.http.ResponseEntity', 'org.springframework.http.converter.HttpMessageNotReadableException', 'org.springframework.validation.FieldError', 'org.springframework.web.HttpRequestMethodNotSupportedException', 'org.springframework.web.bind.MethodArgumentNotValidException', 'org.springframework.web.bind.annotation.ControllerAdvice', 'org.springframework.web.bind.annotation.ExceptionHandler', 'org.springframework.web.bind.annotation.ResponseBody', 'org.springframework.web.bind.annotation.ResponseStatus', 'org.springframework.web.method.annotation.MethodArgumentTypeMismatchException', 'java.util.ArrayList', 'java.util.List', 'java.util.Objects'] |
| Brief Description | Global exception handler that processes various exceptions and returns responses in a unified format, including BlogapiException, unauthorized access, request errors, resource not found, access denied, parameter validation failure, parameter type mismatch, unsupported request method, and JSON format errors. |

# Description

The `RestControllerExceptionHandler` class is a global exception handler designed to catch and process various types of exceptions. It returns corresponding HTTP status codes and error messages for different exceptions. It primarily handles custom exceptions such as `BlogapiException`, `UnauthorizedException`, `BadRequestException`, `ResourceNotFoundException`, and `AccessDeniedException`, as well as Spring framework exceptions like `MethodArgumentNotValidException`, `MethodArgumentTypeMismatchException`, `HttpRequestMethodNotSupportedException`, and `HttpMessageNotReadableException`. For each exception, it constructs an `ApiResponse` or `ExceptionResponse` object containing error details and returns an appropriate HTTP status code, such as 400, 401, 403, 404, or 405.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| RestControllerExceptionHandler | class | Global exception handler, handling various exceptions such as unauthorized access, request errors, resource not found, etc., and returning API responses in a unified format along with corresponding HTTP status codes. |



## Class RestControllerExceptionHandler

|      |      |
|------|------|
| Access Modifier | @ControllerAdvice;public |
| Type | class |
| Name | RestControllerExceptionHandler |
| Description | Global exception handler, handling various exceptions such as unauthorized access, request errors, resource not found, etc., and returning API responses in a unified format along with corresponding HTTP status codes. |


### UML Class Diagram

```mermaid
classDiagram
    class RestControllerExceptionHandler {
        +resolveException(BlogapiException exception) ResponseEntity~ApiResponse~
        +resolveException(UnauthorizedException exception) ResponseEntity~ApiResponse~
        +resolveException(BadRequestException exception) ResponseEntity~ApiResponse~
        +resolveException(ResourceNotFoundException exception) ResponseEntity~ApiResponse~
        +resolveException(AccessDeniedException exception) ResponseEntity~ApiResponse~
        +resolveException(MethodArgumentNotValidException ex) ResponseEntity~ExceptionResponse~
        +resolveException(MethodArgumentTypeMismatchException ex) ResponseEntity~ExceptionResponse~
        +resolveException(HttpRequestMethodNotSupportedException ex) ResponseEntity~ExceptionResponse~
        +resolveException(HttpMessageNotReadableException ex) ResponseEntity~ExceptionResponse~
    }

    class ApiResponse {
        -Boolean success
        -String message
        +setSuccess(Boolean success)
        +setMessage(String message)
    }

    class ExceptionResponse {
        -List~String~ messages
        -String error
        -int status
        +ExceptionResponse(List~String~ messages, String error, int status)
    }

    class BlogapiException {
        <<Exception>>
        -String message
        -HttpStatus status
        +getMessage() String
        +getStatus() HttpStatus
    }

    class UnauthorizedException {
        <<Exception>>
        -ApiResponse apiResponse
        +getApiResponse() ApiResponse
    }

    class BadRequestException {
        <<Exception>>
        -ApiResponse apiResponse
        +getApiResponse() ApiResponse
    }

    class ResourceNotFoundException {
        <<Exception>>
        -ApiResponse apiResponse
        +getApiResponse() ApiResponse
    }

    class AccessDeniedException {
        <<Exception>>
        -ApiResponse apiResponse
        +getApiResponse() ApiResponse
    }

    RestControllerExceptionHandler --> ApiResponse : constructs
    RestControllerExceptionHandler --> ExceptionResponse : constructs
    RestControllerExceptionHandler --> BlogapiException : handles
    RestControllerExceptionHandler --> UnauthorizedException : handles
    RestControllerExceptionHandler --> BadRequestException : handles
    RestControllerExceptionHandler --> ResourceNotFoundException : handles
    RestControllerExceptionHandler --> AccessDeniedException : handles
```

This class diagram illustrates the core structure of Spring MVC exception handling mechanism. The RestControllerExceptionHandler serves as a unified exception processor, which handles different types of exceptions (such as validation exceptions, resource not found exceptions, etc.) through multiple overloaded methods. Each exception type corresponds to specific HTTP status codes and response body structures (ApiResponse or ExceptionResponse). This design standardizes REST API error responses by encapsulating exception information into structured JSON data returned to clients.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class RestControllerExceptionHandler"]
    B["Method: resolveException(BlogapiException)"]
    C["Method: resolveException(UnauthorizedException)"]
    D["Method: resolveException(BadRequestException)"]
    E["Method: resolveException(ResourceNotFoundException)"]
    F["Method: resolveException(AccessDeniedException)"]
    G["Method: resolveException(MethodArgumentNotValidException)"]
    H["Method: resolveException(MethodArgumentTypeMismatchException)"]
    I["Method: resolveException(HttpRequestMethodNotSupportedException)"]
    J["Method: resolveException(HttpMessageNotReadableException)"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    A --> J

    B --> B1["Retrieve exception message and status code"]
    B --> B2["Construct ApiResponse"]
    B --> B3["Return ResponseEntity"]

    C --> C1["Retrieve predefined ApiResponse"]
    C --> C2["Return 401 response"]

    D --> D1["Retrieve predefined ApiResponse"]
    D --> D2["Return 400 response"]

    E --> E1["Retrieve predefined ApiResponse"]
    E --> E2["Return 404 response"]

    F --> F1["Retrieve predefined ApiResponse"]
    F --> F2["Return 403 response"]

    G --> G1["Extract field error list"]
    G --> G2["Build error message collection"]
    G --> G3["Return 400 response"]

    H --> H1["Construct type mismatch message"]
    H --> H2["Return 400 response"]

    I --> I1["Construct method not supported message"]
    I --> I2["Return 405 response"]

    J --> J1["Construct JSON format error message"]
    J --> J2["Return 400 response"]
```

This code represents a global exception handler in the Spring framework, designed to centrally process different types of exceptions and return standardized error response formats. The flowchart illustrates 9 exception handling methods defined in the class, each corresponding to specific exception types (such as parameter validation exceptions, resource not found exceptions, etc.). These methods extract exception information to construct standardized response bodies (ApiResponse or ExceptionResponse) and ultimately return a ResponseEntity with the appropriate HTTP status code. All methods follow a similar process pattern: catch exception → extract information → encapsulate response → return result, but implement specific handling logic and status codes for different exception types.

### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| resolveException | ResponseEntity<ExceptionResponse> | Handling HTTP method not supported exception, returning a 405 status code and error message, including the unsupported method and a list of supported methods. |
| resolveException | ResponseEntity<ApiResponse> | Handle the BlogapiException and return an ApiResponse entity containing error information and status. |
| resolveException | ResponseEntity<ApiResponse> | Handle the ResourceNotFoundException and return an ApiResponse containing the error message along with HTTP status code 404. |
| resolveException | ResponseEntity<ExceptionResponse> | Handling parameter validation exceptions, collecting field error messages, and returning a 400 status code with error details. |
| resolveException | ResponseEntity<ApiResponse> | Handle the AccessDeniedException and return a FORBIDDEN response containing ApiResponse. |
| resolveException | ResponseEntity<ApiResponse> | Handle unauthorized exceptions, return status code 401 and the API response from the exception. |
| resolveException | ResponseEntity<ExceptionResponse> | Handle HTTP request body parsing exceptions, return a 400 status code and error message, indicating that the request body must be in valid JSON format. |
| resolveException | ResponseEntity<ExceptionResponse> | Handling parameter type mismatch exceptions, returning a 400 error along with an error message that includes the parameter name and expected type. |
| resolveException | ResponseEntity<ApiResponse> | Exception handler for BadRequestException, returning an ApiResponse containing error information and a 400 status code. |




