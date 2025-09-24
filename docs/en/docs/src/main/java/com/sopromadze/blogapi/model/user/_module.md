# Basic Information

|      |      |
|------|------|
| Name | user |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/user |
| Package Name | docs.src.main.java.com.sopromadze.blogapi.model.user |
| Brief Description | The `Company` class represents a corporate entity, inheriting from `UserDateAudit`, and includes fields such as `id` and `name`, with a one-to-one association with `User`. The `User` class represents user information, inheriting from `DateAudit`, containing basic attributes and multiple association relationships. The `Address` class represents address information, inheriting from `UserDateAudit`, with fields such as `street` and `city`, and has a one-to-one association with `Geo`. The `Geo` class represents geographic coordinates, inheriting from `UserDateAudit`, with fields like `latitude` and `longitude`, and has a one-to-one association with `Address`. |

# Description

## Overview  
The core responsibility of this module is to manage user information and its associated entities, including personal profiles, companies, addresses, and geographic location data. The interface specification adheres to JPA entity mapping, utilizes Lombok to simplify code, and establishes entity relationships through one-to-one/one-to-many associations. Key data structures include User, Company, Address, and Geo, all of which inherit from the audit base class (e.g., UserDateAudit) and share fields such as id and creation time. External dependencies include JPA, Lombok, and JSON serialization libraries (e.g., Jackson). For example, User associates with Company and Address via foreign keys, while Address further links to the Geo entity.  

## Key Business Scenarios  
The module supports full lifecycle management of users, resembling the core data model in CRM systems. Business processes encompass user registration (including company and address information), associated data queries (e.g., retrieving a company via a user), and audit tracking (inherited fields record operation timestamps). Typical applications include user management in blog systems, where Users are linked to business entities such as posts and comments. API types involve CRUD operations and relationship mapping (e.g., one-to-one User-Company queries). Integration examples include exposing user information via JSON serialization while automatically ignoring audit fields (@JsonIgnore).


### Package Internal Structure View

```mermaid
graph TD
    user --> Company.java
    user --> User.java
    user --> Address.java
    user --> Geo.java
```

This flowchart illustrates the file structure relationships under the user model in a Spring Boot blog API. The root node "user" contains four child nodes: Company.java, User.java, Address.java, and Geo.java, which collectively form the data structure of the user model. Each file represents a component of the user model, such as company information, basic user information, address information, and geographic location information.

# File List

| Name   | Type  | Description |
|-------|------|-------------|
| [Company.java](Company.md) | file | Java entity class Company, extending UserDateAudit, containing fields id, name, catchPhrase, and bs, with a one-to-one association with User, using Lombok annotations to simplify the code. |
| [User.java](User.md) | file | User entity class, containing basic information, address, roles, and associated data (todos, albums, posts, comments, etc.), with table structure and constraints defined using JPA annotations. |
| [Address.java](Address.md) | file | This is a Java entity class named Address, which extends UserDateAudit. It includes fields such as street, suite, city, and zip code, and has one-to-one relationships with Geo and User. Lombok is used to simplify the code, and JSON serialization of audit fields is ignored. |
| [Geo.java](Geo.md) | file | The Geo entity class inherits from UserDateAudit, containing latitude and longitude fields, with a one-to-one association to Address. It uses JPA annotations for ORM mapping and ignores the JSON serialization of audit fields. |


