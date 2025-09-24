# Basic Information

|      |      |
|------|------|
| Name | TagService |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/TagService.java |
| Package Name | com.sopromadze.blogapi.service |
| Dependencies | ['com.sopromadze.blogapi.model.Tag', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.security.UserPrincipal'] |
| Brief Description | The TagService interface provides functionalities for paginated tag retrieval, single tag query, tag addition, update, and deletion, all supporting user permission verification. |

# Description

This interface defines the core functionalities of the tag management service, including paginated retrieval of all tags, querying a single tag by ID, adding a new tag (requires current user permissions), updating a tag with a specified ID (requires current user permissions), and deleting a tag with a specified ID (requires current user permissions). All operations revolve around the Tag entity, involving user permission validation and basic CRUD operations.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| TagService | interface | The TagService interface provides tag management functionalities, including paginated querying, retrieving, adding, updating, and deleting tags. Some methods require user permission verification. |



## Class TagService

|      |      |
|------|------|
| Access Modifier | public |
| Type | interface |
| Name | TagService |
| Description | The TagService interface provides tag management functionalities, including paginated querying, retrieving, adding, updating, and deleting tags. Some methods require user permission verification. |


### UML Class Diagram

```mermaid
classDiagram
    class Tag {
        // Tag entity class
    }

    class UserPrincipal {
        // User credentials class
    }

    class PagedResponse~T~ {
        // Generic paginated response class
    }

    class ApiResponse {
        // Generic API response class
    }

    class TagService {
        <<Interface>>
        +PagedResponse~Tag~ getAllTags(int page, int size)
        +Tag getTag(Long id)
        +Tag addTag(Tag tag, UserPrincipal currentUser)
        +Tag updateTag(Long id, Tag newTag, UserPrincipal currentUser)
        +ApiResponse deleteTag(Long id, UserPrincipal currentUser)
    }

    TagService --> Tag : Operates
    TagService --> UserPrincipal : Validates permissions
    TagService --> PagedResponse : Returns paginated results
    TagService --> ApiResponse : Returns operation results
```

This class diagram illustrates the core structure of the TagService interface and its relationships. TagService defines CRUD operation interfaces for tag management, implementing paginated queries through the generic PagedResponse. All methods involve operations on the Tag entity. The interface relies on UserPrincipal for permission validation and returns results in three types: single object (Tag), paginated collection (PagedResponse), and operation status (ApiResponse), reflecting clear separation of responsibilities and type-safe design.


### Internal Method Call Graph

```mermaid
graph TD
    A["Interface TagService"]
    B["Method: PagedResponse<Tag> getAllTags(int page, int size)"]
    C["Method: Tag getTag(Long id)"]
    D["Method: Tag addTag(Tag tag, UserPrincipal currentUser)"]
    E["Method: Tag updateTag(Long id, Tag newTag, UserPrincipal currentUser)"]
    F["Method: ApiResponse deleteTag(Long id, UserPrincipal currentUser)"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
```

This flowchart illustrates the 5 core methods of the TagService interface. The interface defines operations including paginated tag retrieval, tag query by ID, tag addition (requiring user permissions), tag update (requiring user permissions), and tag deletion (requiring user permissions). All methods are related to tag management, with 3 methods requiring UserPrincipal parameters for permission validation, reflecting security control requirements in the business logic. The arrows indicate the hierarchical relationship between the interface and its methods, clearly presenting the functional boundaries of the API.

### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| updateTag | Tag | Update Tag Method: Modify tag information based on ID and user permissions. |
| getAllTags | PagedResponse<Tag> | Get paginated tag list, with parameters for page number and items per page, returns tag data for the specified page. |
| getTag | Tag | Method to retrieve a label object by ID. |
| addTag | Tag | Method for adding tags, requires passing in the tag object and the current user, returns the added tag. |
| deleteTag | ApiResponse | Delete Tag Interface: Delete the specified tag based on ID and current user permissions. |




