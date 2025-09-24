# Basic Information

|      |      |
|------|------|
| Name | CategoryController |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/controller/CategoryController.java |
| Package Name | com.sopromadze.blogapi.controller |
| Dependencies | ['com.sopromadze.blogapi.exception.UnauthorizedException', 'com.sopromadze.blogapi.model.Category', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.security.CurrentUser', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.CategoryService', 'com.sopromadze.blogapi.utils.AppConstants', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.http.ResponseEntity', 'org.springframework.security.access.prepost.PreAuthorize', 'org.springframework.web.bind.annotation.DeleteMapping', 'org.springframework.web.bind.annotation.GetMapping', 'org.springframework.web.bind.annotation.PathVariable', 'org.springframework.web.bind.annotation.PostMapping', 'org.springframework.web.bind.annotation.PutMapping', 'org.springframework.web.bind.annotation.RequestBody', 'org.springframework.web.bind.annotation.RequestMapping', 'org.springframework.web.bind.annotation.RequestParam', 'org.springframework.web.bind.annotation.RestController', 'javax.validation.Valid'] |
| Brief Description | This is a Spring Boot CategoryController class that provides CRUD APIs for categories. It includes functionalities for paginated querying, adding (requires USER permission), retrieving a single category, updating (requires USER or ADMIN permission), and deleting (requires USER or ADMIN permission). |

# Description

This is a Spring Boot category controller class that provides category management functionality through REST APIs. It contains five endpoints: retrieving paginated category lists (supports custom page number and size), adding a new category (requires USER role), fetching a single category by ID, updating category information (requires USER or ADMIN role), and deleting a category (requires USER or ADMIN role). All operations are processed by CategoryService for business logic, with some requiring authentication to obtain current user information. Both add and update operations perform request body validation.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| CategoryController | class | This is a category controller in Spring Boot, providing functionalities for paginated queries, adding, retrieving, updating, and deleting categories. Certain operations require user or administrator permissions. |



## Class CategoryController

|      |      |
|------|------|
| Access Modifier | @RestController;@RequestMapping("/api/categories");public |
| Type | class |
| Name | CategoryController |
| Description | This is a category controller in Spring Boot, providing functionalities for paginated queries, adding, retrieving, updating, and deleting categories. Certain operations require user or administrator permissions. |


### UML Class Diagram

```mermaid
classDiagram
    class CategoryController {
        -CategoryService categoryService
        +getAllCategories(Integer page, Integer size) PagedResponse~Category~
        +addCategory(@Valid Category category, @CurrentUser UserPrincipal currentUser) ResponseEntity~Category~
        +getCategory(Long id) ResponseEntity~Category~
        +updateCategory(Long id, @Valid Category category, @CurrentUser UserPrincipal currentUser) ResponseEntity~Category~
        +deleteCategory(Long id, @CurrentUser UserPrincipal currentUser) ResponseEntity~ApiResponse~
    }

    class CategoryService {
        <<Interface>>
        +getAllCategories(Integer page, Integer size) PagedResponse~Category~
        +addCategory(Category category, UserPrincipal currentUser) ResponseEntity~Category~
        +getCategory(Long id) ResponseEntity~Category~
        +updateCategory(Long id, Category category, UserPrincipal currentUser) ResponseEntity~Category~
        +deleteCategory(Long id, UserPrincipal currentUser) ResponseEntity~ApiResponse~
    }

    class PagedResponse~T~ {
        <<GenericType>>
    }

    class ResponseEntity~T~ {
        <<GenericType>>
    }

    class ApiResponse {
    }

    class Category {
    }

    class UserPrincipal {
    }

    CategoryController --> CategoryService : Dependency
    CategoryController --> PagedResponse~Category~ : Returns
    CategoryController --> ResponseEntity~Category~ : Returns
    CategoryController --> ResponseEntity~ApiResponse~ : Returns
    CategoryController --> Category : Parameter
    CategoryController --> UserPrincipal : Parameter
    CategoryService ..|> CategoryController : Implements
```

This class diagram illustrates a typical REST `CategoryController` in Spring Boot and its dependencies. The controller handles category-related CRUD operations through the `CategoryService` interface, returning paginated responses `PagedResponse` or generic responses `ResponseEntity`. The diagram includes generic types, interface implementation relationships, and parameter passing between the controller and DTO/entity classes, fully presenting the collaboration of components in a layered architecture.


### Internal Method Call Graph

```mermaid
graph TD
    A["CategoryController"]
    B["Dependency Injection: @Autowired CategoryService"]
    C["GET /api/categories --> getAllCategories"]
    D["POST /api/categories --> addCategory"]
    E["GET /api/categories/{id} --> getCategory"]
    F["PUT /api/categories/{id} --> updateCategory"]
    G["DELETE /api/categories/{id} --> deleteCategory"]
    H["Invokes: categoryService.getAllCategories"]
    I["Invokes: categoryService.addCategory"]
    J["Invokes: categoryService.getCategory"]
    K["Invokes: categoryService.updateCategory"]
    L["Invokes: categoryService.deleteCategory"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    C --> H
    D --> I
    E --> J
    F --> K
    G --> L
```

This flowchart illustrates the core structure of the CategoryController class in Spring Boot. The controller exposes five RESTful endpoints corresponding to CRUD operations for categories. Each endpoint method delegates business logic to CategoryService, with POST/PUT/DELETE operations requiring authorization. Arrows clearly depict the invocation chain from controller to service layer, while annotating HTTP methods and path mappings.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| categoryService | CategoryService | Use @Autowired to automatically inject an instance of CategoryService. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| deleteCategory | ResponseEntity<ApiResponse> | This is an API endpoint for deleting a category, requiring USER or ADMIN permissions. It accepts a category ID and current user information, invokes the service layer to perform the deletion, and returns a response. |
| updateCategory | ResponseEntity<Category> | This is a Spring Boot PUT endpoint with the path "/{id}", requiring USER or ADMIN permissions. It accepts an ID and a Category object, validates them, calls the service to update the category, and returns a response entity. |
| addCategory | ResponseEntity<Category> | This is a Spring Boot controller method that handles POST requests using @PostMapping, requiring the user to have the USER role. The method accepts a valid Category object and current user information, invokes the service layer to add the category, and returns a response entity. |
| getCategory | ResponseEntity<Category> | This is a Spring Boot GET interface that queries category information by ID and returns a Category object. |
| getAllCategories | PagedResponse<Category> | Retrieve paginated data for all categories, supporting custom page numbers and page sizes, with preset values used by default. |




