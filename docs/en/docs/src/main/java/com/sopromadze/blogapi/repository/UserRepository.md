# Basic Information

|      |      |
|------|------|
| Name | UserRepository |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/repository/UserRepository.java |
| Package Name | com.sopromadze.blogapi.repository |
| Dependencies | ['com.sopromadze.blogapi.exception.ResourceNotFoundException', 'com.sopromadze.blogapi.model.user.User', 'com.sopromadze.blogapi.security.UserPrincipal', 'org.springframework.data.jpa.repository.JpaRepository', 'org.springframework.stereotype.Repository', 'javax.validation.constraints.NotBlank', 'java.util.Optional'] |
| Brief Description | User Repository Interface, extends JPA, provides methods for querying users by username or email, checking existence, and retrieving default user methods. |

# Description

The code defines a Spring Data JPA interface named `UserRepository` for operating user data. It extends `JpaRepository`, providing basic CRUD functionality. The interface includes multiple query methods: finding users by username or email, checking if a username or email exists, and querying users by a combination of username and email. It also defines two default methods: `getUser` retrieves a user via the current user principal, while `getUserByName` fetches a user by username and throws a resource-not-found exception if nonexistent. All query methods support `Optional` return types, with key parameters validated using the `@NotBlank` annotation.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| UserRepository | interface | User repository interface, extends JPA, provides username and email queries, existence checks, and default methods for retrieving users. |



## Class UserRepository

|      |      |
|------|------|
| Access Modifier | @Repository;public |
| Type | interface |
| Name | UserRepository |
| Description | User repository interface, extends JPA, provides username and email queries, existence checks, and default methods for retrieving users. |


### UML Class Diagram

```mermaid
classDiagram
    class UserRepository {
        <<Interface>>
        +Optional~User~ findByUsername(@NotBlank String username)
        +Optional~User~ findByEmail(@NotBlank String email)
        +Boolean existsByUsername(@NotBlank String username)
        +Boolean existsByEmail(@NotBlank String email)
        +Optional~User~ findByUsernameOrEmail(String username, String email)
        +User getUser(UserPrincipal currentUser)
        +User getUserByName(String username)
    }
    class JpaRepository~T, ID~ {
        <<Interface>>
    }
    class User {
    }
    class UserPrincipal {
    }
    class ResourceNotFoundException {
    }

    UserRepository --|> JpaRepository : extends
    UserRepository --> User : operates
    UserRepository --> UserPrincipal : depends
    UserRepository ..> ResourceNotFoundException : creates
```

Class Diagram Description: This diagram illustrates a Spring Data JPA UserRepository interface that extends JpaRepository and defines multiple user query methods. In addition to standard CRUD methods, it includes business methods for querying by username/email, existence checks, and two default methods for retrieving user information. The diagram clearly shows relationships with the User entity, UserPrincipal parameter class, and ResourceNotFoundException exception class.


### Internal Method Call Graph

```mermaid
graph TD
    A["Interface UserRepository"]
    B["Extends: JpaRepository<User, Long>"]
    C["Method: Optional<User> findByUsername(String username)"]
    D["Method: Optional<User> findByEmail(String email)"]
    E["Method: Boolean existsByUsername(String username)"]
    F["Method: Boolean existsByEmail(String email)"]
    G["Method: Optional<User> findByUsernameOrEmail(String username, String email)"]
    H["Default method: User getUser(UserPrincipal currentUser)"]
    I["Default method: User getUserByName(String username)"]
    J["Invokes: findByUsername(username)"]
    K["Exception handling: orElseThrow(ResourceNotFoundException)"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    I --> J
    J --> K
```

This code defines a Spring Data JPA UserRepository interface that extends JpaRepository, providing user query methods based on username and email. It includes two default methods, getUser and getUserByName, where the latter queries users via findByUsername and throws ResourceNotFoundException if not found. The flowchart illustrates the interface inheritance, method definitions, and the call chain between default methods.

### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| findByUsernameOrEmail | Optional<User> | Search for users by username or email, returning possible user objects. |
| existsByUsername | Boolean | Check if the username exists, input a non-empty string, and return a boolean value. |
| existsByEmail | Boolean | Check if the email exists, input a non-empty string email, and return a boolean result. |
| findByEmail | Optional<User> | Find user by email, the email parameter cannot be empty, and the returned result may be empty. |
| findByUsername | Optional<User> | Query a user by username, parameters are non-null, returns an optional user object that may be empty. |
| getUser | User | The method `getUser` retrieves the username using the current user credentials and invokes `getUserByName` to return the user object. |
| getUserByName | User | Query user by username, throw an exception if not found. |




