# Basic Information

|      |      |
|------|------|
| Name | ApiResponse |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/ApiResponse.java |
| Package Name | com.sopromadze.blogapi.payload |
| Dependencies | ['com.fasterxml.jackson.annotation.JsonIgnore', 'com.fasterxml.jackson.annotation.JsonProperty', 'com.fasterxml.jackson.annotation.JsonPropertyOrder', 'lombok.Data', 'org.springframework.http.HttpStatus', 'java.io.Serializable'] |
| Brief Description | Defined a Java class named ApiResponse for encapsulating API response data, containing success, message, and status fields, with serialization support. |

# Description

The content describes a Java class named ApiResponse, designed to encapsulate API response data. The class utilizes the @Data annotation to automatically generate getter/setter methods and specifies JSON field order via @JsonPropertyOrder. It contains three main attributes: a boolean type 'success' indicating operation status, a String type 'message' storing response messages, and an HttpStatus type 'status' field ignored by @JsonIgnore. The class implements the Serializable interface and defines a serialVersionUID. It provides three constructors: a no-argument constructor, one with 'success' and 'message' parameters, and another including an additional 'status' parameter. The entire class is designed to standardize API response formats.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| ApiResponse | class | The Java class `ApiResponse` is used for API responses, containing `success`, `message` fields and a hidden `status` field, with support for serialization. |



## Class ApiResponse

|      |      |
|------|------|
| Access Modifier | @Data;@JsonPropertyOrder({;		"success",;		"message";});public |
| Type | class |
| Name | ApiResponse |
| Description | The Java class `ApiResponse` is used for API responses, containing `success`, `message` fields and a hidden `status` field, with support for serialization. |


### UML Class Diagram

```mermaid
classDiagram
    class ApiResponse {
        <<Serializable>>
        -static Long serialVersionUID
        -Boolean success
        -String message
        -HttpStatus status
        +ApiResponse()
        +ApiResponse(Boolean success, String message)
        +ApiResponse(Boolean success, String message, HttpStatus httpStatus)
    }
    // ApiResponse implements the Serializable interface
    // Uses @JsonProperty to annotate JSON serialization fields, @JsonIgnore to mark fields excluded from serialization
```

This code defines a class named ApiResponse, primarily used to encapsulate API response data. The class implements the Serializable interface to support serialization and contains three main fields: success indicating whether the operation was successful, message storing the response message, and status holding the HTTP status code (but excluded from serialization). The class provides three constructors supporting initialization with different parameter combinations. The @Data annotation from Lombok automatically generates getter/setter methods, simplifying the code.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class ApiResponse"]
    B["Static Property: serialVersionUID"]
    C["Instance Property: Boolean success"]
    D["Instance Property: String message"]
    E["Instance Property: HttpStatus status"]
    F["Default Constructor: ApiResponse()"]
    G["Two-arg Constructor: ApiResponse(Boolean, String)"]
    H["Three-arg Constructor: ApiResponse(Boolean, String, HttpStatus)"]
    I["Lombok Annotation: @Data"]
    J["JSON Annotation: @JsonPropertyOrder"]
    K["JSON Annotation: @JsonProperty"]
    L["JSON Annotation: @JsonIgnore"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A -.-> I
    A -.-> J
    C -.-> K
    D -.-> K
    B -.-> L
    E -.-> L
```

This code defines a Java class named ApiResponse, primarily used for encapsulating API response data. The class contains three main properties: success indicates whether the operation was successful, message stores the response message, and status records the HTTP status code (but is not serialized). The @Data annotation from Lombok automatically generates getter/setter methods, while Jackson annotations control JSON serialization behavior. The class provides three constructors to support different levels of initialization granularity, with the status property marked by @JsonIgnore to avoid serialization.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| serialVersionUID = 7702134516418120340L | long | Ignore the static long serialization ID for JSON serialization. |
| success | Boolean | Attribute success, mapped to the JSON field "success" using the @JsonProperty annotation, with a type of Boolean. |
| message | String | Defined a private string variable named message, annotated with JsonProperty to mark it as the JSON property "message". |
| status | HttpStatus | Ignore the HTTP status field in JSON serialization. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|




