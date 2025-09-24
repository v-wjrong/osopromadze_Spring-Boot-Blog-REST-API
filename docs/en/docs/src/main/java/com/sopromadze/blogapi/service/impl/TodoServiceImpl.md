# Basic Information

|      |      |
|------|------|
| Name | TodoServiceImpl |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/impl/TodoServiceImpl.java |
| Package Name | com.sopromadze.blogapi.service.impl |
| Dependencies | ['com.sopromadze.blogapi.exception.BadRequestException', 'com.sopromadze.blogapi.exception.ResourceNotFoundException', 'com.sopromadze.blogapi.exception.UnauthorizedException', 'com.sopromadze.blogapi.model.Todo', 'com.sopromadze.blogapi.model.user.User', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.repository.TodoRepository', 'com.sopromadze.blogapi.repository.UserRepository', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.TodoService', 'com.sopromadze.blogapi.utils.AppConstants', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.data.domain.Page', 'org.springframework.data.domain.PageRequest', 'org.springframework.data.domain.Pageable', 'org.springframework.data.domain.Sort', 'org.springframework.stereotype.Service', 'java.util.Collections', 'java.util.List', 'com.sopromadze.blogapi.utils.AppConstants.CREATED_AT', 'com.sopromadze.blogapi.utils.AppConstants.ID', 'com.sopromadze.blogapi.utils.AppConstants.TODO', 'com.sopromadze.blogapi.utils.AppConstants.YOU_DON_T_HAVE_PERMISSION_TO_MAKE_THIS_OPERATION'] |
| Brief Description | The Todo service implementation class includes functionalities for completing, canceling completion, retrieving, adding, updating, and deleting todo items, all of which require user authentication. Paginated queries validate the page number and size. |

# Description

This code implements a to-do service class that includes functionalities such as completing, uncompleting, retrieving all to-dos, adding, retrieving a single to-do, updating, and deleting to-do items. All operations require user permission validation, allowing only the creator to manipulate their own to-do items. Retrieving all to-dos supports pagination and sorting, with built-in pagination parameter validation. Unauthorized operations will throw exceptions, and exceptions will also be thrown when resources do not exist. Each method retrieves the current user's information through the user repository to ensure operational security and data isolation.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| TodoServiceImpl | class | Todo service implementation class, including functions for completing, canceling completion, retrieving, adding, updating, and deleting todo items, all requiring user authentication, with parameter validity verification during paginated queries. |



## Class TodoServiceImpl

|      |      |
|------|------|
| Access Modifier | @Service;public |
| Type | class |
| Name | TodoServiceImpl |
| Description | Todo service implementation class, including functions for completing, canceling completion, retrieving, adding, updating, and deleting todo items, all requiring user authentication, with parameter validity verification during paginated queries. |


### UML Class Diagram

```mermaid
classDiagram
    class TodoServiceImpl {
        -TodoRepository todoRepository
        -UserRepository userRepository
        +completeTodo(Long id, UserPrincipal currentUser) Todo
        +unCompleteTodo(Long id, UserPrincipal currentUser) Todo
        +getAllTodos(UserPrincipal currentUser, int page, int size) PagedResponse~Todo~
        +addTodo(Todo todo, UserPrincipal currentUser) Todo
        +getTodo(Long id, UserPrincipal currentUser) Todo
        +updateTodo(Long id, Todo newTodo, UserPrincipal currentUser) Todo
        +deleteTodo(Long id, UserPrincipal currentUser) ApiResponse
        -validatePageNumberAndSize(int page, int size) void
    }

    class TodoRepository {
        <<Interface>>
        +findById(Long id) Optional~Todo~
        +save(Todo entity) Todo
        +deleteById(Long id) void
        +findByCreatedBy(Long userId, Pageable pageable) Page~Todo~
    }

    class UserRepository {
        <<Interface>>
        +getUser(UserPrincipal principal) User
    }

    class Todo {
        -Long id
        -String title
        -Boolean completed
        -User user
        +setCompleted(Boolean completed) void
        +setTitle(String title) void
        +setUser(User user) void
        +getUser() User
    }

    class User {
        -Long id
    }

    class UserPrincipal {
        -Long id
    }

    class PagedResponse~T~ {
        -List~T~ content
        -int page
        -int size
        -long totalElements
        -int totalPages
        -boolean last
    }

    class ApiResponse {
        -Boolean success
        -String message
        +ApiResponse(Boolean success, String message)
    }

    class ResourceNotFoundException {
        +ResourceNotFoundException(String resourceName, String fieldName, Object fieldValue)
    }

    class UnauthorizedException {
        +UnauthorizedException(ApiResponse apiResponse)
    }

    class BadRequestException {
        +BadRequestException(String message)
    }

    TodoServiceImpl --> TodoRepository : Dependency
    TodoServiceImpl --> UserRepository : Dependency
    TodoServiceImpl --> Todo : Dependency
    TodoServiceImpl --> User : Dependency
    TodoServiceImpl --> UserPrincipal : Dependency
    TodoServiceImpl --> PagedResponse~Todo~ : Dependency
    TodoServiceImpl --> ApiResponse : Dependency
    TodoServiceImpl --> ResourceNotFoundException : Dependency
    TodoServiceImpl --> UnauthorizedException : Dependency
    TodoServiceImpl --> BadRequestException : Dependency
    Todo --> User : Dependency
```

This code demonstrates a Todo service implementation class (TodoServiceImpl) that manages Todo and User data through dependency injection of TodoRepository and UserRepository. The class diagram includes core business entities (Todo, User), user authentication information (UserPrincipal), paginated response (PagedResponse), API response (ApiResponse), and various exception classes (ResourceNotFoundException, UnauthorizedException, BadRequestException). The service class provides complete CRUD operations, including completing/uncompleting todos, retrieving paginated lists, adding, querying, updating, and deleting todos, with pre-operation permission validation and parameter checks.


### Internal Method Call Graph

```mermaid
graph TD
    A["TodoServiceImpl"]
    B["Field: TodoRepository todoRepository"]
    C["Field: UserRepository userRepository"]
    D["Method: completeTodo"]
    E["Method: unCompleteTodo"]
    F["Method: getAllTodos"]
    G["Method: addTodo"]
    H["Method: getTodo"]
    I["Method: updateTodo"]
    J["Method: deleteTodo"]
    K["Private Method: validatePageNumberAndSize"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    A --> J
    F --> K
```

```mermaid
sequenceDiagram
    participant Client
    participant TodoServiceImpl
    participant TodoRepository
    participant UserRepository

    Client->>TodoServiceImpl: completeTodo(id, currentUser)
    TodoServiceImpl->>TodoRepository: findById(id)
    alt Todo exists
        TodoRepository-->>TodoServiceImpl: todo
        TodoServiceImpl->>UserRepository: getUser(currentUser)
        UserRepository-->>TodoServiceImpl: user
        alt User matches
            TodoServiceImpl->>Todo: setCompleted(true)
            TodoServiceImpl->>TodoRepository: save(todo)
            TodoRepository-->>TodoServiceImpl: savedTodo
            TodoServiceImpl-->>Client: savedTodo
        else User mismatch
            TodoServiceImpl->>ApiResponse: new(Boolean.FALSE, 'No permission')
            TodoServiceImpl->>Client: throw UnauthorizedException
        end
    else Todo not found
        TodoServiceImpl->>Client: throw ResourceNotFoundException
    end
```

This code implements a Todo service class containing core operations like CRUD, complete/uncomplete tasks. The flowchart displays class structure and internal method calls, while the sequence diagram details the completeTodo execution flow. All operations validate user permissions, with core logic revolving around TodoRepository and UserRepository to ensure data security through user ID matching. The private method validatePageNumberAndSize handles pagination parameter validation to prevent invalid requests.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| todoRepository | TodoRepository | Automatically injects a TodoRepository instance into the private variable todoRepository of the current class. |
| userRepository | UserRepository | Automatically inject the UserRepository instance. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| completeTodo | Todo | This method is used to mark a to-do item as completed. It first checks if the to-do item exists, then verifies the user's permissions. If the user is the owner, it updates the status and saves the changes; otherwise, it throws an unauthorized exception. |
| addTodo | Todo | This method is used to add a to-do item, receiving the to-do object and current user information, associating the to-do with the user and saving it to the database. |
| deleteTodo | ApiResponse | This method is used to delete a to-do item: it checks the user's permissions, deletes the item and returns a success response if the user is the owner, otherwise throws an unauthorized exception. |
| getAllTodos | PagedResponse<Todo> | This method retrieves paginated to-do items for the current user, validates the pagination parameters, sorts them in descending order by creation time, and returns a paginated response containing the content, page number, size, total count, total pages, and whether it is the last page. |
| getTodo | Todo | Get to-do items by user ID, return data after verifying user permissions, throw an unauthorized exception if no permission is granted. |
| updateTodo | Todo | Method for updating a to-do item: After verifying user permissions, update the title and completion status; if unauthorized, throw an access denied exception. |
| unCompleteTodo | Todo | This method is used to mark a to-do item as incomplete. It first checks whether the to-do item exists and verifies user permissions. If the validation passes, it updates the status and saves the changes; otherwise, it throws an unauthorized exception. |
| validatePageNumberAndSize | void | Verify page number and size: the page number should not be less than 0, and the size should not be less than 0 or exceed the maximum limit; otherwise, an exception will be thrown. |




