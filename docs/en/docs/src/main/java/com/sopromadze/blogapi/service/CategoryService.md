# Basic Information

|      |      |
|------|------|
| Name | CategoryService |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/CategoryService.java |
| Package Name | com.sopromadze.blogapi.service |
| Dependencies | ['com.sopromadze.blogapi.exception.UnauthorizedException', 'com.sopromadze.blogapi.model.Category', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.security.UserPrincipal', 'org.springframework.http.ResponseEntity'] |
| Brief Description | Classification service interface, providing functionalities for paginated query, query by ID, adding, updating, and deleting classifications. Some operations require user permission verification. |

# Description

The interface defines the core functionalities of category management, including paginated retrieval of all categories, querying a single category by ID, adding a new category (requires current user permissions), updating category information (requires permission validation and may throw unauthorized exceptions), and deleting a category (requires permission validation and returns the operation result). All operations revolve around the category entity, involving user permission control and pagination handling.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| CategoryService | interface | The CategoryService interface provides category management functionalities, including paginated queries, retrieval, addition, updates, and deletion of categories, with certain operations requiring user permission verification. |



## Class CategoryService

|      |      |
|------|------|
| Access Modifier | public |
| Type | interface |
| Name | CategoryService |
| Description | The CategoryService interface provides category management functionalities, including paginated queries, retrieval, addition, updates, and deletion of categories, with certain operations requiring user permission verification. |


### UML Class Diagram

```mermaid
classDiagram
    class CategoryService {
        <<Interface>>
        +PagedResponse~Category~ getAllCategories(int page, int size)
        +ResponseEntity~Category~ getCategory(Long id)
        +ResponseEntity~Category~ addCategory(Category category, UserPrincipal currentUser)
        +ResponseEntity~Category~ updateCategory(Long id, Category newCategory, UserPrincipal currentUser) throws UnauthorizedException
        +ResponseEntity~ApiResponse~ deleteCategory(Long id, UserPrincipal currentUser) throws UnauthorizedException
    }

    class PagedResponse~T~ {
        // Generic paginated response class
    }

    class Category {
        // Category entity class
    }

    class ResponseEntity~T~ {
        // HTTP response entity wrapper class
    }

    class UserPrincipal {
        // User authentication information class
    }

    class ApiResponse {
        // Generic API response class
    }

    class UnauthorizedException {
        // Unauthorized exception class
    }

    CategoryService --> PagedResponse : uses
    CategoryService --> Category : operates
    CategoryService --> ResponseEntity : returns
    CategoryService --> UserPrincipal : depends
    CategoryService --> ApiResponse : returns
    CategoryService --> UnauthorizedException : may throw
```

This class diagram illustrates a category service interface `CategoryService` and its associated classes. The interface defines methods for paginated querying, retrieving, adding, updating, and deleting categories, involving operations on `Category` entities, `UserPrincipal` authentication, `PagedResponse` pagination encapsulation, and exception handling. All methods return a unified `ResponseEntity` response structure, with update and delete operations potentially throwing `UnauthorizedException`. Generic classes are annotated with `~T~` syntax, and interfaces are marked with `<<Interface>>`.


### Internal Method Call Graph

```mermaid
graph TD
    A["Interface CategoryService"]
    B["Method: PagedResponse<Category> getAllCategories(int page, int size)"]
    C["Method: ResponseEntity<Category> getCategory(Long id)"]
    D["Method: ResponseEntity<Category> addCategory(Category category, UserPrincipal currentUser)"]
    E["Method: ResponseEntity<Category> updateCategory(Long id, Category newCategory, UserPrincipal currentUser)"]
    F["Exception: throws UnauthorizedException"]
    G["Method: ResponseEntity<ApiResponse> deleteCategory(Long id, UserPrincipal currentUser)"]
    H["Exception: throws UnauthorizedException"]

    A --> B
    A --> C
    A --> D
    A --> E
    E -.-> F
    A --> G
    G -.-> H
```

This flowchart illustrates the structure of the CategoryService interface, which includes 5 core methods and their relationships. The interface defines CRUD operations for categories, with updateCategory and deleteCategory methods potentially throwing unauthorized exceptions. Each method explicitly specifies return types and parameters, demonstrating key functionalities such as paginated queries and user permission control. Solid arrows indicate method ownership by the interface, while dashed arrows represent exception associations.

### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| deleteCategory | ResponseEntity<ApiResponse> | Delete the specified category, requires user authorization, returns the response entity upon success, throws an unauthorized exception upon failure. |
| getCategory | ResponseEntity<Category> | Get the classification entity object with the specified ID. |
| getAllCategories | PagedResponse<Category> | Retrieve all categories with pagination, parameters include page number and items per page, returns a paginated response object. |
| updateCategory | ResponseEntity<Category> | Update category interface, requires providing ID and new category data, verifies current user permissions, throws unauthorized exception on failure. |
| addCategory | ResponseEntity<Category> | Add a classification interface that receives a classification object and current user information, and returns a response entity containing the classification. |




