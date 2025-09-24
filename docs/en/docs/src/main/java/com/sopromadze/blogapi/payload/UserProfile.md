# Basic Information

|      |      |
|------|------|
| Name | UserProfile |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/UserProfile.java |
| Package Name | com.sopromadze.blogapi.payload |
| Dependencies | ['com.sopromadze.blogapi.model.user.Address', 'com.sopromadze.blogapi.model.user.Company', 'lombok.AllArgsConstructor', 'lombok.Data', 'lombok.NoArgsConstructor', 'java.time.Instant'] |
| Brief Description | The UserProfile class includes fields such as user ID, username, name, join time, email, address, phone number, website, company information, and post count. |

# Description

This is a Java class named UserProfile, which represents user profile information. The class includes multiple fields: a unique identifier id, username username, first name firstName, last name lastName, join time joinedAt, email email, an address object address, phone number phone, personal website website, a company object company, and post count postCount. The class uses the @Data annotation from the Lombok library to automatically generate getter/setter methods, while also providing annotations for both all-argument and no-argument constructors.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| UserProfile | class | The UserProfile class includes fields such as user ID, name, username, email, address, phone number, website, company information, join time, and post count. |



## Class UserProfile

|      |      |
|------|------|
| Access Modifier | @Data;@AllArgsConstructor;@NoArgsConstructor;public |
| Type | class |
| Name | UserProfile |
| Description | The UserProfile class includes fields such as user ID, name, username, email, address, phone number, website, company information, join time, and post count. |


### UML Class Diagram

```mermaid
classDiagram
    class UserProfile {
        -Long id
        -String username
        -String firstName
        -String lastName
        -Instant joinedAt
        -String email
        -Address address
        -String phone
        -String website
        -Company company
        -Long postCount
        +UserProfile()
        +UserProfile(Long, String, String, String, Instant, String, Address, String, String, Company, Long)
        // Lombok auto-generates getters/setters/equals/hashCode/toString
    }

    class Address {
        <<Undefined details>>
    }

    class Company {
        <<Undefined details>>
    }

    UserProfile --> Address : contains
    UserProfile --> Company : contains
```

This class diagram illustrates the structure of the `UserProfile` entity class, which comprises 11 private fields (such as user ID, name, contact information, etc.) and two constructors. Standard methods are automatically generated via Lombok annotations. The class aggregates `Address` and `Company` component classes to form a complete data structure for user profiles, suitable for storing social profile data or business system account information. The dashed boxes indicate that the associated classes' specific attributes are not defined here.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class UserProfile"]
    B["Field: Long id"]
    C["Field: String username"]
    D["Field: String firstName"]
    E["Field: String lastName"]
    F["Field: Instant joinedAt"]
    G["Field: String email"]
    H["Field: Address address"]
    I["Field: String phone"]
    J["Field: String website"]
    K["Field: Company company"]
    L["Field: Long postCount"]
    M["Lombok Annotation: @Data"]
    N["Lombok Annotation: @AllArgsConstructor"]
    O["Lombok Annotation: @NoArgsConstructor"]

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
    A -.-> M
    A -.-> N
    A -.-> O
```

This flowchart illustrates the complete structure of the UserProfile class, containing 12 private fields and 3 Lombok annotations. The @Data annotation automatically generates getter/setter/equals methods, while @AllArgsConstructor and @NoArgsConstructor generate all-argument and no-argument constructors respectively. All fields are connected via solid arrows, with Lombok annotations represented by dotted arrows to indicate their modifier relationships, clearly presenting the data structure of the user profile entity.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| id | Long | Private long integer ID field. |
| lastName | String | Private string type variable lastName |
| phone | String | Private string type variable phone. |
| company | Company | The private member variable company, of type Company. |
| postCount | Long | Defined a private long integer variable postCount to store the number of posts. |
| address | Address | Private address object. |
| email | String | Declare a private string variable email. |
| firstName | String | Declare a private string variable firstName. |
| joinedAt | Instant | Private member variable of type Instant, representing the join time. |
| website | String | Declare a private string variable website. |
| username | String | Declare a private string variable username. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|




