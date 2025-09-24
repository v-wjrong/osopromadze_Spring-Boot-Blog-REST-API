
# Spring-Boot-Blog-REST-API

## Overview  
This project is a blog system backend built on Spring Boot, with its core positioning as a lightweight engine providing standardized content management services, akin to a "mini WordPress" in the digital publishing field. It primarily addresses the end-to-end needs of individuals and small-to-medium teams in content creation, publishing, and permission management, enabling rapid deployment through modular design.  

The architecture adopts a layered monolithic design, utilizing Spring Security for authentication and authorization, and JPA for data persistence, forming a three-tier call chain of Controller-Service-Repository. Core resources include a JWT token system, standardized DTO interaction models, and automated audit logs, such as stateless authentication implemented via JwtAuthenticationFilter. The tech stack integrates core components of the Spring ecosystem, leveraging tools like Lombok to simplify POJO development and ModelMapper for object conversion.  

## What is Spring-Boot-Blog-REST-API?  
This system consists of three main modules—user authentication, content management, and permission control—forming a collaborative workflow of "authentication gateway → business processing → data persistence." It implements resource operations based on RESTful protocols, such as issuing tokens via the HS256 algorithm of JWT, resembling a distributed Session solution. Modules interact through standardized DTOs, like PageDTO for unified pagination responses and AlbumRequest for standardized album creation parameters.  

Technically, it employs a declarative development paradigm, such as PostRepository automatically generating SQL through derived queries, akin to an intelligent ORM proxy. Typical use cases include personal blog operations (e.g., managing article tags after JWT login) and team collaboration platforms (e.g., ADMIN role assignment for review permissions). A concrete example is: user login triggers AuthController to issue a token, followed by PostController executing a paginated query, where JwtAuthenticationFilter verifies permission levels, and finally returns structured data via PageDTO.

## Quick Navigation

### 💻 Developers

- [Development Guide](summary/dev_guide.md) - Quickly get started with project development


- [Module Description](docs/_module.md) - Detailed explanation of project modules


### 🏗️ Architect

- [System Architecture](summary/system_architecture.md) - System Architecture


### ↔️ API Documentation

- <a href='https://code2docs.ai/wiki/osopromadze/Spring-Boot-Blog-REST-API/29a2558f5dfe9d65cd4ac8f23184f27ce939d0aa/api-viewer.html' target='_blank'>API Documentation</a> - API Documentation

