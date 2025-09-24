# Basic Information

|      |      |
|------|------|
| Name | config |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/config |
| Package Name | docs.src.main.java.com.sopromadze.blogapi.config |
| Brief Description | The Spring MVC configuration class sets global CORS rules, allowing specified source addresses and methods. The auditing configuration class enables JPA auditing, retrieving user IDs from the security context. The security configuration class implements JWT authentication, defines public API paths and authentication rules, disables CSRF, and registers a password encoder. |

# Description

## Overview  
This module serves as the core configuration component of the Spring Boot Blog API, primarily responsible for security control, cross-origin management, and audit tracking. It implements global CORS rule configuration via WebMvcConfigurer, supporting dynamic origin address injection. Built on Spring Security, it establishes a JWT authentication system with integrated method-level permission control. User operation auditing is achieved through JPA Auditing. Key data structures include JWT tokens, security context user information, and CORS policy configurations. It depends on Spring Security, JPA Auditing, and the Spring MVC framework. For example, `@EnableJpaAuditing` automatically records operating users, similar to an operation log system.  

## Key Business Scenarios  
The module supports the entire secure interaction workflow of the blog system: frontend accesses APIs via CORS rules, JWT filters validate request legitimacy, method-level annotations control resource permissions, and auditing components track data changes. Typical scenarios include user login (JWT issuance), cross-origin data requests (CORS allowance), and sensitive operation authorization (e.g., `@PreAuthorize`). Integration patterns encompass RESTful API protection (similar to gateway authentication), support for frontend-backend separation architectures (CORS configuration), and audit log generation. For example, `PUT /posts` requires simultaneous CORS checks, JWT validation, and role permission verification.


### Package Internal Structure View

```mermaid
graph TD
    config --> WebMvcConfig.java
    config --> AuditingConfig.java
    config --> SecutiryConfig.java
```

This flowchart illustrates three configuration files under the `config` directory in a Spring Boot blog API project. `WebMvcConfig.java` handles Web MVC configuration, `AuditingConfig.java` manages auditing functionality configuration, and `SecutiryConfig.java` (correct spelling should be `SecurityConfig`) oversees security-related configurations. All three files reside directly under the `config` directory at the same hierarchical level, collectively forming the foundational configuration module of the project.

# File List

| Name   | Type  | Description |
|-------|------|-------------|
| [WebMvcConfig.java](WebMvcConfig.md) | file | Configuration class implements cross-origin settings, allowing GET, POST, PUT, DELETE requests from specified origins, with all headers open and a cache duration of 3600 seconds. |
| [AuditingConfig.java](AuditingConfig.md) | file | To enable JPA auditing in the configuration class, define an auditor provider Bean that retrieves the current user ID based on Spring Security. |
| [SecutiryConfig.java](SecutiryConfig.md) | file | Spring Security configuration class, enabling JWT authentication, disabling CSRF, setting stateless sessions, granting open access to specific APIs, and requiring authentication for all others. |


