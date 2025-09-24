# 基础信息

|      |      |
|------|------|
| 名称 | audit |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/audit |
| 包名 | docs.src.main.java.com.sopromadze.blogapi.model.audit |
| 概述说明 | DateAudit是Java审计抽象类，含创建和修改时间字段，支持序列化。UserDateAudit继承DateAudit，增加创建和修改用户字段，使用Lombok简化代码。两者均为JPA实体基类。 |

# 说明

## 概述  
该模块提供实体审计功能，包含时间审计（DateAudit）和用户审计（UserDateAudit）两个层级。核心职责是通过JPA注解实现自动记录实体创建/修改时间和操作用户，类似操作日志的元数据跟踪。接口规范遵循JPA审计标准，例如@CreatedDate标记创建时间，@LastModifiedBy记录最后修改者。关键数据结构包括时间戳字段（createdAt/updatedAt）和用户ID字段（createdBy/updatedBy）。外部依赖项为Spring Data JPA、Lombok和Jackson。例如，DateAudit通过@EntityListeners启用审计监听，UserDateAudit继承其功能并扩展用户追踪。

## 主要业务场景  
模块适用于需要记录数据变更历史的业务场景，如博客系统的文章编辑跟踪。完整流程包含：实体创建时自动填充createdAt/createdBy，修改时更新updatedAt/updatedBy。交互模式类似事件总线模式，通过注解触发审计字段的自动更新。典型应用包括用户操作审计（例如文章修改记录）、数据版本控制等。API类型为JPA实体基类，集成案例可见于继承该抽象类的领域实体。


### 包内部结构视图

```mermaid
graph TD
    audit --> DateAudit.java
    audit --> UserDateAudit.java
```

该流程图展示了Spring Boot博客API项目中审计模型的层级结构。根节点"audit"文件夹下包含两个Java类文件：DateAudit.java和UserDateAudit.java，这两个类都继承自基础审计功能，用于处理与时间相关的审计字段。这种结构体现了审计模块的简单直接的组织方式，符合常见的企业级应用架构模式。

# 文件列表

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| [DateAudit.java](DateAudit.md) | file | 抽象类DateAudit用于审计时间，包含不可更新的创建时间和可更新的修改时间，忽略JSON序列化中的这两个字段但允许反序列化。 |
| [UserDateAudit.java](UserDateAudit.md) | file | 抽象类UserDateAudit继承DateAudit，使用Lombok注解简化代码，包含创建者和更新者字段，忽略JSON序列化中的这两个字段但允许反序列化。 |


