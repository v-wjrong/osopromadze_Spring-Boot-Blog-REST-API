# Basic Information

|      |      |
|------|------|
| Name | PhotoResponse |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/PhotoResponse.java |
| Package Name | com.sopromadze.blogapi.payload |
| Dependencies | ['lombok.Data'] |
| Brief Description | The PhotoResponse class contains fields such as photo ID, title, URL, thumbnail URL, and album ID, which are used to encapsulate photo response data. |

# Description

PhotoResponse is a Java class used to represent photo response data. This class contains five private fields: id (unique identifier), title (photo title), url (photo link), thumbnailUrl (thumbnail link), and albumId (associated album ID). The @Data annotation automatically generates getter, setter, and other methods. The class defines a constructor to initialize all field values. This structure is primarily used to encapsulate photo-related data, facilitating its transfer and processing within the system.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| PhotoResponse | class | The PhotoResponse class includes the photo ID, title, URL, thumbnail URL, and the ID of the album it belongs to, using the @Data annotation to simplify the code. |



## Class PhotoResponse

|      |      |
|------|------|
| Access Modifier | @Data;public |
| Type | class |
| Name | PhotoResponse |
| Description | The PhotoResponse class includes the photo ID, title, URL, thumbnail URL, and the ID of the album it belongs to, using the @Data annotation to simplify the code. |


### UML Class Diagram

```mermaid
classDiagram
    class PhotoResponse {
        -Long id
        -String title
        -String url
        -String thumbnailUrl
        -Long albumId
        +PhotoResponse(Long id, String title, String url, String thumbnailUrl, Long albumId)
        +Long getId()
        +String getTitle()
        +String getUrl()
        +String getThumbnailUrl()
        +Long getAlbumId()
        +void setId(Long id)
        +void setTitle(String title)
        +void setUrl(String url)
        +void setThumbnailUrl(String thumbnailUrl)
        +void setAlbumId(Long albumId)
    }
```

This class diagram describes a photo response entity `PhotoResponse`, which contains five private attributes: id, title, url, thumbnailUrl, and albumId. The `@Data` annotation automatically generates getter/setter methods. The diagram clearly illustrates the complete structure of this data class, including the constructor and all property access methods, making it suitable for encapsulating and transmitting photo information.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class PhotoResponse"]
    B["Field: Long id"]
    C["Field: String title"]
    D["Field: String url"]
    E["Field: String thumbnailUrl"]
    F["Field: Long albumId"]
    G["Constructor: PhotoResponse(Long id, String title, String url, String thumbnailUrl, Long albumId)"]
    H["Lombok Annotation: @Data"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A -.-> H
```

This code defines a class named PhotoResponse for encapsulating photo-related response data. The class contains five private fields: id, title, url, thumbnailUrl, and albumId, representing the photo's unique identifier, title, original image URL, thumbnail URL, and associated album ID respectively. The @Data annotation automatically generates getter/setter methods and other boilerplate code, while a full-parameter constructor is provided to initialize all fields. This design concisely implements the encapsulation and transfer functionality for photo data.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| title | String | Declare a private string variable named title. |
| thumbnailUrl | String | Define a private string variable thumbnailUrl to store the thumbnail URL. |
| url | String | Define a private string variable url. |
| id | Long | Private long integer variable id. |
| albumId | Long | Define a private long integer variable albumId to store the album ID. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|




