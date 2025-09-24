# Basic Information

|      |      |
|------|------|
| Name | AppException |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/exception/AppException.java |
| Package Name | com.sopromadze.blogapi.exception |
| Dependencies | ['org.springframework.http.HttpStatus', 'org.springframework.web.bind.annotation.ResponseStatus'] |
| Brief Description | Custom exception class `AppException`, which extends `RuntimeException`, is marked as a 500 error and provides constructors with message and cause chain parameters. |

# Description

The code defines a custom runtime exception class named `AppException`, which extends `RuntimeException`. The class is annotated with `@ResponseStatus`, setting the HTTP response status code to 500 (`INTERNAL_SERVER_ERROR`). It includes two constructors: one accepts a `String` parameter `message` to set the exception information, while the other additionally accepts a `Throwable` parameter `cause` to specify the exception cause. The class also defines a `serialVersionUID` field for serialization version control.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| AppException | class | The custom exception class `AppException` extends `RuntimeException` and includes two constructors, with a response status code of 500. |



## Class AppException

|      |      |
|------|------|
| Access Modifier | @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR);public |
| Type | class |
| Name | AppException |
| Description | The custom exception class `AppException` extends `RuntimeException` and includes two constructors, with a response status code of 500. |


### UML Class Diagram

```mermaid
classDiagram
    class AppException {
        -long serialVersionUID
        +AppException(String message)
        +AppException(String message, Throwable cause)
    }
    note for AppException "Custom application exception class\nInherits RuntimeException\nAnnotated with 500 error status code"
    
    AppException --|> RuntimeException : Inherits
```

Class diagram description: AppException is a custom runtime exception class that inherits from RuntimeException, annotated with @ResponseStatus as HTTP 500 error status. It contains two constructors: one accepting an error message, and the other accepting both an error message and a cause exception. serialVersionUID is used for serialization version control to ensure compatibility during exception serialization.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class AppException"]
    B["Annotation: @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)"]
    C["Field: static final long serialVersionUID = 1L"]
    D["Constructor: AppException(String message)"]
    E["Constructor: AppException(String message, Throwable cause)"]
    F["Parent Class: RuntimeException"]

    A --> B
    A --> C
    A --> D
    A --> E
    A -.-> F
    D -->|calls| F["super(message)"]
    E -->|calls| F["super(message, cause)"]
```

This code defines a custom exception class AppException, which extends RuntimeException and is annotated with HTTP 500 status code response. The class contains two constructors: one accepting an error message, and another accepting both a message and the cause of the exception. The flowchart illustrates the class structure, annotation, serialization ID field, and the invocation relationship between constructors and their parent class constructor, demonstrating the fundamental design pattern of exception handling.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| serialVersionUID = 1L | long | Declare a private static final long serialVersionUID with an initial value of 1L. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|




