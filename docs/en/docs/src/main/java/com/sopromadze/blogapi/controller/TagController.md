# Basic Information

|      |      |
|------|------|
| Name | TagController |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/controller/TagController.java |
| Package Name | com.sopromadze.blogapi.controller |
| Dependencies | ['com.sopromadze.blogapi.model.Tag', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.security.CurrentUser', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.TagService', 'com.sopromadze.blogapi.utils.AppConstants', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.http.HttpStatus', 'org.springframework.http.ResponseEntity', 'org.springframework.security.access.prepost.PreAuthorize', 'org.springframework.web.bind.annotation.DeleteMapping', 'org.springframework.web.bind.annotation.GetMapping', 'org.springframework.web.bind.annotation.PathVariable', 'org.springframework.web.bind.annotation.PostMapping', 'org.springframework.web.bind.annotation.PutMapping', 'org.springframework.web.bind.annotation.RequestBody', 'org.springframework.web.bind.annotation.RequestMapping', 'org.springframework.web.bind.annotation.RequestParam', 'org.springframework.web.bind.annotation.RestController', 'javax.validation.Valid'] |
| Brief Description | The TagController provides APIs for tag management, including paginated queries, adding, retrieving, updating, and deleting tags. Certain operations require user or administrator permissions. |

# Description

This is a tag management controller class based on the Spring framework, providing CRUD functionality for tags. The class contains five main methods: retrieving paginated tag lists (supporting page number and items-per-page parameters), adding a new tag (requiring user permissions), fetching a single tag by ID, updating a tag (requiring user or admin permissions), and deleting a tag (requiring user or admin permissions). All methods return response objects wrapped in ResponseEntity and handle different HTTP status codes.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| TagController | class | The TagController handles tag-related APIs, including paginated retrieval of all tags, user-added tags, querying by ID, updating, and deleting tags. Some operations require user or administrator permissions. |



## Class TagController

|      |      |
|------|------|
| Access Modifier | @RestController;@RequestMapping("/api/tags");public |
| Type | class |
| Name | TagController |
| Description | The TagController handles tag-related APIs, including paginated retrieval of all tags, user-added tags, querying by ID, updating, and deleting tags. Some operations require user or administrator permissions. |


### UML Class Diagram

```mermaid
classDiagram
    class TagController {
        -TagService tagService
        +getAllTags(Integer page, Integer size) ResponseEntity~PagedResponse~Tag~~
        +addTag(@Valid Tag tag, @CurrentUser UserPrincipal currentUser) ResponseEntity~Tag~
        +getTag(Long id) ResponseEntity~Tag~
        +updateTag(Long id, @Valid Tag tag, @CurrentUser UserPrincipal currentUser) ResponseEntity~Tag~
        +deleteTag(Long id, @CurrentUser UserPrincipal currentUser) ResponseEntity~ApiResponse~
    }

    class TagService {
        <<Interface>>
        +getAllTags(Integer page, Integer size) PagedResponse~Tag~
        +addTag(Tag tag, UserPrincipal currentUser) Tag
        +getTag(Long id) Tag
        +updateTag(Long id, Tag tag, UserPrincipal currentUser) Tag
        +deleteTag(Long id, UserPrincipal currentUser) ApiResponse
    }

    class PagedResponse~T~ {
        +List~T~ content
        +int page
        +int size
        +long totalElements
        +int totalPages
        +boolean last
    }

    class Tag {
        // Tag entity class
    }

    class UserPrincipal {
        // User authentication info class
    }

    class ApiResponse {
        +Boolean success
        +String message
    }

    TagController --> TagService : Dependency
    TagService ..|> Tag : Implements
    PagedResponse~Tag~ --> Tag : Contains
    TagController --> PagedResponse~Tag~ : Returns
    TagController --> ApiResponse : Returns
```

This code demonstrates a Spring Boot REST controller `TagController` that handles CRUD operations for tags through the `TagService` interface. The controller includes five main methods: paginated retrieval of all tags, adding a tag (requires user permission), fetching a single tag, updating a tag (requires user or admin permission), and deleting a tag (requires user or admin permission). The class diagram clearly illustrates the dependency between the controller and service, as well as the structure of return types `PagedResponse`, `Tag`, and `ApiResponse`. Permission control is implemented via `@PreAuthorize` annotation, and parameter validation uses `@Valid` annotation.


### Internal Method Call Graph

```mermaid
graph TD
    A["TagController Class"]
    B["Dependency Injection: TagService tagService"]
    C["GET Method: getAllTags"]
    D["POST Method: addTag"]
    E["GET Method: getTag"]
    F["PUT Method: updateTag"]
    G["DELETE Method: deleteTag"]
    H["Invoke: tagService.getAllTags"]
    I["Return: ResponseEntity<PagedResponse<Tag>>"]
    J["Invoke: tagService.addTag"]
    K["Return: ResponseEntity<Tag>"]
    L["Invoke: tagService.getTag"]
    M["Return: ResponseEntity<Tag>"]
    N["Invoke: tagService.updateTag"]
    O["Return: ResponseEntity<Tag>"]
    P["Invoke: tagService.deleteTag"]
    Q["Return: ResponseEntity<ApiResponse>"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    C --> H --> I
    D --> J --> K
    E --> L --> M
    F --> N --> O
    G --> P --> Q
```

This flowchart illustrates the core structure of the Spring Boot TagController. The controller manages tag data through 5 REST endpoints (GET/POST/PUT/DELETE), each invoking corresponding methods of TagService and returning encapsulated ResponseEntity responses. Notably, the addTag, updateTag, and deleteTag methods incorporate role-based access control (@PreAuthorize), while all modification operations require current user authentication (@CurrentUser). The process clearly demonstrates the controller's role as a service layer proxy and the standard HTTP status code return mechanism.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| tagService | TagService | Automatically inject the TagService instance. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getTag | ResponseEntity<Tag> | This is a Spring MVC GET request handling method that retrieves a tag object by ID and returns an HTTP 200 response. The method path is "/{id}", which accepts a path parameter id, queries through tagService, and returns a Tag object. |
| addTag | ResponseEntity<Tag> | This is a Spring Boot POST interface that requires USER role permissions. It accepts a valid Tag object and current user information, invokes the tagService to add the tag, and returns a response indicating successful creation. |
| updateTag | ResponseEntity<Tag> | This is a Spring Boot PUT interface for updating tags. It requires USER or ADMIN permissions, accepts a tag ID and tag data, and returns the updated tag information. |
| getAllTags | ResponseEntity<PagedResponse<Tag>> | Retrieve a paginated list of all tags, supporting custom page numbers and page sizes, with default values used if not specified, returning HTTP status 200. |
| deleteTag | ResponseEntity<ApiResponse> | Delete Tag API, requires USER or ADMIN permissions, accepts ID parameter, returns operation result. |




