# Basic Information

|      |      |
|------|------|
| Name | utils |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/utils |
| Package Name | docs.src.main.java.com.sopromadze.blogapi.utils |
| Brief Description | The AppUtils class validates the effectiveness of pagination parameters and throws exceptions when invalid. The AppConstants class defines static constants such as pagination parameters and entity names, providing centralized configuration management. |

# Description

## Overview  
The core responsibility of this module is to provide pagination parameter validation tools and uniformly manage application constants. The interface specifications include validating the effectiveness of pagination parameters (e.g., non-negative page numbers, page size not exceeding the maximum value) and using predefined constants to ensure configuration consistency. Key data structures involve pagination parameters (page/size) and static constants (e.g., MAX_PAGE_SIZE). The only external dependency is the Spring framework's exception handling mechanism. For example, HTTP 400 status codes are returned via BlogapiException.  

## Primary Business Scenarios  
The module is primarily used in paginated query scenarios, ensuring system stability by validating parameter boundaries (e.g., size ≤ 30). The typical interaction pattern is: frontend passes pagination parameters → backend validates → returns standardized errors if exceptions occur. Functional completeness is reflected in simultaneously handling numerical validity and business rules (similar to the parameter guard pattern). For example, during User queries, default constants like page 0 and size 30 are automatically applied.


### Package Internal Structure View

```mermaid
graph TD
    utils --> AppUtils.java
    utils --> AppConstants.java
```

This flowchart illustrates the file structure under the utils directory in a Spring Boot blog API project. The parent node 'utils' contains two utility class files: AppUtils.java and AppConstants.java. Both files belong to the project's utility classes, serving to store common utility methods and constant definitions, presenting a clear and simple structure.

# File List

| Name   | Type  | Description |
|-------|------|-------------|
| [AppUtils.java](AppUtils.md) | file | The validatePageNumberAndSize method in the AppUtils class is used to validate page numbers and sizes, ensuring that the page number is not less than 0 and the size is not less than 0 nor exceeds MAX_PAGE_SIZE, otherwise an exception is thrown. |
| [AppConstants.java](AppConstants.md) | file | Define application constants: default pagination parameters, entity names, and permission prompts. |


