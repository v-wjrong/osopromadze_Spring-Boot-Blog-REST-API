# Basic Information

|      |      |
|------|------|
| Name | PostRequest |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/PostRequest.java |
| Package Name | com.sopromadze.blogapi.payload |
| Dependencies | ['lombok.Data', 'javax.validation.constraints.NotBlank', 'javax.validation.constraints.NotNull', 'javax.validation.constraints.Size', 'java.util.ArrayList', 'java.util.Collections', 'java.util.List'] |
| Brief Description | The PostRequest class includes fields for title, body, category ID, and tags. The title must be at least 10 characters, the body must be at least 50 characters, the category ID cannot be empty, and the tag list returns a copy when non-empty and cannot be modified. |

# Description

The `PostRequest` class is a data model that includes fields for title, content, category ID, and a list of tags. The title field is annotated with `@NotBlank` and `@Size` to ensure it is non-empty and has a minimum length of 10. Similarly, the content field requires it to be non-empty with a minimum length of 50. The category ID field uses the `@NotNull` annotation to guarantee it is non-empty. The tags field returns an empty list or a copy via the `getTags` method, while the `setTags` method makes the input list unmodifiable or null. The overall design emphasizes data validation and immutability.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| PostRequest | class | The PostRequest class includes fields for title, body, category ID, and tags. The title must be at least 10 characters, the body at least 50 characters, the category ID cannot be empty, and the tag list is unmodifiable—returning a copy when non-empty. |



## Class PostRequest

|      |      |
|------|------|
| Access Modifier | @Data;public |
| Type | class |
| Name | PostRequest |
| Description | The PostRequest class includes fields for title, body, category ID, and tags. The title must be at least 10 characters, the body at least 50 characters, the category ID cannot be empty, and the tag list is unmodifiable—returning a copy when non-empty. |


### UML Class Diagram

```mermaid
classDiagram
    class PostRequest {
        -@NotBlank @Size(min=10) String title
        -@NotBlank @Size(min=50) String body
        -@NotNull Long categoryId
        -List~String~ tags
        +List~String~ getTags()
        +void setTags(List~String~ tags)
    }
    // Using @Data annotation to auto-generate getter/setter/toString etc.
    // @NotBlank and @Size are validation annotations ensuring fields comply with business rules
    // tags field implements null-safety via getTags() and immutable collection via setTags()
```

This code defines a PostRequest data transfer object containing title, body, category ID, and tags list fields. The class leverages Lombok's @Data annotation to auto-generate basic methods while manually implementing special handling for the tags field: getTags() returns a null-safe copy, and setTags() enforces conversion to an immutable collection. Validation annotations on fields ensure the title has at least 10 characters, body has at least 50 characters, and category ID is non-null, reflecting strict validation mechanisms for API request parameters.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class PostRequest"]
    B["Field: @NotBlank @Size(min=10) String title"]
    C["Field: @NotBlank @Size(min=50) String body"]
    D["Field: @NotNull Long categoryId"]
    E["Field: List<String> tags"]
    F["Method: getTags()"]
    G["Method: setTags(List<String> tags)"]
    H["Logic: Null-safe return for tags"]
    I["Logic: Defensive copy in setter"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    F --> H
    G --> I
```

This flowchart illustrates the structure of the PostRequest class, featuring four core fields and two key methods. Notably, the getTags() method implements null-safe list return, while setTags() employs Collections.unmodifiableList for defensive programming with immutable collections. The @NotBlank and @Size annotations mark field validation constraints, demonstrating the separation of data validation from business logic. The overall structure clearly reflects the request body's data encapsulation and thread-safe handling mechanisms.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| title | String | The code defines a private variable 'title' of string type that is non-empty and has a minimum length of 10. |
| categoryId | Long | Non-empty long integer classification ID |
| body | String | The code defines a non-empty string field named body, with a minimum length of 50 characters. |
| tags | List<String> | A private string list `tags`, used for storing tag information. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getTags | List<String> | The method returns a list of strings, returning an empty list if tags is empty, otherwise returning a copy of tags. |
| setTags | void | This method is used to set the tag list. If the input is null, it will be cleared; otherwise, it will be converted to an unmodifiable list for storage. |




