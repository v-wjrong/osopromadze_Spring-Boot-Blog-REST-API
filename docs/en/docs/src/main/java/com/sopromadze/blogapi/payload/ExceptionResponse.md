# Basic Information

|      |      |
|------|------|
| Name | ExceptionResponse |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/ExceptionResponse.java |
| Package Name | com.sopromadze.blogapi.payload |
| Dependencies | ['lombok.Data', 'java.time.Instant', 'java.util.ArrayList', 'java.util.Collections', 'java.util.List'] |
| Brief Description | Exception response class, containing error information, status code, message list, and timestamp. The message list is immutable, and the timestamp is automatically generated during construction. |

# Description

This is a Java class named ExceptionResponse, designed to encapsulate exception response information. The class contains four main fields: `error` represents the error type, `status` denotes the status code, `messages` stores a list of error messages, and `timestamp` records the time when the exception occurred. The constructor accepts parameters for the message list, error type, and status code, and automatically sets the current time as the timestamp. The `getMessages` method returns a copy of the message list, while the `setMessages` method ensures data security by converting the input message list into an unmodifiable list. The entire class is designed to standardize the format of exception responses.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| ExceptionResponse | class | Exception response class, containing error information, status code, message list, and timestamp. The message list is set to be unmodifiable, and the timestamp is automatically generated during construction. |



## Class ExceptionResponse

|      |      |
|------|------|
| Access Modifier | @Data;public |
| Type | class |
| Name | ExceptionResponse |
| Description | Exception response class, containing error information, status code, message list, and timestamp. The message list is set to be unmodifiable, and the timestamp is automatically generated during construction. |


### UML Class Diagram

```mermaid
classDiagram
    class ExceptionResponse {
        -String error
        -Integer status
        -List~String~ messages
        -Instant timestamp
        +ExceptionResponse(List~String~ messages, String error, Integer status)
        +List~String~ getMessages()
        +void setMessages(List~String~ messages)
    }
```

This code defines an exception response class `ExceptionResponse` for encapsulating error information. It includes fields for error type, status code, message list, and timestamp. The constructor automatically sets the current timestamp, and the `setMessages` method ensures the immutability of the message list. The `getMessages` method returns a defensive copy of the message list to prevent external modification of internal state. The overall design reflects considerations for data encapsulation and security.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class ExceptionResponse"]
    B["Field: String error"]
    C["Field: Integer status"]
    D["Field: List<String> messages"]
    E["Field: Instant timestamp"]
    F["Constructor: ExceptionResponse(List<String>, String, Integer)"]
    G["Method: getMessages()"]
    H["Method: setMessages(List<String>)"]
    I["Operation: setMessages internal logic"]
    J["Operation: timestamp initialization"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    F --> H
    F --> J
    H --> I["Null check/Create immutable list"]
    G --> D["Defensive copy"]
```

The flowchart depicts the structure of the ExceptionResponse class, including 4 fields and core methods. The constructor triggers setMessages() for immutable list conversion while automatically recording the timestamp. getMessages() implements defensive copying, and setMessages() contains null-checking and immutable list creation logic to ensure thread safety. The overall design embodies data encapsulation and immutability principles.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| messages | List<String> | Declare a private string list variable messages. |
| error | String | The private string-type variable `error` is used to store error messages. |
| timestamp | Instant | Private timestamp field, recording precise time points. |
| status | Integer | Private integer state variables. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getMessages | List<String> | Get the message list, return null if empty, otherwise return a new ArrayList copy. |
| setMessages | void | Set the message list to null if the input is empty; otherwise, set it to an unmodifiable list. |




