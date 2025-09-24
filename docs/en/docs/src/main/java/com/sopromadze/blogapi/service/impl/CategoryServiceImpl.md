# Basic Information

|      |      |
|------|------|
| Name | CategoryServiceImpl |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/impl/CategoryServiceImpl.java |
| Package Name | com.sopromadze.blogapi.service.impl |
| Dependencies | ['com.sopromadze.blogapi.exception.ResourceNotFoundException', 'com.sopromadze.blogapi.exception.UnauthorizedException', 'com.sopromadze.blogapi.model.Category', 'com.sopromadze.blogapi.model.role.RoleName', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.repository.CategoryRepository', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.CategoryService', 'com.sopromadze.blogapi.utils.AppUtils', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.data.domain.Page', 'org.springframework.data.domain.PageRequest', 'org.springframework.data.domain.Pageable', 'org.springframework.data.domain.Sort', 'org.springframework.http.HttpStatus', 'org.springframework.http.ResponseEntity', 'org.springframework.security.core.authority.SimpleGrantedAuthority', 'org.springframework.stereotype.Service', 'java.util.Collections', 'java.util.List'] |
| Brief Description | CategoryServiceImpl implements the CategoryService interface, providing paginated query, retrieval, creation, update, and deletion functionalities for categories, with support for permission validation. |

# Description

The code implements a classification service class that provides CRUD (Create, Read, Update, Delete) functionality for classifications. It includes methods such as retrieving paginated classification lists, querying classifications by ID, adding classifications, updating classifications, and deleting classifications. Update and delete operations verify the current user's permissions, allowing only the creator or administrator to perform them. Paginated queries support sorting by creation time in descending order and return a response object containing pagination information. All methods handle cases where resources do not exist or unauthorized access occurs, returning appropriate error messages.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| CategoryServiceImpl | class | The CategoryService implementation class provides functionalities for paginated query, query by ID, creation, update, and deletion of categories. Update and deletion operations require creator or administrator permissions. |



## Class CategoryServiceImpl

|      |      |
|------|------|
| Access Modifier | @Service;public |
| Type | class |
| Name | CategoryServiceImpl |
| Description | The CategoryService implementation class provides functionalities for paginated query, query by ID, creation, update, and deletion of categories. Update and deletion operations require creator or administrator permissions. |


### UML Class Diagram

```mermaid
classDiagram
    class CategoryServiceImpl {
        -CategoryRepository categoryRepository
        +PagedResponse~Category~ getAllCategories(int page, int size)
        +ResponseEntity~Category~ getCategory(Long id)
        +ResponseEntity~Category~ addCategory(Category category, UserPrincipal currentUser)
        +ResponseEntity~Category~ updateCategory(Long id, Category newCategory, UserPrincipal currentUser)
        +ResponseEntity~ApiResponse~ deleteCategory(Long id, UserPrincipal currentUser)
    }

    <<Interface>> CategoryService {
        <<Interface>>
        +PagedResponse~Category~ getAllCategories(int page, int size)
        +ResponseEntity~Category~ getCategory(Long id)
        +ResponseEntity~Category~ addCategory(Category category, UserPrincipal currentUser)
        +ResponseEntity~Category~ updateCategory(Long id, Category newCategory, UserPrincipal currentUser)
        +ResponseEntity~ApiResponse~ deleteCategory(Long id, UserPrincipal currentUser)
    }

    class CategoryRepository {
        +Page~Category~ findAll(Pageable pageable)
        +Optional~Category~ findById(Long id)
        +Category save(Category entity)
        +void deleteById(Long id)
    }

    class PagedResponse~T~ {
        +List~T~ content
        +int page
        +int size
        +long totalElements
        +int totalPages
        +boolean last
    }

    class ResponseEntity~T~ {
        +T body
        +HttpStatus statusCode
    }

    class ApiResponse {
        +Boolean success
        +String message
    }

    class UserPrincipal {
        +Long getId()
        +Collection~GrantedAuthority~ getAuthorities()
    }

    CategoryServiceImpl ..|> CategoryService : implements
    CategoryServiceImpl --> CategoryRepository : depends on
    CategoryServiceImpl --> PagedResponse~Category~ : constructs
    CategoryServiceImpl --> ResponseEntity~Category~ : constructs
    CategoryServiceImpl --> ResponseEntity~ApiResponse~ : constructs
    CategoryServiceImpl --> UserPrincipal : depends on
```

Class Diagram Description: The diagram illustrates that the CategoryServiceImpl class implements the CategoryService interface and performs data operations by depending on CategoryRepository. Key functionalities include paginated querying, CRUD operations for categories, utilizing generic response structures like PagedResponse and ResponseEntity, with permission validation via UserPrincipal. All methods strictly adhere to RESTful conventions, returning status codes and standardized response bodies.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class CategoryServiceImpl"]
    B["Dependency Injection: CategoryRepository"]
    C["Method: getAllCategories(int page, int size)"]
    D["Method: getCategory(Long id)"]
    E["Method: addCategory(Category category, UserPrincipal currentUser)"]
    F["Method: updateCategory(Long id, Category newCategory, UserPrincipal currentUser)"]
    G["Method: deleteCategory(Long id, UserPrincipal currentUser)"]
    H["Invocation: AppUtils.validatePageNumberAndSize"]
    I["Invocation: categoryRepository.findAll"]
    J["Invocation: categoryRepository.findById"]
    K["Invocation: categoryRepository.save"]
    L["Invocation: categoryRepository.deleteById"]
    M["Exception Handling: ResourceNotFoundException"]
    N["Exception Handling: UnauthorizedException"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    C --> H
    C --> I
    D --> J
    D --> M
    E --> K
    F --> J
    F --> M
    F --> N
    G --> J
    G --> M
    G --> N
    G --> L
```

Flowchart Description: This flowchart illustrates the core structure and invocation relationships of the CategoryServiceImpl class. The class injects CategoryRepository via @Autowired and contains five main methods: paginated query (getAllCategories), single-record query (getCategory), creation (addCategory), update (updateCategory), and deletion (deleteCategory). Key invocations include parameter validation, database operations (findAll/findById/save/deleteById), and exception handling (ResourceNotFoundException/UnauthorizedException). Permission control is implemented in update and delete methods by validating the current user's authorization.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| categoryRepository | CategoryRepository | Using @Autowired to automatically inject an instance of CategoryRepository. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| deleteCategory | ResponseEntity<ApiResponse> | This method is used to delete a category. It first checks whether the category exists, then verifies if the current user has permission (creator or administrator). If authorized, it proceeds to delete the category and returns a success response; otherwise, it throws an unauthorized exception. |
| updateCategory | ResponseEntity<Category> | Update classification method: Check user permissions, allowing creators or administrators to modify classification names; otherwise, throw an unauthorized exception. Return the modified classification information upon successful update. |
| getAllCategories | PagedResponse<Category> | This method paginates and queries all categories, validates the parameters, sorts them in descending order by creation time, and returns a response object containing pagination information. If no data is found, an empty list is returned. |
| addCategory | ResponseEntity<Category> | This method is used to add a new category, receiving the category object and current user information, and returns the response of successful creation along with the new category data after saving. |
| getCategory | ResponseEntity<Category> | This method queries a category by ID, throws an exception if it does not exist, and returns the category with HTTP status 200 upon success. |




