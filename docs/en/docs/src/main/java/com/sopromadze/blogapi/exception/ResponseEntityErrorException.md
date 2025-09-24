# Basic Information

|      |      |
|------|------|
| Name | ResponseEntityErrorException |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/exception/ResponseEntityErrorException.java |
| Package Name | com.sopromadze.blogapi.exception |
| Dependencies | ['com.sopromadze.blogapi.payload.ApiResponse', 'org.springframework.http.ResponseEntity'] |
| Brief Description | Custom runtime exception, encapsulating a ResponseEntity object containing ApiResponse, providing construction and retrieval methods. |

# Description

ResponseEntityErrorException is a custom exception class that extends RuntimeException, designed to encapsulate a ResponseEntity object containing ApiResponse. This class includes a private, transient-marked apiResponse field, which is initialized via the constructor, and provides a getApiResponse method to retrieve the field value. The serial version UID is -3156815846745801694L.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| ResponseEntityErrorException | class | Custom exception class `ResponseEntityErrorException`, which extends `RuntimeException`, includes a `ResponseEntity<ApiResponse>` member, and provides constructor methods and a method to retrieve `apiResponse`. |



## Class ResponseEntityErrorException

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | ResponseEntityErrorException |
| Description | Custom exception class `ResponseEntityErrorException`, which extends `RuntimeException`, includes a `ResponseEntity<ApiResponse>` member, and provides constructor methods and a method to retrieve `apiResponse`. |


### UML Class Diagram

```mermaid
classDiagram
    class ResponseEntityErrorException {
        -long serialVersionUID
        -transient ResponseEntity~ApiResponse~ apiResponse
        +ResponseEntityErrorException(ResponseEntity~ApiResponse~ apiResponse)
        +ResponseEntity~ApiResponse~ getApiResponse()
    }

    class ResponseEntity~T~ {
        <<Generic>>
    }

    class ApiResponse {
        <<Data Transfer Object>>
    }

    ResponseEntityErrorException --> ResponseEntity : contains
    ResponseEntity --> ApiResponse : generic parameter
```

This class diagram illustrates the structure of the ResponseEntityErrorException exception class, which inherits from RuntimeException and contains a private member apiResponse of the generic type ResponseEntity<ApiResponse>. ResponseEntity is a generic class with its type parameter being ApiResponse (a Data Transfer Object). The exception receives and stores an API response through its constructor and provides a getter method to retrieve the response content, making it suitable for encapsulating error responses during HTTP request handling scenarios.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class ResponseEntityErrorException"]
    B["Inherits: RuntimeException"]
    C["Static field: long serialVersionUID"]
    D["Private field: transient ResponseEntity<ApiResponse> apiResponse"]
    E["Constructor: ResponseEntityErrorException(ResponseEntity<ApiResponse>)"]
    F["Method: getApiResponse()"]

    A --> B
    A --> C
    A --> D
    A --> E
    E --> D
    A --> F
    F --> D
```

This flowchart illustrates the structure of the ResponseEntityErrorException class, which is a custom exception inheriting from RuntimeException. It clearly displays key components: a static serialization ID, a transient field storing API error responses, a constructor accepting response entities, and a getter method to retrieve the response. All elements are connected with proper hierarchical relationships, emphasizing the exception class's encapsulation of response data.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| serialVersionUID = -3156815846745801694L | long | Declare a private static final long serialVersionUID with a value of -3156815846745801694. |
| apiResponse | ResponseEntity<ApiResponse> | The private temporary variable apiResponse, of type ResponseEntity<ApiResponse>, is used to store the API response. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getApiResponse | ResponseEntity<ApiResponse> | Return the API response entity object. |




