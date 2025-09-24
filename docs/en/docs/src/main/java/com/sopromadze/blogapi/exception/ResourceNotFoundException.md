# Basic Information

|      |      |
|------|------|
| Name | ResourceNotFoundException |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/exception/ResourceNotFoundException.java |
| Package Name | com.sopromadze.blogapi.exception |
| Dependencies | ['com.sopromadze.blogapi.payload.ApiResponse', 'org.springframework.http.HttpStatus', 'org.springframework.web.bind.annotation.ResponseStatus'] |
| Brief Description | The `ResourceNotFoundException` class is used to handle resource not found exceptions, including the resource name, field name, and field value. It automatically generates an error message and returns an `ApiResponse`. |

# Description

This is a custom exception class named ResourceNotFoundException, which extends RuntimeException. It is used to handle cases where a resource is not found, accompanied by an HTTP status code of 404. The class includes three attributes: resource name, field name, and field value, along with their corresponding getter methods. It also contains an ApiResponse-type attribute, generated through a private method setApiResponse, which produces a response object containing error information. The exception message will display formatted details of the missing resource. The class implements the Serializable interface and defines a serial version UID.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| ResourceNotFoundException | class | The ResourceNotFoundException class is used for resource not found exceptions, including the resource name, field name, and value. It automatically generates an error message and returns an ApiResponse response. |



## Class ResourceNotFoundException

|      |      |
|------|------|
| Access Modifier | @ResponseStatus(value = HttpStatus.NOT_FOUND);public |
| Type | class |
| Name | ResourceNotFoundException |
| Description | The ResourceNotFoundException class is used for resource not found exceptions, including the resource name, field name, and value. It automatically generates an error message and returns an ApiResponse response. |


### UML Class Diagram

```mermaid
classDiagram
    class ResourceNotFoundException {
        -ApiResponse apiResponse
        -String resourceName
        -String fieldName
        -Object fieldValue
        +ResourceNotFoundException(String resourceName, String fieldName, Object fieldValue)
        +String getResourceName()
        +String getFieldName()
        +Object getFieldValue()
        +ApiResponse getApiResponse()
        -void setApiResponse()
    }

    class ApiResponse {
        <<Interface>>
        +Boolean success
        +String message
    }

    ResourceNotFoundException --> ApiResponse : depends on
```

This code defines a ResourceNotFoundException class, which is a runtime exception used to indicate that a resource was not found. The class includes attributes such as resource name, field name, and field value, and generates an ApiResponse object containing error messages through the setApiResponse method. ApiResponse is an interface used to encapsulate response status and messages. The class diagram clearly illustrates the dependency relationship between ResourceNotFoundException and ApiResponse.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class ResourceNotFoundException"]
    B["Annotation: @ResponseStatus(HttpStatus.NOT_FOUND)"]
    C["Field: serialVersionUID = 1L"]
    D["Field: transient ApiResponse apiResponse"]
    E["Field: String resourceName"]
    F["Field: String fieldName"]
    G["Field: Object fieldValue"]
    H["Constructor: ResourceNotFoundException(resourceName, fieldName, fieldValue)"]
    I["Method: getResourceName()"]
    J["Method: getFieldName()"]
    K["Method: getFieldValue()"]
    L["Method: getApiResponse()"]
    M["Private Method: setApiResponse()"]
    N["Create Message: String.format(...)"]
    O["Initialization: apiResponse = new ApiResponse(false, message)"]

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
    A -.-> M
    M --> N
    M --> O
```

This code defines a custom exception class `ResourceNotFoundException` for handling resource-not-found scenarios. The flowchart illustrates the class structure, including annotations, fields, constructor, and methods. The private method `setApiResponse()` formats error messages and initializes the `apiResponse` object, while other methods retrieve exception-related resource names, field names, and field values. The exception class is marked with the `@ResponseStatus` annotation to return an HTTP 404 status code response.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| apiResponse | ApiResponse | The private temporary variable apiResponse is of type ApiResponse. |
| fieldValue | Object | The private field `fieldValue`, of type `Object`. |
| resourceName | String | Private string variable resourceName. |
| serialVersionUID = 1L | long | Declare a private static final long serialVersionUID and initialize it with 1L. |
| fieldName | String | Private string type field fieldName. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getResourceName | String | Methods to obtain the resource name, returns a string-type resourceName. |
| getFieldName | String | This is a Java method that returns the field name fieldName of type String. |
| getApiResponse | ApiResponse | Public method to obtain apiResponse, returns an object of type ApiResponse. |
| getFieldValue | Object | Returns the value of the field fieldValue. |
| setApiResponse | void | The method `setApiResponse` creates an error message and assigns it to `apiResponse`, with the message format being "Resource not found: field value". |




