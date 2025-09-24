# Basic Information

|      |      |
|------|------|
| Name | PhotoRequest |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/PhotoRequest.java |
| Package Name | com.sopromadze.blogapi.payload |
| Dependencies | ['lombok.Data', 'javax.validation.constraints.NotBlank', 'javax.validation.constraints.NotNull', 'javax.validation.constraints.Size'] |
| Brief Description | The PhotoRequest class contains fields for title, URL, thumbnail URL, and album ID, all with non-null and length validation. |

# Description

This is a Java class named PhotoRequest, used to encapsulate photo-related request data. The class contains four fields: title represents the photo title, which must be non-null and at least 3 characters long; url represents the photo link, which must be non-null and at least 10 characters long; thumbnailUrl represents the thumbnail link, which must be the same as the url; albumId represents the associated album ID, which must be non-null and of type Long. The class uses Lombok's @Data annotation to automatically generate getter, setter, and other methods.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| PhotoRequest | class | The PhotoRequest class includes fields for title, URL, thumbnail URL, and album ID, all with non-null and length validation. |



## Class PhotoRequest

|      |      |
|------|------|
| Access Modifier | @Data;public |
| Type | class |
| Name | PhotoRequest |
| Description | The PhotoRequest class includes fields for title, URL, thumbnail URL, and album ID, all with non-null and length validation. |


### UML Class Diagram

```mermaid
classDiagram
    class PhotoRequest {
        -String title
        -String url
        -String thumbnailUrl
        -Long albumId
        +String getTitle()
        +void setTitle(String title)
        +String getUrl()
        +void setUrl(String url)
        +String getThumbnailUrl()
        +void setThumbnailUrl(String thumbnailUrl)
        +Long getAlbumId()
        +void setAlbumId(Long albumId)
    }
```

This class diagram illustrates a data transfer object (DTO) named PhotoRequest, which contains four private fields: title, url, thumbnailUrl, and albumId. The getter and setter methods for all fields are automatically generated via Lombok's @Data annotation. The fields in the class utilize JSR 303 validation annotations (@NotBlank, @Size, @NotNull) to ensure data validity, where the title must be at least 3 characters long, url and thumbnailUrl must be at least 10 characters long, and albumId cannot be null. This class is primarily used to receive photo-related data uploaded by clients.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class PhotoRequest"]
    B["Property: String title"]
    C["Annotation: @NotBlank"]
    D["Annotation: @Size(min=3)"]
    E["Property: String url"]
    F["Annotation: @NotBlank"]
    G["Annotation: @Size(min=10)"]
    H["Property: String thumbnailUrl"]
    I["Annotation: @NotBlank"]
    J["Annotation: @Size(min=10)"]
    K["Property: Long albumId"]
    L["Annotation: @NotNull"]
    M["Lombok Annotation: @Data"]

    A --> B
    B --> C
    B --> D
    A --> E
    E --> F
    E --> G
    A --> H
    H --> I
    H --> J
    A --> K
    K --> L
    A -.-> M
```

This code defines a PhotoRequest class using Lombok's @Data annotation, containing four properties: title, url, thumbnailUrl, and albumId. Each property has corresponding validation annotations: title must be non-blank with a minimum length of 3, url and thumbnailUrl must be non-blank with a minimum length of 10, and albumId cannot be null. The flowchart clearly illustrates the class structure and hierarchical relationships of annotations, where the @Data annotation implicitly generates getter/setter methods and other functionalities.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| url | String | The code defines a non-empty string variable 'url' with a minimum length of 10. |
| title | String | The code defines a private string variable named title, which is required to be non-empty and have a minimum length of 3 characters. |
| thumbnailUrl | String | The code defines a non-empty string variable `thumbnailUrl` with a minimum length of 10. |
| albumId | Long | Non-empty long integer album ID |

### Method List

| Name  | Type  | Description |
|-------|-------|------|




