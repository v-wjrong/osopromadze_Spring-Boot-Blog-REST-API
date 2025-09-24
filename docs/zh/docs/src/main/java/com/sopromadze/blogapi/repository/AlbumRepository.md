# 基础信息

|      |      |
|------|------|
| 名称 | AlbumRepository |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/repository/AlbumRepository.java |
| 包名 | com.sopromadze.blogapi.repository |
| 依赖项 | ['com.sopromadze.blogapi.model.Album', 'org.springframework.data.domain.Page', 'org.springframework.data.domain.Pageable', 'org.springframework.data.jpa.repository.JpaRepository', 'org.springframework.stereotype.Repository'] |
| 概述说明 | 这是一个Spring Data JPA仓库接口，用于操作Album实体，提供按用户ID分页查询相册的功能。 |

# 说明

这是一个Spring Data JPA的专辑仓库接口，使用@Repository注解标记。该接口继承自JpaRepository，提供对Album实体和Long类型主键的基本CRUD操作。其中定义了一个分页查询方法findByCreatedBy，通过用户ID参数和可分页参数来获取该用户创建的所有专辑分页列表。这个接口简化了数据库访问层的实现，自动生成查询逻辑。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| AlbumRepository | interface | AlbumRepository接口继承JpaRepository，提供按用户ID分页查询专辑的方法。 |



## 类 AlbumRepository

|      |      |
|------|------|
| 访问范围 | @Repository;public |
| 类型 | interface |
| 名称 | AlbumRepository |
| 说明 | AlbumRepository接口继承JpaRepository，提供按用户ID分页查询专辑的方法。 |


### UML类图

```mermaid
classDiagram
    class Album {
        // 专辑实体类
    }

    class JpaRepository~T, ID~ {
        <<Interface>>
        // Spring Data JPA基础接口
    }

    class AlbumRepository {
        <<Interface>>
        +Page~Album~ findByCreatedBy(Long userId, Pageable pageable)
    }

    AlbumRepository --|> JpaRepository : 继承
    JpaRepository ..> Album : 泛型参数
```

类图描述：该图展示了一个Spring Data JPA仓库接口`AlbumRepository`，它继承自泛型接口`JpaRepository<Album, Long>`。`AlbumRepository`作为数据访问层接口，定义了按创建者分页查询专辑的方法`findByCreatedBy`，体现了Spring Data JPA的接口继承关系和实体类型绑定机制。


### 内部方法调用关系图

```mermaid
graph TD
    A["接口AlbumRepository"]
    B["继承关系: extends JpaRepository<Album, Long>"]
    C["分页查询方法: Page<Album> findByCreatedBy(Long userId, Pageable pageable)"]
    D["JPA基础功能: save/findAll/delete等"]
    
    A -->|继承| B
    B -->|提供| D
    A -->|声明| C
```

这段流程图描述了Spring Data JPA中AlbumRepository接口的结构。该接口继承自JpaRepository获得基础CRUD功能，同时自定义了按用户ID分页查询专辑的方法。图中清晰展示了继承关系、基础功能继承和自定义查询方法的声明，体现了JpaRepository通过方法命名自动生成查询语句的特性。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| findByCreatedBy | Page<Album> | 根据用户ID分页查询相册列表，返回分页结果。 |




