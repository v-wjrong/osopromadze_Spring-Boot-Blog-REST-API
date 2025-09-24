# Basic Information

|      |      |
|------|------|
| Name | CustomUserDetailsService |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/CustomUserDetailsService.java |
| Package Name | com.sopromadze.blogapi.service |
| Dependencies | ['org.springframework.security.core.userdetails.UserDetails', 'org.springframework.security.core.userdetails.UsernameNotFoundException'] |
| Brief Description | Custom user detail service interface, providing methods to load user details by username or email, and to load user details by user ID. |

# Description

This is a Java interface named CustomUserDetailsService, which defines two core methods. The first method, loadUserByUsername, takes a username or email as a parameter and may throw a UsernameNotFoundException. It is used to load user details based on the username or email. The second method, loadUserById, takes a user ID as a parameter and is used to load user details based on the user ID. This interface is primarily used for implementing user authentication and authorization-related functionalities.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| CustomUserDetailsService | interface | Custom user details service interface, providing methods to load user details by username or email, and to load user details by user ID. |



## Class CustomUserDetailsService

|      |      |
|------|------|
| Access Modifier | public |
| Type | interface |
| Name | CustomUserDetailsService |
| Description | Custom user details service interface, providing methods to load user details by username or email, and to load user details by user ID. |


### UML Class Diagram

```mermaid
classDiagram
    class CustomUserDetailsService {
        <<Interface>>
        +UserDetails loadUserByUsername(String usernameOrEmail) throws UsernameNotFoundException
        +UserDetails loadUserById(Long id)
    }
```

This code defines an interface named `CustomUserDetailsService`, which includes two methods: `loadUserByUsername` and `loadUserById`, used to load user details by username/email and ID, respectively. The interface is marked with `<<Interface>>`, indicating its abstract nature that requires implementation by concrete classes. Both methods are public, with the former potentially throwing a `UsernameNotFoundException`. This interface is commonly used in authentication scenarios to decouple the logic of fetching user details.


### Internal Method Call Graph

```mermaid
graph TD
    A["Interface CustomUserDetailsService"]
    B["Method: UserDetails loadUserByUsername(String usernameOrEmail)"]
    C["Exception: throws UsernameNotFoundException"]
    D["Method: UserDetails loadUserById(Long id)"]

    A --> B
    B -.-> C
    A --> D
```

This flowchart illustrates the structure of the `CustomUserDetailsService` interface, which contains two core methods: `loadUserByUsername` (which may throw `UsernameNotFoundException`) and `loadUserById`. The arrows clearly indicate the hierarchical relationship between the interface and its methods, as well as the association between exceptions and methods. This interface defines the abstract contract required for user authentication, applicable to scenarios involving loading user details via username/email or ID.

### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| loadUserByUsername | UserDetails | Method for loading user information, searches for a user by username or email, throws an exception if not found. |
| loadUserById | UserDetails | Load user details by user ID. |




