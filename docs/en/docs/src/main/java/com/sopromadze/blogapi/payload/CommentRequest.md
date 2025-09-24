# Basic Information

|      |      |
|------|------|
| Name | CommentRequest |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/CommentRequest.java |
| Package Name | com.sopromadze.blogapi.payload |
| Dependencies | ['lombok.Data', 'javax.validation.constraints.NotBlank', 'javax.validation.constraints.Size'] |
| Brief Description | The CommentRequest class contains a non-null body field with a minimum length of 10 characters. |

# Description

This content defines a Java class named CommentRequest, which uses the @Data annotation to automatically generate getter, setter, and other methods. The class contains a private String field called body, annotated with @NotBlank to ensure the field cannot be empty. Additionally, the @Size annotation is used to enforce a minimum length of 10 characters for the body field, with the error message "Comment body must be minimum 10 characters" displayed if the requirement is not met.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| CommentRequest | class | The CommentRequest class contains a non-null body string field with a minimum length of 10. |



## Class CommentRequest

|      |      |
|------|------|
| Access Modifier | @Data;public |
| Type | class |
| Name | CommentRequest |
| Description | The CommentRequest class contains a non-null body string field with a minimum length of 10. |


### UML Class Diagram

```mermaid
classDiagram
    class CommentRequest {
        -String body
        +String getBody()
        +void setBody(String body)
    }
    // Automatically generates getters/setters using Lombok's @Data annotation
    // Includes JSR-303 validation annotations: @NotBlank and @Size
```

Class diagram description: This diagram illustrates a simple data transfer object CommentRequest, which automatically generates getter/setter methods using Lombok's @Data annotation. The class contains a private field body and implements parameter validation through JSR-303 annotations @NotBlank and @Size, requiring the body field to be non-empty with a minimum length of 10 characters. This design is commonly used in request parameter reception scenarios for frameworks like Spring Boot.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class CommentRequest"]
    B["Annotation: @Data"]
    C["Field: String body"]
    D["Annotation: @NotBlank"]
    E["Annotation: @Size(min=10, message='Comment body must be minimum 10 characters')"]

    A --> B
    A --> C
    C --> D
    C --> E
```

This flowchart illustrates the structure of the `CommentRequest` class, a POJO class annotated with Lombok's `@Data`. It contains a `String` field named `body`, which is annotated with `@NotBlank` and `@Size` validation annotations to ensure the field is non-empty and has a minimum length of 10 characters. Through this annotation-driven design, the class achieves concise data validation logic.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| body | String | The field 'body' cannot be empty and must be at least 10 characters long. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|




