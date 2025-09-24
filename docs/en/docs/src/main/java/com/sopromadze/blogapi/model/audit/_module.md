# Basic Information

|      |      |
|------|------|
| Name | audit |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/audit |
| Package Name | docs.src.main.java.com.sopromadze.blogapi.model.audit |
| Brief Description | DateAudit is a Java audit abstract class containing creation and modification time fields, supporting serialization. UserDateAudit extends DateAudit by adding creator and modifier user fields, using Lombok to simplify code. Both serve as base classes for JPA entities. |

# Description

## Overview  
This module provides entity auditing functionality, comprising two levels: date auditing (DateAudit) and user auditing (UserDateAudit). Its core responsibility is to automatically record entity creation/modification times and operating users through JPA annotations, similar to metadata tracking in operation logs. The interface specification complies with JPA auditing standards, such as using @CreatedDate to mark creation time and @LastModifiedBy to record the last modifier. Key data structures include timestamp fields (createdAt/updatedAt) and user ID fields (createdBy/updatedBy). External dependencies include Spring Data JPA, Lombok, and Jackson. For example, DateAudit enables auditing listeners via @EntityListeners, while UserDateAudit inherits its functionality and extends user tracking.

## Primary Business Scenarios  
The module is suitable for business scenarios requiring historical data change tracking, such as article edit monitoring in a blog system. The complete process includes: automatically populating createdAt/createdBy upon entity creation and updating updatedAt/updatedBy during modifications. The interaction pattern resembles an event bus model, where annotations trigger automatic updates of auditing fields. Typical applications include user operation auditing (e.g., article modification records) and data version control. The API type is a JPA entity base class, and integration examples can be seen in domain entities inheriting this abstract class.


### Package Internal Structure View

```mermaid
graph TD
    audit --> DateAudit.java
    audit --> UserDateAudit.java
```

This flowchart illustrates the hierarchical structure of the audit model in the Spring Boot Blog API project. The root node "audit" folder contains two Java class files: DateAudit.java and UserDateAudit.java, both of which inherit from the base audit functionality for handling time-related audit fields. This structure demonstrates the straightforward organization of the audit module, aligning with common enterprise application architecture patterns.

# File List

| Name   | Type  | Description |
|-------|------|-------------|
| [DateAudit.java](DateAudit.md) | file | The abstract class DateAudit is used for time auditing, containing a non-updatable creation time and an updatable modification time, ignoring these two fields in JSON serialization but allowing deserialization. |
| [UserDateAudit.java](UserDateAudit.md) | file | The abstract class UserDateAudit extends DateAudit, utilizing Lombok annotations to simplify code. It includes creator and updater fields, which are ignored during JSON serialization but remain deserializable. |


