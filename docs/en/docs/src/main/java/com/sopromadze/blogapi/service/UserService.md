# Basic Information

|      |      |
|------|------|
| Name | UserService |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/UserService.java |
| Package Name | com.sopromadze.blogapi.service |
| Dependencies | ['com.sopromadze.blogapi.model.user.User', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.InfoRequest', 'com.sopromadze.blogapi.payload.UserIdentityAvailability', 'com.sopromadze.blogapi.payload.UserProfile', 'com.sopromadze.blogapi.payload.UserSummary', 'com.sopromadze.blogapi.security.UserPrincipal'] |
| Brief Description | The UserService interface defines user management functionalities, including retrieving the current user, checking username and email availability, getting/adding/updating/deleting users, granting/revoking admin privileges, and setting user information. |

# Description

The interface defines user service functionalities, including retrieving current user information, checking username and email availability, fetching user profiles, adding or updating users, deleting users, granting or revoking administrator privileges, and setting or updating user information. All operations revolve around user management, involving user authentication and permission control.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| UserService | interface | The User Service Interface provides user management functionalities, including retrieving the current user, checking username and email availability, fetching user profiles, adding/deleting/modifying users, administrator permission management, and configuring user information. |



## Class UserService

|      |      |
|------|------|
| Access Modifier | public |
| Type | interface |
| Name | UserService |
| Description | The User Service Interface provides user management functionalities, including retrieving the current user, checking username and email availability, fetching user profiles, adding/deleting/modifying users, administrator permission management, and configuring user information. |


### UML Class Diagram

```mermaid
classDiagram
    class UserService {
        <<Interface>>
        +UserSummary getCurrentUser(UserPrincipal currentUser)
        +UserIdentityAvailability checkUsernameAvailability(String username)
        +UserIdentityAvailability checkEmailAvailability(String email)
        +UserProfile getUserProfile(String username)
        +User addUser(User user)
        +User updateUser(User newUser, String username, UserPrincipal currentUser)
        +ApiResponse deleteUser(String username, UserPrincipal currentUser)
        +ApiResponse giveAdmin(String username)
        +ApiResponse removeAdmin(String username)
        +UserProfile setOrUpdateInfo(UserPrincipal currentUser, InfoRequest infoRequest)
    }

    class UserSummary
    class UserPrincipal
    class UserIdentityAvailability
    class UserProfile
    class User
    class ApiResponse
    class InfoRequest

    UserService --> UserSummary : Dependency
    UserService --> UserPrincipal : Dependency
    UserService --> UserIdentityAvailability : Dependency
    UserService --> UserProfile : Dependency
    UserService --> User : Dependency
    UserService --> ApiResponse : Dependency
    UserService --> InfoRequest : Dependency
```

This code defines an interface named `UserService` that contains various methods for user operations, such as retrieving current user information, checking username and email availability, adding/updating/deleting users, granting/revoking admin privileges, etc. The interface relies on multiple classes like `UserSummary`, `UserPrincipal`, etc., to implement these functionalities. This interface provides a unified specification for different types of user service implementations, suitable for systems requiring user management.


### Internal Method Call Graph

```mermaid
graph TD
    A["Interface UserService"]
    B["Method: UserSummary getCurrentUser(UserPrincipal)"]
    C["Method: UserIdentityAvailability checkUsernameAvailability(String)"]
    D["Method: UserIdentityAvailability checkEmailAvailability(String)"]
    E["Method: UserProfile getUserProfile(String)"]
    F["Method: User addUser(User)"]
    G["Method: User updateUser(User, String, UserPrincipal)"]
    H["Method: ApiResponse deleteUser(String, UserPrincipal)"]
    I["Method: ApiResponse giveAdmin(String)"]
    J["Method: ApiResponse removeAdmin(String)"]
    K["Method: UserProfile setOrUpdateInfo(UserPrincipal, InfoRequest)"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    A --> J
    A --> K
```

This flowchart illustrates the complete method structure of the UserService interface, comprising 11 core methods. These methods are primarily categorized into three functional groups: user information queries (e.g., getCurrentUser, getUserProfile), user management operations (e.g., addUser, updateUser, deleteUser), and permission control (e.g., giveAdmin, removeAdmin). Each method explicitly specifies parameter types, reflecting the core interaction logic of the user management system, including functionalities such as authentication, data modification, and permission assignment modules.

### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| checkEmailAvailability | UserIdentityAvailability | Check email availability and return user identity availability results. |
| checkUsernameAvailability | UserIdentityAvailability | Check username availability, input username, return user identity availability status. |
| removeAdmin | ApiResponse | API for removing administrator privileges from a specified username. |
| deleteUser | ApiResponse | Delete user interface for specified username, requires passing current user credentials. |
| getUserProfile | UserProfile | Get the user profile of the specified username. |
| addUser | User | Add user interface, which accepts a user object parameter and returns the added user object. |
| updateUser | User | Update user information interface, which receives new user data, username, and current user credentials, and returns the updated user object. |
| giveAdmin | ApiResponse | Set the specified user as administrator. |
| setOrUpdateInfo | UserProfile | Update or set user information, requiring current user credentials and information request parameters. |
| getCurrentUser | UserSummary | Methods for obtaining current user information, with parameters being the current user principal, returning a user summary. |




