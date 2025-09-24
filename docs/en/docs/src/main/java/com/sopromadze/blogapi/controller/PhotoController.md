# Basic Information

|      |      |
|------|------|
| Name | PhotoController |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/controller/PhotoController.java |
| Package Name | com.sopromadze.blogapi.controller |
| Dependencies | ['com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.payload.PhotoRequest', 'com.sopromadze.blogapi.payload.PhotoResponse', 'com.sopromadze.blogapi.security.CurrentUser', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.PhotoService', 'com.sopromadze.blogapi.utils.AppConstants', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.http.HttpStatus', 'org.springframework.http.ResponseEntity', 'org.springframework.security.access.prepost.PreAuthorize', 'org.springframework.web.bind.annotation.DeleteMapping', 'org.springframework.web.bind.annotation.GetMapping', 'org.springframework.web.bind.annotation.PathVariable', 'org.springframework.web.bind.annotation.PostMapping', 'org.springframework.web.bind.annotation.PutMapping', 'org.springframework.web.bind.annotation.RequestBody', 'org.springframework.web.bind.annotation.RequestMapping', 'org.springframework.web.bind.annotation.RequestParam', 'org.springframework.web.bind.annotation.RestController', 'javax.validation.Valid'] |
| Brief Description | The PhotoController provides photo APIs: paginated retrieval, addition (requires user permissions), single photo retrieval, update (requires user or admin permissions), and deletion (requires user or admin permissions). |

# Description

This is a REST controller class named PhotoController, responsible for handling HTTP requests related to photos. It provides five main functionalities: retrieving paginated photo lists (supporting custom page numbers and sizes per page), adding new photos (requiring user role permissions), fetching a single photo's details by ID, updating photo information (requiring user or admin permissions), and deleting photos (requiring user or admin permissions). All operations are processed through PhotoService for business logic and return uniformly formatted responses. Adding, updating, and deleting operations require validating current user permissions, while some operations also require validating the request body data's validity.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| PhotoController | class | The PhotoController provides CRUD interfaces for photos, supports paginated queries, requires user authentication, and allows administrators to modify or delete. |



## Class PhotoController

|      |      |
|------|------|
| Access Modifier | @RestController;@RequestMapping("/api/photos");public |
| Type | class |
| Name | PhotoController |
| Description | The PhotoController provides CRUD interfaces for photos, supports paginated queries, requires user authentication, and allows administrators to modify or delete. |


### UML Class Diagram

```mermaid
classDiagram
    class PhotoController {
        -PhotoService photoService
        +getAllPhotos(Integer page, Integer size) PagedResponse~PhotoResponse~
        +addPhoto(@Valid PhotoRequest photoRequest, @CurrentUser UserPrincipal currentUser) ResponseEntity~PhotoResponse~
        +getPhoto(Long id) ResponseEntity~PhotoResponse~
        +updatePhoto(Long id, @Valid PhotoRequest photoRequest, @CurrentUser UserPrincipal currentUser) ResponseEntity~PhotoResponse~
        +deletePhoto(Long id, @CurrentUser UserPrincipal currentUser) ResponseEntity~ApiResponse~
    }

    class PhotoService {
        <<Interface>>
        +getAllPhotos(Integer page, Integer size) PagedResponse~PhotoResponse~
        +addPhoto(PhotoRequest photoRequest, UserPrincipal currentUser) PhotoResponse
        +getPhoto(Long id) PhotoResponse
        +updatePhoto(Long id, PhotoRequest photoRequest, UserPrincipal currentUser) PhotoResponse
        +deletePhoto(Long id, UserPrincipal currentUser) ApiResponse
    }

    class PhotoRequest {
        // Photo request data model
    }

    class PhotoResponse {
        // Photo response data model
    }

    class PagedResponse~T~ {
        // Generic paginated response class
    }

    class UserPrincipal {
        // Current user information
    }

    class ApiResponse {
        // Generic API response
    }

    PhotoController --> PhotoService : Dependency
    PhotoController --> PhotoRequest : Dependency
    PhotoController --> PhotoResponse : Dependency
    PhotoController --> PagedResponse~PhotoResponse~ : Dependency
    PhotoController --> UserPrincipal : Dependency
    PhotoController --> ApiResponse : Dependency
```

This code represents a Spring Boot REST controller for handling HTTP requests related to photos. The PhotoController depends on the PhotoService interface to implement business logic and utilizes various DTO classes (e.g., PhotoRequest, PhotoResponse) for data transfer. The controller provides endpoints for retrieving all photos (paginated), adding a photo, fetching a single photo, updating a photo, and deleting a photo, with some operations requiring user authentication. The class diagram clearly illustrates the relationships and dependencies among these classes.


### Internal Method Call Graph

```mermaid
graph TD
    A["PhotoController Class"]
    B["Dependency Injection: @Autowired PhotoService"]
    C["GET /api/photos: getAllPhotos"]
    D["POST /api/photos: addPhoto"]
    E["GET /api/photos/{id}: getPhoto"]
    F["PUT /api/photos/{id}: updatePhoto"]
    G["DELETE /api/photos/{id}: deletePhoto"]
    H["Invoke photoService.getAllPhotos"]
    I["Invoke photoService.addPhoto"]
    J["Invoke photoService.getPhoto"]
    K["Invoke photoService.updatePhoto"]
    L["Invoke photoService.deletePhoto"]
    M["Return ResponseEntity"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    C --> H --> M
    D --> I --> M
    E --> J --> M
    F --> K --> M
    G --> L --> M
```

This code represents a Spring Boot REST controller for managing photo resources. It provides functionalities to retrieve all photos, add a photo, get a single photo, update a photo, and delete a photo. Each endpoint corresponds to a different HTTP method and delegates business logic processing to PhotoService, ultimately returning responses in a standardized format. The add, update, and delete operations require user authentication, with support for paginated queries and parameter validation.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| photoService | PhotoService | Automatically inject the PhotoService instance. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getAllPhotos | PagedResponse<PhotoResponse> | Get a paginated response of all photos, with the default page number and size defined by constants. |
| updatePhoto | ResponseEntity<PhotoResponse> | This is a PUT interface with an ID parameter in the path, requiring USER or ADMIN permissions. It accepts a PhotoRequest request body, validates it, and then calls the photoService to update the photo, returning a PhotoResponse and a 200 status code. |
| addPhoto | ResponseEntity<PhotoResponse> | This is a Spring Boot controller method that allows users with the USER role to upload photos via a POST request, returning a response containing photo information along with a 200 status code. |
| getPhoto | ResponseEntity<PhotoResponse> | This is a Spring MVC GET request handling method that retrieves photo information by ID and returns a response with a 200 status code. |
| deletePhoto | ResponseEntity<ApiResponse> | API endpoint for deleting photos, requires USER or ADMIN permissions. It accepts the photo ID and current user information, and returns the operation result. |




