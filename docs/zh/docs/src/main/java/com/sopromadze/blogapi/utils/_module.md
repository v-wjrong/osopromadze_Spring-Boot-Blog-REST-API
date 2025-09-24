# 基础信息

|      |      |
|------|------|
| 名称 | utils |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/utils |
| 包名 | docs.src.main.java.com.sopromadze.blogapi.utils |
| 概述说明 | AppUtils类验证分页参数有效性，无效时抛出异常。AppConstants类定义分页参数、实体名等静态常量，统一管理配置。 |

# 说明

## 概述  
该模块核心职责是提供分页参数验证工具和统一管理应用常量。接口规范包括验证分页参数的有效性（例如页码非负、每页大小不超过最大值）和使用预定义常量确保配置一致性。关键数据结构涉及分页参数（page/size）和静态常量（如MAX_PAGE_SIZE）。外部依赖仅为Spring框架的异常处理机制。例如通过BlogapiException返回HTTP 400状态码。

## 主要业务场景  
模块主要用于分页查询场景，通过验证参数边界（例如size≤30）保障系统稳定性。典型交互模式为：前端传递分页参数→后端校验→异常时返回规范错误。功能完整性体现在同时处理数值有效性和业务规则（类似参数守卫模式）。例如User查询时自动应用默认页码0和大小30的常量配置。


### 包内部结构视图

```mermaid
graph TD
    utils --> AppUtils.java
    utils --> AppConstants.java
```

该流程图展示了Spring Boot博客API项目中utils目录下的文件结构。utils作为父节点，包含两个工具类文件：AppUtils.java和AppConstants.java。这两个文件都属于项目工具类，用于存放通用工具方法和常量定义，结构清晰简单。

# 文件列表

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| [AppUtils.java](AppUtils.md) | file | AppUtils类中的validatePageNumberAndSize方法用于验证页码和大小，确保页码不小于0，大小不小于0且不超过MAX_PAGE_SIZE，否则抛出异常。 |
| [AppConstants.java](AppConstants.md) | file | 定义应用常量：默认分页参数、实体名称及权限提示信息。 |


