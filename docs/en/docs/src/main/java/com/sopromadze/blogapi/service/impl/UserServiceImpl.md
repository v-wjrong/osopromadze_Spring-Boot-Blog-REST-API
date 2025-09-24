# Basic Information

|      |      |
|------|------|
| Name | UserServiceImpl |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/impl/UserServiceImpl.java |
| Package Name | com.sopromadze.blogapi.service.impl |
| Dependencies | ['com.sopromadze.blogapi.exception.AccessDeniedException', 'com.sopromadze.blogapi.exception.AppException', 'com.sopromadze.blogapi.exception.BadRequestException', 'com.sopromadze.blogapi.exception.ResourceNotFoundException', 'com.sopromadze.blogapi.exception.UnauthorizedException', 'com.sopromadze.blogapi.model.role.Role', 'com.sopromadze.blogapi.model.role.RoleName', 'com.sopromadze.blogapi.model.user.Address', 'com.sopromadze.blogapi.model.user.Company', 'com.sopromadze.blogapi.model.user.Geo', 'com.sopromadze.blogapi.model.user.User', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.InfoRequest', 'com.sopromadze.blogapi.payload.UserIdentityAvailability', 'com.sopromadze.blogapi.payload.UserProfile', 'com.sopromadze.blogapi.payload.UserSummary', 'com.sopromadze.blogapi.repository.PostRepository', 'com.sopromadze.blogapi.repository.RoleRepository', 'com.sopromadze.blogapi.repository.UserRepository', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.UserService', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.http.HttpStatus', 'org.springframework.security.core.authority.SimpleGrantedAuthority', 'org.springframework.security.crypto.password.PasswordEncoder', 'org.springframework.stereotype.Service', 'java.util.ArrayList', 'java.util.List'] |
| Brief Description | The UserServiceImpl implements user management functionalities, including retrieving the current user, checking username and email availability, fetching user profiles, adding, updating, and deleting users, granting or revoking administrator privileges, and setting or updating user information. |

# Description

UserServiceImpl is a service class that implements the UserService interface, providing business logic related to users. It utilizes UserRepository, PostRepository, RoleRepository, and PasswordEncoder through dependency injection. Key functionalities include fetching current user information, checking username and email availability, retrieving user profiles, adding users, updating user information, deleting users, granting or revoking admin privileges, and setting or updating user details. When adding a user, it validates the uniqueness of the username and email, and assigns the USER role to new users. Update and delete operations require the current user to be either the account owner or an administrator. Updating user information supports modifications to profiles, addresses, company details, etc.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| UserServiceImpl | class | The UserServiceImpl implements user services, including user information query, registration, update, deletion, and permission management functions. It operates data through the repository layer and handles business logic. |



## Class UserServiceImpl

|      |      |
|------|------|
| Access Modifier | @Service;public |
| Type | class |
| Name | UserServiceImpl |
| Description | The UserServiceImpl implements user services, including user information query, registration, update, deletion, and permission management functions. It operates data through the repository layer and handles business logic. |


### UML Class Diagram

```mermaid
classDiagram
    class UserServiceImpl {
        -UserRepository userRepository
        -PostRepository postRepository
        -RoleRepository roleRepository
        -PasswordEncoder passwordEncoder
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

    <<Interface>> UserService {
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

    class UserRepository {
        +existsByUsername(String username) Boolean
        +existsByEmail(String email) Boolean
        +getUserByName(String username) User
        +findByUsername(String username) Optional~User~
        +save(User user) User
        +deleteById(Long id) void
        +countByCreatedBy(Long userId) Long
    }

    class PostRepository {
        +countByCreatedBy(Long userId) Long
    }

    class RoleRepository {
        +findByName(RoleName roleName) Optional~Role~
    }

    class PasswordEncoder {
        +encode(String rawPassword) String
    }

    UserServiceImpl ..|> UserService : implements
    UserServiceImpl --> UserRepository : depends on
    UserServiceImpl --> PostRepository : depends on
    UserServiceImpl --> RoleRepository : depends on
    UserServiceImpl --> PasswordEncoder : depends on
```

This diagram illustrates the `UserServiceImpl` class and its dependencies. `UserServiceImpl` implements the `UserService` interface and utilizes `UserRepository`, `PostRepository`, `RoleRepository`, and `PasswordEncoder` through dependency injection to perform user management operations, including user information queries, additions, updates, deletions, and permission management. The class diagram clearly reflects the collaboration between the service layer and the data access layer, as well as the hierarchical structure between interfaces and their implementations.


### Internal Method Call Graph

```mermaid
graph TD
    A["UserServiceImpl"]
    B["Dependency Injection: UserRepository"]
    C["Dependency Injection: PostRepository"]
    D["Dependency Injection: RoleRepository"]
    E["Dependency Injection: PasswordEncoder"]
    F["Method: getCurrentUser"]
    G["Method: checkUsernameAvailability"]
    H["Method: checkEmailAvailability"]
    I["Method: getUserProfile"]
    J["Method: addUser"]
    K["Method: updateUser"]
    L["Method: deleteUser"]
    M["Method: giveAdmin"]
    N["Method: removeAdmin"]
    O["Method: setOrUpdateInfo"]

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
    A --> L
    A --> M
    A --> N
    A --> O

    G --> B["existsByUsername"]
    H --> B["existsByEmail"]
    I --> B["getUserByName"]
    I --> C["countByCreatedBy"]
    J --> B["existsByUsername/existsByEmail"]
    J --> D["findByName"]
    J --> E["encode"]
    K --> B["getUserByName"]
    K --> E["encode"]
    L --> B["findByUsername/deleteById"]
    M --> B["getUserByName"]
    M --> D["findByName"]
    N --> B["getUserByName"]
    N --> D["findByName"]
    O --> B["findByUsername"]
    O --> C["countByCreatedBy"]
```

This flowchart illustrates the structure and invocation relationships of the UserServiceImpl class and its primary methods. The class injects four Repository components via @Autowired, encompassing 8 core business methods related to user information querying, validation, CRUD operations, and permission management. The methods achieve data persistence operations by invoking Repository components, with the addUser and updateUser methods additionally involving password encryption. Permission validation logic is embedded in methods like updateUser and deleteUser, demonstrating the integration of business logic with security controls.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| postRepository | PostRepository | Automatically injects a PostRepository instance. |
| roleRepository | RoleRepository | Using @Autowired to automatically inject an instance of RoleRepository. |
| passwordEncoder | PasswordEncoder | Automatically inject the password encoder instance. |
| userRepository | UserRepository | Using @Autowired to automatically inject an instance of UserRepository. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getCurrentUser | UserSummary | The method `getCurrentUser` receives the current user object and returns a `UserSummary` instance containing the user ID, username, surname, and given name. |
| checkEmailAvailability | UserIdentityAvailability | Check if the email is available and return the availability status. |
| removeAdmin | ApiResponse | Remove user admin privileges: Retrieve the user by username, set their role to regular user and save, then return a success message. |
| setOrUpdateInfo | UserProfile | The method updates user information, including address, company, and contact details, based on the current user's permissions. Only the user themselves or an administrator are permitted to perform this operation; otherwise, a permission exception is thrown. It returns the updated user profile along with the post count. |
| updateUser | User | Method for updating user information: Checks permissions before updating user data, throws an exception if no permission is granted. |
| getUserProfile | UserProfile | This method retrieves user information and post count by username, returning a UserProfile object containing both user profile data and post count. |
| deleteUser | ApiResponse | Method for deleting a user: After verifying permissions, delete the specified user. Throws an exception if lacking permissions or not an administrator. Returns a confirmation message upon success. |
| addUser | User | Check if the username and email are duplicates, assign user roles, and save the user information after encrypting the password. |
| giveAdmin | ApiResponse | This method grants administrator privileges to the specified user, updates the user role, saves the changes, and returns a success message upon completion. |
| checkUsernameAvailability | UserIdentityAvailability | Check if the username is available and return the availability status. |




