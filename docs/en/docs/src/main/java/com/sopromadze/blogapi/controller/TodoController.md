# Basic Information

|      |      |
|------|------|
| Name | TodoController |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/controller/TodoController.java |
| Package Name | com.sopromadze.blogapi.controller |
| Dependencies | ['com.sopromadze.blogapi.model.Todo', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.security.CurrentUser', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.TodoService', 'com.sopromadze.blogapi.utils.AppConstants', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.http.HttpStatus', 'org.springframework.http.ResponseEntity', 'org.springframework.security.access.prepost.PreAuthorize', 'org.springframework.web.bind.annotation.DeleteMapping', 'org.springframework.web.bind.annotation.GetMapping', 'org.springframework.web.bind.annotation.PathVariable', 'org.springframework.web.bind.annotation.PostMapping', 'org.springframework.web.bind.annotation.PutMapping', 'org.springframework.web.bind.annotation.RequestBody', 'org.springframework.web.bind.annotation.RequestMapping', 'org.springframework.web.bind.annotation.RequestParam', 'org.springframework.web.bind.annotation.RestController', 'javax.validation.Valid'] |
| Brief Description | The TodoController provides REST APIs that allow users to perform paginated queries, create, delete, update, and retrieve todo items, as well as mark them as completed or uncompleted. USER permissions are required. |

# Description

This is a Todo controller class based on the Spring framework, providing a complete set of RESTful API interfaces. The class includes the following functionalities: retrieving paginated Todo lists, adding a new Todo, fetching a single Todo by ID, updating Todo content, deleting a Todo, and marking a Todo as completed or uncompleted. All operations require the user to have USER role permissions and obtain current user information through UserPrincipal. Each method returns appropriate HTTP status codes and response bodies, including paginated responses, a single Todo object, or operation result responses.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| TodoController | class | The TodoController provides REST APIs that support user roles in performing CRUD operations on to-do items, including paginated retrieval and status updates. |



## Class TodoController

|      |      |
|------|------|
| Access Modifier | @RestController;@RequestMapping("/api/todos");public |
| Type | class |
| Name | TodoController |
| Description | The TodoController provides REST APIs that support user roles in performing CRUD operations on to-do items, including paginated retrieval and status updates. |


### UML Class Diagram

```mermaid
classDiagram
    class TodoController {
        -TodoService todoService
        +getAllTodos(UserPrincipal currentUser, Integer page, Integer size) ResponseEntity~PagedResponse~Todo~~
        +addTodo(@Valid Todo todo, UserPrincipal currentUser) ResponseEntity~Todo~
        +getTodo(Long id, UserPrincipal currentUser) ResponseEntity~Todo~
        +updateTodo(Long id, @Valid Todo newTodo, UserPrincipal currentUser) ResponseEntity~Todo~
        +deleteTodo(Long id, UserPrincipal currentUser) ResponseEntity~ApiResponse~
        +completeTodo(Long id, UserPrincipal currentUser) ResponseEntity~Todo~
        +unCompleteTodo(Long id, UserPrincipal currentUser) ResponseEntity~Todo~
    }

    class TodoService {
        <<Interface>>
        +getAllTodos(UserPrincipal currentUser, Integer page, Integer size) PagedResponse~Todo~
        +addTodo(Todo todo, UserPrincipal currentUser) Todo
        +getTodo(Long id, UserPrincipal currentUser) Todo
        +updateTodo(Long id, Todo newTodo, UserPrincipal currentUser) Todo
        +deleteTodo(Long id, UserPrincipal currentUser) ApiResponse
        +completeTodo(Long id, UserPrincipal currentUser) Todo
        +unCompleteTodo(Long id, UserPrincipal currentUser) Todo
    }

    class UserPrincipal {
        // User identity information class
    }

    class Todo {
        // Todo entity class
    }

    class PagedResponse~T~ {
        // Paginated response wrapper class
    }

    class ApiResponse {
        // Generic API response class
    }

    TodoController --> TodoService : depends
    TodoController --> UserPrincipal : depends
    TodoController --> Todo : depends
    TodoController --> PagedResponse~Todo~ : depends
    TodoController --> ApiResponse : depends
```

This code demonstrates a Spring Boot Todo controller that provides CRUD functionalities for todo items via RESTful APIs. The class diagram clearly illustrates the dependency relationships between the controller and services, where TodoController utilizes the TodoService interface through dependency injection and operates various response types (e.g., paginated results, generic API responses). All methods require the user to have the USER role, reflecting the design of permission control.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class TodoController"]
    B["Dependency Injection: @Autowired TodoService"]
    C["GET /api/todos --> getAllTodos"]
    D["POST /api/todos --> addTodo"]
    E["GET /api/todos/{id} --> getTodo"]
    F["PUT /api/todos/{id} --> updateTodo"]
    G["DELETE /api/todos/{id} --> deleteTodo"]
    H["PUT /api/todos/{id}/complete --> completeTodo"]
    I["PUT /api/todos/{id}/unComplete --> unCompleteTodo"]
    J["Permission Check: @PreAuthorize('hasRole(''USER'')')"]
    K["Invoke corresponding todoService method"]
    L["Return ResponseEntity"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    C --> J
    D --> J
    E --> J
    F --> J
    G --> J
    H --> J
    I --> J
    C --> K
    D --> K
    E --> K
    F --> K
    G --> K
    H --> K
    I --> K
    K --> L
```

This code represents a Spring Boot REST controller for managing CRUD operations of Todo items. The controller handles business logic through TodoService, with all endpoints requiring USER role privileges. Key functionalities include retrieving paginated lists, adding, querying single items, updating, deleting todos, and marking completion status. Each request undergoes permission validation before invoking service layer methods, ultimately returning a response entity with appropriate HTTP status codes.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| todoService | TodoService | Using @Autowired to automatically inject an instance of TodoService. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getAllTodos | ResponseEntity<PagedResponse<Todo>> | Retrieve a paginated list of user to-do items, requiring USER permissions. The default page number and size are defined by constants, returning a paginated response with a 200 status code. |
| updateTodo | ResponseEntity<Todo> | This is a Spring Boot PUT endpoint for updating a to-do item. It requires USER role permissions, accepts an ID and new to-do data, and returns the updated to-do item with a 200 status code. |
| completeTodo | ResponseEntity<Todo> | This is a Spring Boot PUT interface designed to mark a to-do item as completed. It requires USER role permissions, accepts an ID parameter, and returns the updated to-do item data. |
| getTodo | ResponseEntity<Todo> | This is a Spring Boot controller method that retrieves a to-do item by ID using a GET request, requiring the USER role, and returns HTTP 200 status code along with the to-do item data. |
| addTodo | ResponseEntity<Todo> | This is a Spring Boot POST endpoint that requires USER role authorization, used to add a Todo item, and returns the successfully created Todo along with HTTP status code 201. |
| deleteTodo | ResponseEntity<ApiResponse> | API endpoint for deleting a to-do item, requires USER role permission, accepts an ID parameter, and returns the operation result and success status. |
| unCompleteTodo | ResponseEntity<Todo> | This is a Spring Boot PUT endpoint designed to mark a to-do item with the specified ID as incomplete, requiring USER role permissions, and returns the updated to-do item data after the operation. |




