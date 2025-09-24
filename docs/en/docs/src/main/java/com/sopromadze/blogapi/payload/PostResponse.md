# Basic Information

|      |      |
|------|------|
| Name | PostResponse |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/PostResponse.java |
| Package Name | com.sopromadze.blogapi.payload |
| Dependencies | ['lombok.Data', 'java.util.ArrayList', 'java.util.Collections', 'java.util.List'] |
| Brief Description | The PostResponse class includes fields for title, body, category, and tags. Tags are returned as a copy via getTags, while setTags is configured to use an unmodifiable list. |

# Description

The PostResponse class is a Java class containing post response data, with three string-type attributes: title, body, and category, as well as a string list-type attribute called tags. The class provides a getTags method, which returns a copy of the tags list or null; the setTags method ensures the passed tags list is unmodifiable or set to null. The class uses the @Data annotation to simplify the code.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| PostResponse | class | The PostResponse class contains fields for title, body, category, and tags. Tags are returned as a copy via getTags, while setTags assigns an unmodifiable list of tags. |



## Class PostResponse

|      |      |
|------|------|
| Access Modifier | @Data;public |
| Type | class |
| Name | PostResponse |
| Description | The PostResponse class contains fields for title, body, category, and tags. Tags are returned as a copy via getTags, while setTags assigns an unmodifiable list of tags. |


### UML Class Diagram

```mermaid
classDiagram
    class PostResponse {
        -String title
        -String body
        -String category
        -List~String~ tags
        +List~String~ getTags()
        +void setTags(List~String~ tags)
    }
```

This code defines a class named `PostResponse`, which represents post response data. The class contains four private fields: title, body, category, and tags. Special attention should be paid to the handling of the tags field: the `getTags()` method returns a copy of the tags list or null, while the `setTags()` method ensures the passed tags list cannot be modified via `Collections.unmodifiableList()`, reflecting the concept of defensive programming. The entire class automatically generates common methods through the `@Data` annotation, but explicitly overrides the getter/setter related to tags to achieve specific immutable collection requirements.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class PostResponse"]
    B["Property: String title"]
    C["Property: String body"]
    D["Property: String category"]
    E["Property: List<String> tags"]
    F["Method: getTags()"]
    G["Method: setTags(List<String> tags)"]
    H["Logic: Returns tags copy or null"]
    I["Logic: Sets unmodifiable tags or null"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    F --> H
    G --> I
```

This flowchart illustrates the structure of the PostResponse class, containing four properties and two core methods. The getTags() method returns a defensive copy of the tags list, while setTags() implements immutable collection setting via Collections.unmodifiableList, reflecting design principles of data encapsulation and thread safety. The class automatically generates basic methods through @Data annotation but manually implements special handling logic for the tags field.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| body | String | Private string type variable body. |
| title | String | Declare a private string variable named title. |
| tags | List<String> | Private string list tags. |
| category | String | Declare a private string variable category. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| setTags | void | The method `setTags` accepts a list of strings `tags`. If it is empty, it is set to `null`; otherwise, it is converted to an unmodifiable list and assigned to the member variable `tags`. |
| getTags | List<String> | This method returns a copy of a string list. If the original list is empty, it returns null; otherwise, it returns a newly created ArrayList to prevent external modifications from affecting internal data. |




