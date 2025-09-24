# 基础信息

|      |      |
|------|------|
| 名称 | TodoService |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/TodoService.java |
| 包名 | com.sopromadze.blogapi.service |
| 依赖项 | ['com.sopromadze.blogapi.model.Todo', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.security.UserPrincipal'] |
| 概述说明 | TodoService接口定义了待办事项的增删改查操作，包括完成/取消完成、分页查询、添加、获取、更新和删除功能，均需验证当前用户权限。 |

# 说明

这是一个名为TodoService的Java接口，定义了待办事项管理系统的核心功能。接口包含七个方法：completeTodo用于标记指定ID的待办事项为完成状态；unCompleteTodo用于取消完成状态；getAllTodos提供分页获取所有待办事项的功能；addTodo用于添加新待办事项；getTodo获取单个待办事项详情；updateTodo更新现有待办事项内容；deleteTodo删除指定待办事项。所有操作都需要传入当前用户身份验证信息UserPrincipal作为参数，确保操作权限控制。返回类型包括Todo对象、分页结果PagedResponse和通用响应ApiResponse。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| TodoService | interface | TodoService接口提供待办事项管理功能，包括完成/取消、增删改查及分页查询操作，均需当前用户验证。 |



## 类 TodoService

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | interface |
| 名称 | TodoService |
| 说明 | TodoService接口提供待办事项管理功能，包括完成/取消、增删改查及分页查询操作，均需当前用户验证。 |


### UML类图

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

该图展示了一个`TodoService`接口，定义了待办事项管理的核心操作，包括完成/取消任务、分页查询、增删改查等。所有方法均接收`UserPrincipal`参数用于权限控制，返回类型包括`Todo`实体、分页结果`PagedResponse`和通用响应`ApiResponse`。接口通过泛型`PagedResponse~Todo~`实现类型安全的列表返回。


### 内部方法调用关系图

```mermaid
graph TD
    A["接口TodoService"]
    B["方法: completeTodo(Long id, UserPrincipal currentUser)"]
    C["方法: unCompleteTodo(Long id, UserPrincipal currentUser)"]
    D["方法: getAllTodos(UserPrincipal currentUser, int page, int size)"]
    E["方法: addTodo(Todo todo, UserPrincipal currentUser)"]
    F["方法: getTodo(Long id, UserPrincipal currentUser)"]
    G["方法: updateTodo(Long id, Todo newTodo, UserPrincipal currentUser)"]
    H["方法: deleteTodo(Long id, UserPrincipal currentUser)"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
```

该流程图展示了TodoService接口的7个核心方法，包括待办事项的完成/取消、分页查询、增删改查等操作。所有方法均需UserPrincipal参数进行权限控制，返回类型涵盖Todo实体、分页结果和通用响应。箭头表示接口与方法间的从属关系，无调用顺序逻辑。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| completeTodo | Todo | 完成指定ID的待办事项，需验证当前用户权限。 |
| unCompleteTodo | Todo | 方法定义：通过ID和当前用户标记待办事项为未完成。 |
| addTodo | Todo | 添加待办事项接口，接收待办对象和当前用户，返回新增的待办事项。 |
| getTodo | Todo | 获取指定ID的待办事项，需验证当前用户权限。 |
| getAllTodos | PagedResponse<Todo> | 获取用户待办事项的分页列表，参数包括当前用户、页码和每页大小，返回分页响应对象。 |
| updateTodo | Todo | 更新待办事项：根据ID、新内容和当前用户修改指定待办事项。 |
| deleteTodo | ApiResponse | 删除指定ID的待办事项，需验证当前用户权限。 |




