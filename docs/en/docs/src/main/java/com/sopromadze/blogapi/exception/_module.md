# Basic Information

|      |      |
|------|------|
| Name | exception |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/exception |
| Package Name | docs.src.main.java.com.sopromadze.blogapi.exception |
| Brief Description | Describe multiple custom exception classes, including ResponseEntityErrorException, BlogapiException, BadRequestException, UnauthorizedException, AccessDeniedException, AppException, and ResourceNotFoundException, all inheriting from RuntimeException, used to handle API exceptions with different HTTP status codes. RestControllerExceptionHandler serves as a global exception handler to uniformly manage these exceptions. |

# Description

## Overview  
This module serves as the exception handling system for the Spring Boot Blog API, with its core responsibility being the unified encapsulation of various business and system exceptions, providing a standardized error response format. The interface specification adheres to Spring's exception handling mechanism, associating HTTP status codes through the `@ResponseStatus` annotation and supporting the transmission of `ApiResponse` objects or custom error messages. Key data structures include `ApiResponse` (encapsulating error details), `ExceptionResponse` (basic exception response), and the status code/message fields of each exception class. External dependencies are limited to the Spring framework (e.g., the Web module). For example, `BadRequestException` returns a 400 status code, while `ResourceNotFoundException` includes resource location information.  

## Primary Business Scenarios  
The module adopts a global exception handling pattern similar to AOP, with `RestControllerExceptionHandler` acting as the central hub to capture all exceptions and convert them into standardized responses. Business processes cover scenarios such as input validation (e.g., `MethodArgumentNotValidException`), permission control (e.g., `AccessDeniedException`), and resource operations (e.g., `ResourceNotFoundException`). A typical interaction involves throwing specific exceptions to trigger corresponding HTTP status codes, such as returning 401 for unauthorized operations. API integration examples include returning 400 for failed form validation and 500 for system errors. Functional completeness is reflected in the end-to-end exception handling coverage, from client errors to server failures.


### Package Internal Structure View

```mermaid
graph TD
    exception --> ResponseEntityErrorException.java
    exception --> BlogapiException.java
    exception --> BadRequestException.java
    exception --> UnauthorizedException.java
    exception --> AccessDeniedException.java
    exception --> AppException.java
    exception --> RestControllerExceptionHandler.java
    exception --> ResourceNotFoundException.java
```

This flowchart illustrates the class file structure related to exception handling in a Spring Boot blog API project. All exception classes are directly located under the exception directory, including 8 specific exception handling classes such as ResourceNotFoundException, AccessDeniedException, etc. These classes collectively form the project's exception handling framework.

# File List

| Name   | Type  | Description |
|-------|------|-------------|
| [ResponseEntityErrorException.java](ResponseEntityErrorException.md) | file | Custom runtime exception, encapsulating a ResponseEntity object containing ApiResponse, providing construction and retrieval methods. |
| [BlogapiException.java](BlogapiException.md) | file | The custom exception class BlogapiException extends RuntimeException, including HTTP status code and error message, providing two constructors. |
| [BadRequestException.java](BadRequestException.md) | file | This is a custom BadRequestException class that extends RuntimeException, designed to handle HTTP 400 bad requests. It contains an ApiResponse object and multiple constructors, supporting the passing of error messages and causes. |
| [UnauthorizedException.java](UnauthorizedException.md) | file | Defined an unauthorized exception class that extends RuntimeException, containing ApiResponse and message attributes, with multiple constructors and accessors provided. |
| [AccessDeniedException.java](AccessDeniedException.md) | file | Defined an AccessDeniedException exception class, inheriting from RuntimeException, containing ApiResponse and message attributes, providing multiple constructors, and marked with HTTP 401 status. |
| [AppException.java](AppException.md) | file | Custom exception class `AppException`, which extends `RuntimeException`, is marked as a 500 error and provides constructors with message and cause chain parameters. |
| [RestControllerExceptionHandler.java](RestControllerExceptionHandler.md) | file | Global exception handler that processes various exceptions and returns responses in a unified format, including BlogapiException, unauthorized, bad request, resource not found, access denied, parameter validation failure, parameter type mismatch, unsupported request method, and JSON format errors. |
| [ResourceNotFoundException.java](ResourceNotFoundException.md) | file | The ResourceNotFoundException class is used to handle resource not found exceptions, including the resource name, field name, and field value. It automatically generates error messages and returns an ApiResponse. |


