# Basic Information

|      |      |
|------|------|
| Name | TagServiceImpl |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/impl/TagServiceImpl.java |
| Package Name | com.sopromadze.blogapi.service.impl |
| Dependencies | ['com.sopromadze.blogapi.exception.ResourceNotFoundException', 'com.sopromadze.blogapi.exception.UnauthorizedException', 'com.sopromadze.blogapi.model.Tag', 'com.sopromadze.blogapi.model.role.RoleName', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.repository.TagRepository', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.TagService', 'com.sopromadze.blogapi.utils.AppUtils', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.data.domain.Page', 'org.springframework.data.domain.PageRequest', 'org.springframework.data.domain.Pageable', 'org.springframework.data.domain.Sort', 'org.springframework.security.core.authority.SimpleGrantedAuthority', 'org.springframework.stereotype.Service', 'java.util.Collections', 'java.util.List'] |
| Brief Description | TagServiceImpl implements the TagService interface, providing functionalities for paginated tag retrieval, querying by ID, adding, updating, and deleting tags. Update and delete operations require creator or administrator permissions. |

# Description

The TagServiceImpl class implements the TagService interface and provides tag management functionality. It includes five core methods: getAllTags retrieves all tags in paginated form and sorts them in descending order by creation time; getTag fetches a single tag by ID; addTag adds a new tag; updateTag modifies the tag name, which can only be performed by the creator or an administrator; deleteTag removes a tag, also requiring creator or administrator privileges. All operations interact with the database through tagRepository and incorporate comprehensive permission validation and exception handling mechanisms.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| TagServiceImpl | class | TagServiceImpl implements the TagService interface, providing functionalities for paginated query, retrieval, addition, update, and deletion of tags. Update and delete operations require user permission validation, allowing only the creator or administrator to perform them. |



## Class TagServiceImpl

|      |      |
|------|------|
| Access Modifier | @Service;public |
| Type | class |
| Name | TagServiceImpl |
| Description | TagServiceImpl implements the TagService interface, providing functionalities for paginated query, retrieval, addition, update, and deletion of tags. Update and delete operations require user permission validation, allowing only the creator or administrator to perform them. |


### UML Class Diagram

```mermaid
classDiagram
    class TagServiceImpl {
        -TagRepository tagRepository
        +PagedResponse~Tag~ getAllTags(int page, int size)
        +Tag getTag(Long id)
        +Tag addTag(Tag tag, UserPrincipal currentUser)
        +Tag updateTag(Long id, Tag newTag, UserPrincipal currentUser)
        +ApiResponse deleteTag(Long id, UserPrincipal currentUser)
    }

    class TagService {
        <<Interface>>
        +PagedResponse~Tag~ getAllTags(int page, int size)
        +Tag getTag(Long id)
        +Tag addTag(Tag tag, UserPrincipal currentUser)
        +Tag updateTag(Long id, Tag newTag, UserPrincipal currentUser)
        +ApiResponse deleteTag(Long id, UserPrincipal currentUser)
    }

    class TagRepository {
        <<Interface>>
        +Page~Tag~ findAll(Pageable pageable)
        +Optional~Tag~ findById(Long id)
        +Tag save(Tag tag)
        +void deleteById(Long id)
    }

    class PagedResponse~T~ {
        +List~T~ content
        +int page
        +int size
        +long totalElements
        +int totalPages
        +boolean last
    }

    class ApiResponse {
        -Boolean success
        -String message
    }

    class UserPrincipal {
        -Long id
        +Long getId()
        +Collection~GrantedAuthority~ getAuthorities()
    }

    class Tag {
        -Long id
        -String name
        -Long createdBy
        +String getName()
        +void setName(String name)
        +Long getCreatedBy()
    }

    TagServiceImpl ..|> TagService : implements
    TagServiceImpl --> TagRepository : depends
    TagServiceImpl --> UserPrincipal : depends
    TagServiceImpl --> ApiResponse : depends
    TagServiceImpl --> Tag : depends
    TagServiceImpl --> PagedResponse : depends
    TagRepository --> Tag : depends
    UserPrincipal --> GrantedAuthority : depends
```

Class Diagram Description: This diagram illustrates the relationship between the tag service implementation class TagServiceImpl and its related components. TagServiceImpl implements the TagService interface and relies on TagRepository for data access. It handles CRUD operations for tags, involving classes such as PagedResponse for paginated responses, UserPrincipal for user authentication, Tag entity, and ApiResponse for API responses. The class diagram clearly reflects the interaction between the service layer, data access layer, and business entities.


### Internal Method Call Graph

```mermaid
graph TD
    A["TagServiceImpl"]
    B["Method: getAllTags"]
    C["Method: getTag"]
    D["Method: addTag"]
    E["Method: updateTag"]
    F["Method: deleteTag"]
    G["Invoke: AppUtils.validatePageNumberAndSize"]
    H["Create: PageRequest.of"]
    I["Invoke: tagRepository.findAll"]
    J["Process: tags.getContent or empty list"]
    K["Return: PagedResponse"]
    L["Invoke: tagRepository.findById"]
    M["Throw: ResourceNotFoundException"]
    N["Invoke: tagRepository.save"]
    O["Permission Check: createdBy or ADMIN"]
    P["Set: tag.setName"]
    Q["Create: ApiResponse"]
    R["Throw: UnauthorizedException"]
    S["Invoke: tagRepository.deleteById"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    B --> G
    B --> H
    B --> I
    B --> J
    B --> K
    C --> L
    C --> M
    D --> N
    E --> L
    E --> O
    E --> P
    E --> N
    E --> Q
    E --> R
    F --> L
    F --> O
    F --> S
    F --> Q
    F --> R
```

This flowchart illustrates the core method invocation relationships within the TagServiceImpl class. It primarily includes five business methods: paginated query (getAllTags), query by ID (getTag), add (addTag), update (updateTag), and delete (deleteTag). The updateTag and deleteTag methods incorporate permission validation logic, determining operation permissions by checking whether the current user is the creator or an administrator. All database operations are performed through tagRepository, with exception handling covering two scenarios: resource not found (ResourceNotFoundException) and unauthorized access (UnauthorizedException). During paginated queries, parameters are validated via AppUtils, and a Pageable object is constructed.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| tagRepository | TagRepository | Use @Autowired to automatically inject an instance of TagRepository. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| updateTag | Tag | Method for updating tags: Check user permissions, allowing creators or administrators to modify tag names, otherwise throw an unauthorized operation exception. |
| addTag | Tag | This is a Java method for adding tags. It takes a tag object and the current user as parameters, calls the tag repository to save the tag, and returns the result. |
| getTag | Tag | This method queries a tag by ID, and throws a resource not found exception if it does not exist. |
| getAllTags | PagedResponse<Tag> | This method paginates and queries all tags, validates the parameters, retrieves the data in descending order of creation time, and returns a paginated response containing the content, page number, size, total count, total pages, and whether it is the last page. |
| deleteTag | ApiResponse | Method for deleting a label: Check user permissions, only the creator or administrator can delete the label, otherwise throw an unauthorized exception. |




