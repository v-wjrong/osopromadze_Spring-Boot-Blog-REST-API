# 基础信息

|      |      |
|------|------|
| 名称 | TagServiceImpl |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/service/impl/TagServiceImpl.java |
| 包名 | com.sopromadze.blogapi.service.impl |
| 依赖项 | ['com.sopromadze.blogapi.exception.ResourceNotFoundException', 'com.sopromadze.blogapi.exception.UnauthorizedException', 'com.sopromadze.blogapi.model.Tag', 'com.sopromadze.blogapi.model.role.RoleName', 'com.sopromadze.blogapi.payload.ApiResponse', 'com.sopromadze.blogapi.payload.PagedResponse', 'com.sopromadze.blogapi.repository.TagRepository', 'com.sopromadze.blogapi.security.UserPrincipal', 'com.sopromadze.blogapi.service.TagService', 'com.sopromadze.blogapi.utils.AppUtils', 'org.springframework.beans.factory.annotation.Autowired', 'org.springframework.data.domain.Page', 'org.springframework.data.domain.PageRequest', 'org.springframework.data.domain.Pageable', 'org.springframework.data.domain.Sort', 'org.springframework.security.core.authority.SimpleGrantedAuthority', 'org.springframework.stereotype.Service', 'java.util.Collections', 'java.util.List'] |
| 概述说明 | TagServiceImpl实现了TagService接口，提供分页获取标签、按ID查询、添加、更新和删除标签功能。更新和删除操作需创建者或管理员权限。 |

# 说明

TagServiceImpl类实现了TagService接口，提供标签管理功能。它包含五个核心方法：getAllTags分页获取所有标签并按创建时间降序排列；getTag根据ID获取单个标签；addTag添加新标签；updateTag更新标签名称，仅允许创建者或管理员操作；deleteTag删除标签，同样需要创建者或管理员权限。所有操作都通过tagRepository与数据库交互，并包含完善的权限校验和异常处理机制。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| TagServiceImpl | class | TagServiceImpl实现了TagService接口，提供标签的分页查询、获取、添加、更新和删除功能。更新和删除操作需验证用户权限，仅创建者或管理员可执行。 |



## 类 TagServiceImpl

|      |      |
|------|------|
| 访问范围 | @Service;public |
| 类型 | class |
| 名称 | TagServiceImpl |
| 说明 | TagServiceImpl实现了TagService接口，提供标签的分页查询、获取、添加、更新和删除功能。更新和删除操作需验证用户权限，仅创建者或管理员可执行。 |


### UML类图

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

    TagServiceImpl ..|> TagService : 实现
    TagServiceImpl --> TagRepository : 依赖
    TagServiceImpl --> UserPrincipal : 依赖
    TagServiceImpl --> ApiResponse : 依赖
    TagServiceImpl --> Tag : 依赖
    TagServiceImpl --> PagedResponse : 依赖
    TagRepository --> Tag : 依赖
    UserPrincipal --> GrantedAuthority : 依赖
```

类图描述：该图展示了标签服务实现类TagServiceImpl与其相关组件的关系。TagServiceImpl实现了TagService接口，并依赖于TagRepository进行数据访问。它处理标签的增删改查操作，涉及分页响应PagedResponse、用户权限验证UserPrincipal、标签实体Tag和API响应ApiResponse等类。类图清晰地反映了服务层与数据访问层、业务实体间的交互关系。


### 内部方法调用关系图

```mermaid
graph TD
    A["TagServiceImpl"]
    B["方法: getAllTags"]
    C["方法: getTag"]
    D["方法: addTag"]
    E["方法: updateTag"]
    F["方法: deleteTag"]
    G["调用: AppUtils.validatePageNumberAndSize"]
    H["创建: PageRequest.of"]
    I["调用: tagRepository.findAll"]
    J["处理: tags.getContent或空列表"]
    K["返回: PagedResponse"]
    L["调用: tagRepository.findById"]
    M["抛出: ResourceNotFoundException"]
    N["调用: tagRepository.save"]
    O["权限检查: createdBy或ADMIN"]
    P["设置: tag.setName"]
    Q["创建: ApiResponse"]
    R["抛出: UnauthorizedException"]
    S["调用: tagRepository.deleteById"]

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

该流程图展示了TagServiceImpl类的核心方法调用关系。主要包含5个业务方法：分页查询(getAllTags)、按ID查询(getTag)、新增(addTag)、更新(updateTag)和删除(deleteTag)。其中updateTag和deleteTag包含权限校验逻辑，通过检查当前用户是否为创建者或管理员来决定操作权限。所有数据库操作均通过tagRepository完成，异常处理包括资源不存在(ResourceNotFoundException)和未授权(UnauthorizedException)两种情况。分页查询时通过AppUtils验证参数并构造Pageable对象。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| tagRepository | TagRepository | 使用@Autowired自动注入TagRepository实例。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| updateTag | Tag | 更新标签方法：检查用户权限，允许创建者或管理员修改标签名称，否则抛出无权操作异常。 |
| addTag | Tag | 这是一个Java方法，用于添加标签。它接收标签对象和当前用户参数，调用标签仓库保存标签并返回结果。 |
| getTag | Tag | 该方法通过ID查询标签，若不存在则抛出资源未找到异常。 |
| getAllTags | PagedResponse<Tag> | 该方法分页查询所有标签，验证参数后按创建时间降序分页获取数据，返回包含内容、页码、大小、总数、总页数和是否末页的分页响应。 |
| deleteTag | ApiResponse | 删除标签方法：检查用户权限，仅创建者或管理员可删除标签，否则抛出未授权异常。 |




