# Basic Information

|      |      |
|------|------|
| Name | payload |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload |
| Package Name | docs.src.main.java.com.sopromadze.blogapi.payload |
| Brief Description | AlbumRequest handles album requests, including id, title, user, and photo fields, ensuring data security. ApiResponse encapsulates API responses, containing success, message, and status fields. DateAuditPayload records creation and update times. PagedResponse encapsulates paginated results. LoginRequest processes login data. UserSummary stores basic user information. PhotoResponse represents photo data. InfoRequest stores address and other details. UserIdentityAvailability checks user identity availability. PhotoRequest processes photo requests. UserProfile represents user profiles. PostResponse and PostRequest handle post data. CommentRequest processes comments. SignUpRequest handles registration. ExceptionResponse encapsulates exception information. JwtAuthenticationResponse handles JWT responses. UserDateAuditPayload extends time audit functionality. |

# Description

## Overview  
This module serves as the Data Transfer Object (DTO) layer for the Spring Boot blog system, with its core responsibility being the standardization of data formats for frontend-backend interactions. It covers scenarios such as user authentication, content management (albums/photos/posts), and system responses. The interface specifications adhere to RESTful principles, for example, `ApiResponse` uniformly encapsulates operation status and messages, while `PagedResponse` handles paginated data. Key data structures include the time-audit base class (`DateAuditPayload`), the user-extended base class (`UserDateAuditPayload`), and various entity DTOs (e.g., `AlbumRequest`/`PhotoResponse`).  

External dependencies primarily include Lombok (for automatic method generation), Jackson (for JSON serialization), and JSR 303 validation annotations (e.g., `@NotBlank`). For instance, `UserProfile` uses `@Data` to simplify code, while `SignUpRequest` implements field validation through annotations. All DTOs prioritize data security, such as `getPhoto` returning defensive copies, akin to immutable collection patterns.  

## Key Business Scenarios  
The module supports three major scenarios: user authentication (e.g., `LoginRequest`/`JwtAuthenticationResponse`), content management (e.g., `PostRequest`/`CommentRequest`), and system monitoring (e.g., `ExceptionResponse`). Business processes are highly standardized, for example, album management submits data via `AlbumRequest` and returns timestamped results via `AlbumResponse`, resembling CRUD operation chains.  

The interaction model uniformly adopts a request-response pattern, such as paginated queries returning `PagedResponse<PhotoResponse>`, which includes content lists and metadata. Typical integration cases include user registration (`SignUpRequest` → `ApiResponse`), JWT authentication (returning Bearer tokens), and exception handling (encapsulating error codes and message stacks). All designs reflect loose-coupling characteristics, such as `UserSummary` exposing only essential fields, similar to the facade pattern.


### Package Internal Structure View

```mermaid
graph TD
    payload --> request
    payload --> ApiResponse.java
    payload --> DateAuditPayload.java
    payload --> PagedResponse.java
    payload --> LoginRequest.java
    payload --> UserSummary.java
    payload --> PhotoResponse.java
    payload --> InfoRequest.java
    payload --> UserIdentityAvailability.java
    payload --> PhotoRequest.java
    payload --> UserProfile.java
    payload --> PostResponse.java
    payload --> AlbumResponse.java
    payload --> PostRequest.java
    payload --> CommentRequest.java
    payload --> SignUpRequest.java
    payload --> ExceptionResponse.java
    payload --> JwtAuthenticationResponse.java
    payload --> UserDateAuditPayload.java
    request --> AlbumRequest.java
```

This flowchart illustrates the hierarchical structure of the payload module in a Spring Boot blog API. The root node is "payload," which includes a "request" subdirectory and 18 Java files. The "request" directory contains the "AlbumRequest.java" file. The overall structure clearly demonstrates the organization of request/response class files, adhering to the common Data Transfer Object design pattern for REST APIs.

# File List

| Name   | Type  | Description |
|-------|------|-------------|
| [ApiResponse.java](ApiResponse.md) | file | Defined a Java class named ApiResponse for encapsulating API response data, containing fields such as success, message, and status, with support for serialization. |
| [DateAuditPayload.java](DateAuditPayload.md) | file | The abstract class DateAuditPayload contains fields for creation and update timestamps along with their corresponding getter and setter methods. |
| [PagedResponse.java](PagedResponse.md) | file | Pagination response class, containing a list of content, page number, page size, total number of elements, total pages, and an end-of-page flag. The content list is set to be unmodifiable. |
| [LoginRequest.java](LoginRequest.md) | file | Login request class, containing username or email and password fields, all of which are non-nullable. |
| [UserSummary.java](UserSummary.md) | file | The UserSummary class includes fields for user ID, username, last name, and first name, utilizing Lombok annotations to simplify the code. |
| [PhotoResponse.java](PhotoResponse.md) | file | The PhotoResponse class contains fields such as photo ID, title, URL, thumbnail URL, and album ID, which are used to encapsulate photo response data. |
| [InfoRequest.java](InfoRequest.md) | file | The InfoRequest class includes fields such as address, company information, and geographic coordinates, with non-null validation for some fields. |
| [UserIdentityAvailability.java](UserIdentityAvailability.md) | file | This is a Java class named UserIdentityAvailability, utilizing Lombok annotations @Data and @AllArgsConstructor, containing a boolean field 'available' to indicate availability. |
| [PhotoRequest.java](PhotoRequest.md) | file | The PhotoRequest class includes fields for title, URL, thumbnail URL, and album ID, all with non-null and length validation. |
| [UserProfile.java](UserProfile.md) | file | The UserProfile class includes fields such as user ID, username, name, join time, email, address, phone number, website, company information, and post count. |
| [PostResponse.java](PostResponse.md) | file | The PostResponse class includes fields for title, body, category, and tags. Tags are returned as a copy via getTags, while setTags is configured to use an unmodifiable list. |
| [AlbumResponse.java](AlbumResponse.md) | file | The `AlbumResponse` class inherits from `UserDateAuditPayload`, containing fields such as `id`, `title`, `user`, and `photo`, where `photo` uses an immutable list to protect data. |
| [PostRequest.java](PostRequest.md) | file | The PostRequest class includes fields for title, body, category ID, and tags. The title must be at least 10 characters long, the body must be at least 50 characters long, the category ID cannot be empty, and the tag list returns a copy when non-empty and cannot be modified. |
| [CommentRequest.java](CommentRequest.md) | file | The CommentRequest class contains a non-null body field with a minimum length of 10 characters. |
| [SignUpRequest.java](SignUpRequest.md) | file | Registration request class, containing fields for name, username, email, and password, all with non-null and length validation. The email must conform to a specific format. |
| [ExceptionResponse.java](ExceptionResponse.md) | file | Exception response class, containing error information, status code, message list, and timestamp. The message list is immutable, and the timestamp is automatically generated during construction. |
| [JwtAuthenticationResponse.java](JwtAuthenticationResponse.md) | file | The JwtAuthenticationResponse class contains the accessToken and tokenType fields, with its constructor accepting an accessToken parameter and tokenType defaulting to Bearer. |
| [UserDateAuditPayload.java](UserDateAuditPayload.md) | file | The abstract class `UserDateAuditPayload` extends `DateAuditPayload` and includes creator and updater fields, using Lombok annotations to automatically generate `equals`, `hashCode`, and getter/setter methods. |
| [request](request/_module.md) | package | The AlbumRequest class includes ID, title, user, and a list of photos, providing methods to get and set photos while ensuring the photo list is immutable. |


