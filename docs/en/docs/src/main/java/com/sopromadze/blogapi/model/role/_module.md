# Basic Information

|      |      |
|------|------|
| Name | role |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/role |
| Package Name | docs.src.main.java.com.sopromadze.blogapi.model.role |
| Brief Description | The RoleName enum defines the roles ROLE_ADMIN and ROLE_USER. The Role class is a JPA entity containing an auto-incremented id and a name field of the RoleName enum type, with Lombok used to simplify the code. |

# Description

## Overview  
The core responsibility of this module is to define the user role system, identifying role categories (e.g., ROLE_ADMIN/ROLE_USER) through the enumerated type RoleName and implementing persistent storage via the JPA entity Role. The interface specification includes the mapping between enum constants and entity fields, such as the name field being associated with the RoleName enum through @Enumerated. The key data structure is the Role entity, which contains an auto-incremented primary key id and an enumerated type name field. External dependencies are limited to JPA and Lombok. For example, the Role entity uses @Table to map to the database table roles, and @Getter to automatically generate access methods.

## Key Business Scenarios  
The module is used to manage the hierarchical permissions of system users, similar to the role definition layer in the RBAC model. Business processes include role creation (e.g., initializing the name through the Role constructor) and permission validation (e.g., comparing role types via enums). Typical application patterns include querying the Role entity during user authentication and referencing the RoleName enum during permission assignment. API integration examples involve direct operations on the Role entity via JPA Repository, such as querying role information based on the name field.


### Package Internal Structure View

```mermaid
graph TD
    role --> RoleName.java
    role --> Role.java
```

This flowchart illustrates the hierarchical structure of the role model module in the Spring Boot Blog API. The top level is the `role` directory, which contains two Java class files: `RoleName.java` defines the role name enumeration, and `Role.java` implements the role entity class. This structure adheres to the standard layered specifications of a Spring Boot project, where the model layer is responsible for defining data entities and enumeration types.

# File List

| Name   | Type  | Description |
|-------|------|-------------|
| [RoleName.java](RoleName.md) | file | The enumeration RoleName defines two roles: ROLE_ADMIN (administrator) and ROLE_USER (regular user). |
| [Role.java](Role.md) | file | Java entity class Role, using JPA annotations to map the database table roles, includes an auto-incremented ID and an enum type name field, providing both a no-argument constructor and a constructor with a name parameter. |


