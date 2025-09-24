# Basic Information

|      |      |
|------|------|
| Name | UserPrincipal |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/security/UserPrincipal.java |
| Package Name | com.sopromadze.blogapi.security |
| Dependencies | ['com.fasterxml.jackson.annotation.JsonIgnore', 'com.sopromadze.blogapi.model.user.User', 'org.springframework.security.core.GrantedAuthority', 'org.springframework.security.core.authority.SimpleGrantedAuthority', 'org.springframework.security.core.userdetails.UserDetails', 'java.util.ArrayList', 'java.util.Collection', 'java.util.List', 'java.util.Objects', 'java.util.stream.Collectors'] |
| Brief Description | The UserPrincipal class implements the UserDetails interface, containing user ID, name, username, email, password, and permission information, while providing account status checks and permission management functionality. |

# Description

The `UserPrincipal` class implements the `UserDetails` interface to represent user authentication information. It includes attributes such as user ID, name, username, email, password, and a collection of authorities, where the email and password are marked as non-serializable. It provides a constructor and a static factory method `create` for instantiating objects. The class overrides several methods from the `UserDetails` interface, including those for retrieving authorities, password, username, and checking account status. It implements `equals` and `hashCode` methods based on the user ID for comparison. Additionally, it offers getter methods to access basic user information.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| UserPrincipal | class | The UserPrincipal class implements the UserDetails interface, encapsulating user information such as ID, name, username, password, and permissions, while providing account status checks and equals/hashCode methods. |



## Class UserPrincipal

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | UserPrincipal |
| Description | The UserPrincipal class implements the UserDetails interface, encapsulating user information such as ID, name, username, password, and permissions, while providing account status checks and equals/hashCode methods. |


### UML Class Diagram

```mermaid
classDiagram
    class UserPrincipal {
        <<Interface>> UserDetails
        -Long id
        -String firstName
        -String lastName
        -String username
        -String email
        -String password
        -Collection~GrantedAuthority~ authorities
        +UserPrincipal(Long id, String firstName, String lastName, String username, String email, String password, Collection~GrantedAuthority~ authorities)
        +static UserPrincipal create(User user) UserPrincipal
        +Long getId()
        +String getEmail()
        +Collection~GrantedAuthority~ getAuthorities()
        +String getPassword()
        +String getUsername()
        +boolean isAccountNonExpired()
        +boolean isAccountNonLocked()
        +boolean isCredentialsNonExpired()
        +boolean isEnabled()
        +boolean equals(Object object)
        +int hashCode()
        +String getFirstName()
        +String getLastName()
    }

    interface UserDetails {
        <<Interface>>
        +Collection~GrantedAuthority~ getAuthorities()
        +String getPassword()
        +String getUsername()
        +boolean isAccountNonExpired()
        +boolean isAccountNonLocked()
        +boolean isCredentialsNonExpired()
        +boolean isEnabled()
    }

    UserPrincipal ..|> UserDetails : implements
```

Class diagram description: The UserPrincipal class implements the UserDetails interface to encapsulate user authentication information. It includes private attributes such as user ID, name, username, email, password, etc., along with constructor methods and multiple getter methods. Notably, it provides a static factory method `create` to instantiate from a User object, and implements `equals` and `hashCode` methods for comparison based on user ID. The class also fulfills the UserDetails interface requirements for account status checks, with default returns of `true` indicating the account is always active.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class UserPrincipal"]
    B["Property: Long id"]
    C["Property: String firstName"]
    D["Property: String lastName"]
    E["Property: String username"]
    F["@JsonIgnore Property: String email"]
    G["@JsonIgnore Property: String password"]
    H["Property: Collection<? extends GrantedAuthority> authorities"]
    I["Constructor: UserPrincipal(id, firstName, lastName, username, email, password, authorities)"]
    J["Static factory method: create(User user)"]
    K["Method: getId()"]
    L["Method: getEmail()"]
    M["Override method: getAuthorities()"]
    N["Override method: getPassword()"]
    O["Override method: getUsername()"]
    P["Override method: isAccountNonExpired()"]
    Q["Override method: isAccountNonLocked()"]
    R["Override method: isCredentialsNonExpired()"]
    S["Override method: isEnabled()"]
    T["Override method: equals(Object object)"]
    U["Override method: hashCode()"]
    V["Method: getFirstName()"]
    W["Method: getLastName()"]
    X["Internal logic: Null-check for authorities"]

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
    A --> P
    A --> Q
    A --> R
    A --> S
    A --> T
    A --> U
    A --> V
    A --> W
    I --> X
    J -->|"Convert roles to authorities"| M
```

This flowchart illustrates the complete structure of the UserPrincipal class, which is a security authentication principal class implementing the UserDetails interface. Core functionalities include: initializing user information through constructors, converting User objects via static factory methods, overriding authentication methods from the UserDetails interface, and implementing equals/hashCode for identity comparison. Notably, it demonstrates security design principles through defensive copying of the authorities collection and @JsonIgnore serialization control for sensitive fields.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| password | String | Ignore password fields in JSON serialization. |
| username | String | Declare a private string variable username. |
| id | Long | Private long integer ID field. |
| firstName | String | Declare a private string variable firstName. |
| email | String | Ignore the email field in JSON serialization. |
| authorities | Collection<? extends GrantedAuthority> | Declare a private collection variable named authorities to store permission information of type GrantedAuthority or its subclasses. |
| serialVersionUID = 1L | long | Declare a private static final serial version UID initialized to 1L. |
| lastName | String | Declare a private string variable lastName. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| hashCode | int | This method overrides the hashCode function, using the object's id property to generate the hash value. |
| getFirstName | String | Methods to get the name, returns the value of the firstName variable. |
| getUsername | String | Method override, returns the value of the username variable. |
| equals | boolean | This method checks if objects are equal: first by comparing references, then verifying non-null status and type consistency, and finally comparing ID fields. |
| getId | Long | This is a Java method that returns the value of a long integer variable id. |
| isEnabled | boolean | The method isEnabled always returns true, indicating that the feature is enabled. |
| getAuthorities | Collection<? extends GrantedAuthority> | This method returns a set of user permissions. If the permissions are empty, it returns null; otherwise, it returns a copy of the permission list. |
| getPassword | String | Rewrite the getPassword method to return the value of the password field. |
| isAccountNonExpired | boolean | This method overrides the account expiration check and always returns true to indicate that the account never expires. |
| isCredentialsNonExpired | boolean | The method always returns true, indicating that user credentials never expire. |
| create | UserPrincipal | Create a UserPrincipal method to generate a user principal containing ID, name, username, email, password, and a list of role permissions based on a User object. |
| isAccountNonLocked | boolean | This method always returns true, indicating that the account is not locked. |
| getEmail | String | Methods to obtain the email string. |
| getLastName | String | Methods to retrieve the surname, returning the lastName value of string type. |




