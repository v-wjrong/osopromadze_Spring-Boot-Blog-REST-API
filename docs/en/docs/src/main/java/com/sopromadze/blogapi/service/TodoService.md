# Basic Information

|      |      |
|------|------|
| Name | TodoService |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/TodoService.java |
| Package Name | com.sopromadze.blogapi.service |
| Dependencies | ['com.sopromadze.blogapi.model.Todo', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.security.UserPrincipal'] |
| Brief Description | The TodoService interface defines CRUD operations for to-do items, including marking as complete/canceling completion, paginated queries, adding, retrieving, updating, and deleting functionalities, all of which require validation of current user permissions. |

# Description

This is a Java interface named TodoService, which defines the core functionalities of a to-do management system. The interface includes seven methods: `completeTodo` marks a to-do item with the specified ID as completed; `unCompleteTodo` reverts the completion status; `getAllTodos` provides paginated retrieval of all to-do items; `addTodo` adds a new to-do item; `getTodo` fetches the details of a single to-do item; `updateTodo` updates the content of an existing to-do item; and `deleteTodo` removes a specified to-do item. All operations require the current user's authentication information, `UserPrincipal`, as a parameter to ensure permission control. The return types include `Todo` objects, paginated results `PagedResponse`, and a generic response `ApiResponse`.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| TodoService | interface | The TodoService interface provides to-do management functionalities, including completion/cancellation, addition, deletion, modification, query operations, and paginated queries, all requiring current user authentication. |



## Class TodoService

|      |      |
|------|------|
| Access Modifier | public |
| Type | interface |
| Name | TodoService |
| Description | The TodoService interface provides to-do management functionalities, including completion/cancellation, addition, deletion, modification, query operations, and paginated queries, all requiring current user authentication. |


### UML Class Diagram

```mermaid
classDiagram
    class TodoService {
        <<Interface>>
        +completeTodo(Long id, UserPrincipal currentUser) Todo
        +unCompleteTodo(Long id, UserPrincipal currentUser) Todo
        +getAllTodos(UserPrincipal currentUser, int page, int size) PagedResponse~Todo~
        +addTodo(Todo todo, UserPrincipal currentUser) Todo
        +getTodo(Long id, UserPrincipal currentUser) Todo
        +updateTodo(Long id, Todo newTodo, UserPrincipal currentUser) Todo
        +deleteTodo(Long id, UserPrincipal currentUser) ApiResponse
    }
```

The diagram illustrates a `TodoService` interface that defines core operations for todo management, including completing/uncompleting tasks, paginated queries, and CRUD operations. All methods accept a `UserPrincipal` parameter for authorization control, with return types including `Todo` entity, paginated result `PagedResponse`, and generic response `ApiResponse`. The interface employs generics `PagedResponse~Todo~` to achieve type-safe list returns.


### Internal Method Call Graph

```mermaid
graph TD
    A["Interface TodoService"]
    B["Method: completeTodo(Long id, UserPrincipal currentUser)"]
    C["Method: unCompleteTodo(Long id, UserPrincipal currentUser)"]
    D["Method: getAllTodos(UserPrincipal currentUser, int page, int size)"]
    E["Method: addTodo(Todo todo, UserPrincipal currentUser)"]
    F["Method: getTodo(Long id, UserPrincipal currentUser)"]
    G["Method: updateTodo(Long id, Todo newTodo, UserPrincipal currentUser)"]
    H["Method: deleteTodo(Long id, UserPrincipal currentUser)"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
```

This flowchart illustrates the 7 core methods of the TodoService interface, including operations for completing/uncompleting todos, paginated queries, and CRUD functionalities. All methods require a UserPrincipal parameter for permission control, with return types encompassing Todo entities, paginated results, and generic responses. The arrows denote the hierarchical relationship between the interface and its methods, without implying invocation order logic.

### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| completeTodo | Todo | Complete the to-do item with the specified ID, requiring verification of the current user's permissions. |
| unCompleteTodo | Todo | Method definition: Mark a to-do item as incomplete by its ID and the current user. |
| addTodo | Todo | Add a to-do item interface, which receives the to-do object and the current user, and returns the newly added to-do item. |
| getTodo | Todo | Get the to-do item with the specified ID, requires verification of current user permissions. |
| getAllTodos | PagedResponse<Todo> | Retrieve a paginated list of user to-do items, with parameters including the current user, page number, and page size, returning a paginated response object. |
| updateTodo | Todo | Update to-do: Modify a specific to-do item based on ID, new content, and the current user. |
| deleteTodo | ApiResponse | Delete the to-do item with the specified ID, verifying the current user's permissions. |




