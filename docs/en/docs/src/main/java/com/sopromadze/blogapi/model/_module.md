# Basic Information

|      |      |
|------|------|
| Name | model |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model |
| Package Name | docs.src.main.java.com.sopromadze.blogapi.model |
| Brief Description | This module provides JPA entity auditing functionality, supporting time and user operation recording, suitable for data change tracking scenarios. It includes role management, user information and associated entity (company, address, etc.) management, as well as blog system-related entities (articles, comments, albums, etc.). All entities inherit from the audit base class, with automatic field population and relationship mapping achieved through annotations. |

# Description

## Overview  
The core responsibility of this module is to construct the data model and audit trail system for the blog system, encompassing three major functionalities: entity auditing, user role management, and business entity association. It automatically records operational metadata through JPA audit base classes (DateAudit/UserDateAudit), similar to metadata tracking in operation logs. The role system implements the RBAC model using enum mapping, while business entities (e.g., Post/User) form a complete data graph through inheritance and associations. The interface specifications adhere to JPA standards, such as `@CreatedDate` for timestamp marking and `@Enumerated` for role enum association. Key data structures include audit fields (createdAt/user), the role entity `Role`, and 10+ business entities (e.g., `Post` with tags association). External dependencies include Spring Data JPA, Lombok, and Jackson.  

## Key Business Scenarios  
The module supports the entire business lifecycle of the blog, serving as the core data layer akin to a CMS system. Business processes include: 1) User registration and role assignment (validating permissions via the `RoleName` enum); 2) Content creation (e.g., `Post` automatically records authors and modification times); 3) Data association queries (e.g., `User-Comment` cascading operations). Typical interaction patterns involve annotation-driven automatic auditing (e.g., `@LastModifiedBy` for updating users) and entity relationship mapping (e.g., `Album-Photo` one-to-many). Application scenarios include: article version tracking (inheriting audit fields), permission control (based on the `Role` entity), and content aggregation (via `Post-Tag` many-to-many). API integration examples can be observed in all entity classes inheriting `UserDateAudit`.


### Package Internal Structure View

```mermaid
graph TD
    model --> audit
    model --> role
    model --> user
    model --> Todo.java
    model --> Post.java
    model --> Album.java
    model --> Tag.java
    model --> Category.java
    model --> Photo.java
    model --> Comment.java
    audit --> DateAudit.java
    audit --> UserDateAudit.java
    role --> RoleName.java
    role --> Role.java
    user --> Company.java
    user --> User.java
    user --> Address.java
    user --> Geo.java
```

This flowchart illustrates the model layer structure of a Spring Boot blog API. The root node "model" contains three subdirectories (audit, role, user) and multiple entity class files. The audit directory includes two audit-related classes, the role directory contains role definition classes, and the user directory comprises multiple user-related entity classes. Additionally, there are business entity classes directly under the model layer such as Post, Comment, etc.

# File List

| Name   | Type  | Description |
|-------|------|-------------|
| [Todo.java](Todo.md) | file | This is a Todo entity class that extends UserDateAudit, containing id, title, completed fields and a user association, with table structure and constraints defined using JPA annotations. |
| [Post.java](Post.md) | file | Post entity class, containing id, title, and body fields, associated with User, Category, Comment, and Tag, using JPA annotations to define table relationships and constraints. |
| [Album.java](Album.md) | file | The Java entity class Album extends UserDateAudit and includes fields such as id, title, user, and photo. It uses JPA annotations to define table relationships and constraints, with the title being unique. It supports lazy loading and cascade operations. |
| [Tag.java](Tag.md) | file | Java entity class Tag, inheriting UserDateAudit, containing id and name fields along with a many-to-many relationship with Post, using JPA and Lombok annotations to simplify the code. |
| [Category.java](Category.md) | file | Java entity class Category, extending UserDateAudit, containing id and name fields with a one-to-many relationship to Post, using JPA and Lombok annotations. |
| [Photo.java](Photo.md) | file | The Photo entity class inherits from UserDateAudit, containing fields id, title, url, and thumbnailUrl, with a many-to-one relationship to Album and a unique constraint on title. |
| [Comment.java](Comment.md) | file | Java entity class Comment, containing fields for ID, name, email, and content, associated with Post and User, using Lombok to simplify code, and implementing data validation and auditing functionality. |
| [user](user/_module.md) | package | The `Company` class represents a corporate entity, inheriting from `UserDateAudit`, and includes fields such as `id` and `name`, with a one-to-one association with `User`. The `User` class represents user information, inheriting from `DateAudit`, containing basic attributes and multiple association relationships. The `Address` class represents address information, inheriting from `UserDateAudit`, with fields such as `street` and `city`, and has a one-to-one association with `Geo`. The `Geo` class represents geographic coordinates, inheriting from `UserDateAudit`, with fields like `latitude` and `longitude`, and has a one-to-one association with `Address`. |
| [role](role/_module.md) | package | The RoleName enum defines the roles ROLE_ADMIN and ROLE_USER. The Role class is a JPA entity containing an auto-incremented id and a name field of the RoleName enum type, with Lombok used to simplify the code. |
| [audit](audit/_module.md) | package | DateAudit is a Java audit abstract class containing creation and modification time fields, supporting serialization. UserDateAudit extends DateAudit by adding creator and modifier user fields, using Lombok to simplify code. Both serve as base classes for JPA entities. |


