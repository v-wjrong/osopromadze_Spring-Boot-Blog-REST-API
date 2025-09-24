# 基础信息

|      |      |
|------|------|
| 名称 | TodoController |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/controller/TodoController.java |
| 包名 | com.sopromadze.blogapi.controller |
| 依赖项 | ['com.sopromadze.blogapi.model.Todo', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.security.CurrentUser', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.TodoService', 'com.sopromadze.blogapi.utils.AppConstants', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.http.HttpStatus', 'org.springframework.http.ResponseEntity', 'org.springframework.security.access.prepost.PreAuthorize', 'org.springframework.web.bind.annotation.DeleteMapping', 'org.springframework.web.bind.annotation.GetMapping', 'org.springframework.web.bind.annotation.PathVariable', 'org.springframework.web.bind.annotation.PostMapping', 'org.springframework.web.bind.annotation.PutMapping', 'org.springframework.web.bind.annotation.RequestBody', 'org.springframework.web.bind.annotation.RequestMapping', 'org.springframework.web.bind.annotation.RequestParam', 'org.springframework.web.bind.annotation.RestController', 'javax.validation.Valid'] |
| 概述说明 | TodoController提供REST API，支持用户分页查询、增删改查待办事项及标记完成/未完成，需USER权限。 |

# 说明

这是一个基于Spring框架的Todo控制器类，提供了完整的RESTful API接口。该类包含以下功能：获取分页的Todo列表、添加新Todo、根据ID获取单个Todo、更新Todo内容、删除Todo、标记Todo为完成或未完成状态。所有操作都需要用户具有USER角色权限，并通过UserPrincipal获取当前用户信息。每个方法都返回适当的HTTP状态码和响应体，包括分页响应、单个Todo对象或操作结果响应。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| TodoController | class | TodoController提供REST API，支持用户角色进行待办事项的增删改查、分页获取及状态更新操作。 |



## 类 TodoController

|      |      |
|------|------|
| 访问范围 | @RestController;@RequestMapping("/api/todos");public |
| 类型 | class |
| 名称 | TodoController |
| 说明 | TodoController提供REST API，支持用户角色进行待办事项的增删改查、分页获取及状态更新操作。 |


### UML类图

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
        // 用户身份信息类
    }

    class Todo {
        // 待办事项实体类
    }

    class PagedResponse~T~ {
        // 分页响应封装类
    }

    class ApiResponse {
        // 通用API响应类
    }

    TodoController --> TodoService : 依赖
    TodoController --> UserPrincipal : 依赖
    TodoController --> Todo : 依赖
    TodoController --> PagedResponse~Todo~ : 依赖
    TodoController --> ApiResponse : 依赖
```

这段代码展示了一个Spring Boot的Todo控制器，通过RESTful API提供待办事项的增删改查功能。类图清晰地呈现了控制器与服务的依赖关系，其中TodoController通过依赖注入使用TodoService接口，并操作多种响应类型（如分页结果、通用API响应等）。所有方法都要求用户具有USER角色，体现了权限控制的设计。


### 内部方法调用关系图

```mermaid
graph TD
    A["类TodoController"]
    B["依赖注入: @Autowired TodoService"]
    C["GET /api/todos --> getAllTodos"]
    D["POST /api/todos --> addTodo"]
    E["GET /api/todos/{id} --> getTodo"]
    F["PUT /api/todos/{id} --> updateTodo"]
    G["DELETE /api/todos/{id} --> deleteTodo"]
    H["PUT /api/todos/{id}/complete --> completeTodo"]
    I["PUT /api/todos/{id}/unComplete --> unCompleteTodo"]
    J["权限检查: @PreAuthorize('hasRole(''USER'')')"]
    K["调用todoService对应方法"]
    L["返回ResponseEntity"]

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

这段代码是一个Spring Boot的REST控制器，用于管理待办事项(Todo)的CRUD操作。控制器通过TodoService处理业务逻辑，所有端点都要求用户具有USER角色。主要功能包括获取分页列表、添加、查询单个、更新、删除待办事项，以及标记完成/未完成状态。每个请求都会经过权限验证，然后调用服务层方法，最后返回包含适当HTTP状态码的响应实体。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| todoService | TodoService | 使用@Autowired自动注入TodoService实例。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getAllTodos | ResponseEntity<PagedResponse<Todo>> | 获取用户待办事项的分页列表，需USER权限，默认页码和大小由常量定义，返回分页响应及200状态码。 |
| updateTodo | ResponseEntity<Todo> | 这是一个Spring Boot的PUT接口，用于更新待办事项。需要USER角色权限，接收ID和新待办事项数据，返回更新后的待办事项和200状态码。 |
| completeTodo | ResponseEntity<Todo> | 这是一个Spring Boot的PUT接口，用于标记待办事项为完成状态。需要USER角色权限，接收ID参数并返回更新后的待办事项数据。 |
| getTodo | ResponseEntity<Todo> | 这是一个Spring Boot控制器方法，使用GET请求通过ID获取待办事项，要求用户具有USER角色，返回HTTP 200状态码和待办事项数据。 |
| addTodo | ResponseEntity<Todo> | 这是一个Spring Boot的POST接口，需要USER角色权限，用于添加Todo项，返回创建成功的Todo和HTTP状态码201。 |
| deleteTodo | ResponseEntity<ApiResponse> | 删除待办事项的API接口，需USER角色权限，接收ID参数，返回操作结果和成功状态。 |
| unCompleteTodo | ResponseEntity<Todo> | 这是一个Spring Boot的PUT接口，用于将指定ID的待办事项标记为未完成，需要USER角色权限，返回操作后的待办事项数据。 |




