# 基础信息

|      |      |
|------|------|
| 名称 | TodoServiceImpl |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/impl/TodoServiceImpl.java |
| 包名 | com.sopromadze.blogapi.service.impl |
| 依赖项 | ['com.sopromadze.blogapi.exception.BadRequestException', 'com.sopromadze.blogapi.exception.ResourceNotFoundException', 'com.sopromadze.blogapi.exception.UnauthorizedException', 'com.sopromadze.blogapi.model.Todo', 'com.sopromadze.blogapi.model.user.User', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.repository.TodoRepository', 'com.sopromadze.blogapi.repository.UserRepository', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.TodoService', 'com.sopromadze.blogapi.utils.AppConstants', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.data.domain.Page', 'org.springframework.data.domain.PageRequest', 'org.springframework.data.domain.Pageable', 'org.springframework.data.domain.Sort', 'org.springframework.stereotype.Service', 'java.util.Collections', 'java.util.List', 'com.sopromadze.blogapi.utils.AppConstants.CREATED_AT', 'com.sopromadze.blogapi.utils.AppConstants.ID', 'com.sopromadze.blogapi.utils.AppConstants.TODO', 'com.sopromadze.blogapi.utils.AppConstants.YOU_DON_T_HAVE_PERMISSION_TO_MAKE_THIS_OPERATION'] |
| 概述说明 | Todo服务实现类，包含完成、取消完成、获取、添加、更新、删除待办事项功能，均需用户权限验证，分页查询时验证页码和大小。 |

# 说明

该代码实现了一个待办事项服务类，包含完成、取消完成、获取所有待办、添加、获取单个、更新和删除待办事项等功能。所有操作都需验证用户权限，仅允许创建者操作自己的待办事项。获取所有待办支持分页和排序，并包含分页参数校验。未授权操作会抛出异常，资源不存在时也会抛出异常。每个方法都通过用户仓库获取当前用户信息，确保操作安全性和数据隔离。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| TodoServiceImpl | class | Todo服务实现类，包含完成、取消完成、获取、添加、更新、删除待办事项功能，均需用户权限验证，分页查询时校验参数有效性。 |



## 类 TodoServiceImpl

|      |      |
|------|------|
| 访问范围 | @Service;public |
| 类型 | class |
| 名称 | TodoServiceImpl |
| 说明 | Todo服务实现类，包含完成、取消完成、获取、添加、更新、删除待办事项功能，均需用户权限验证，分页查询时校验参数有效性。 |


### UML类图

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

    TodoServiceImpl --> TodoRepository : 依赖
    TodoServiceImpl --> UserRepository : 依赖
    TodoServiceImpl --> Todo : 依赖
    TodoServiceImpl --> User : 依赖
    TodoServiceImpl --> UserPrincipal : 依赖
    TodoServiceImpl --> PagedResponse~Todo~ : 依赖
    TodoServiceImpl --> ApiResponse : 依赖
    TodoServiceImpl --> ResourceNotFoundException : 依赖
    TodoServiceImpl --> UnauthorizedException : 依赖
    TodoServiceImpl --> BadRequestException : 依赖
    Todo --> User : 依赖
```

这段代码展示了一个Todo服务实现类(TodoServiceImpl)，它通过依赖注入的方式使用TodoRepository和UserRepository来管理待办事项(Todo)和用户(User)数据。类图中包含了核心业务实体(Todo, User)、用户认证信息(UserPrincipal)、分页响应(PagedResponse)、API响应(ApiResponse)以及各种异常类(ResourceNotFoundException, UnauthorizedException, BadRequestException)。服务类提供了完整的CRUD操作，包括完成/取消待办事项、获取分页列表、添加、查询、更新和删除待办事项等功能，并在操作前会进行权限验证和参数校验。


### 内部方法调用关系图

```mermaid
graph TD
    A["TodoServiceImpl"]
    B["属性: TodoRepository todoRepository"]
    C["属性: UserRepository userRepository"]
    D["方法: completeTodo"]
    E["方法: unCompleteTodo"]
    F["方法: getAllTodos"]
    G["方法: addTodo"]
    H["方法: getTodo"]
    I["方法: updateTodo"]
    J["方法: deleteTodo"]
    K["私有方法: validatePageNumberAndSize"]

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
    alt 存在Todo
        TodoRepository-->>TodoServiceImpl: todo
        TodoServiceImpl->>UserRepository: getUser(currentUser)
        UserRepository-->>TodoServiceImpl: user
        alt 用户匹配
            TodoServiceImpl->>Todo: setCompleted(true)
            TodoServiceImpl->>TodoRepository: save(todo)
            TodoRepository-->>TodoServiceImpl: savedTodo
            TodoServiceImpl-->>Client: savedTodo
        else 用户不匹配
            TodoServiceImpl->>ApiResponse: 新建(Boolean.FALSE, '无权限')
            TodoServiceImpl->>Client: 抛出UnauthorizedException
        end
    else 不存在Todo
        TodoServiceImpl->>Client: 抛出ResourceNotFoundException
    end
```

这段代码实现了一个Todo服务类，主要包含Todo的增删改查、完成/取消完成等操作。流程图展示了类结构与内部方法调用关系，时序图详细描述了completeTodo方法的执行流程。所有操作都会验证用户权限，核心逻辑围绕TodoRepository和UserRepository展开，通过用户ID匹配确保数据安全。私有方法validatePageNumberAndSize用于分页参数校验，防止非法请求。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| todoRepository | TodoRepository | 自动注入TodoRepository实例到当前类的私有变量todoRepository。 |
| userRepository | UserRepository | 自动注入UserRepository实例。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| completeTodo | Todo | 该方法用于标记待办事项为完成状态。首先检查待办事项是否存在，再验证用户权限。若用户为所有者则更新状态并保存，否则抛出未授权异常。 |
| addTodo | Todo | 该方法用于添加待办事项，接收待办事项对象和当前用户信息，将待办事项关联到用户并保存到数据库。 |
| deleteTodo | ApiResponse | 该方法用于删除待办事项：检查用户权限，若为所有者则删除并返回成功响应，否则抛出未授权异常。 |
| getAllTodos | PagedResponse<Todo> | 该方法根据当前用户分页查询待办事项，验证分页参数后按创建时间降序排序，返回包含内容、页码、大小、总数、总页数和是否末页的分页响应。 |
| getTodo | Todo | 根据用户ID获取待办事项，验证用户权限后返回数据，无权限则抛出未授权异常。 |
| updateTodo | Todo | 更新待办事项方法：检查用户权限后更新标题和完成状态，无权限则抛出未授权异常。 |
| unCompleteTodo | Todo | 该方法用于将待办事项标记为未完成。首先检查待办事项是否存在及用户权限，若验证通过则更新状态并保存，否则抛出未授权异常。 |
| validatePageNumberAndSize | void | 验证页码和大小：页码不小于0，大小不小于0且不超过最大限制，否则抛出异常。 |




