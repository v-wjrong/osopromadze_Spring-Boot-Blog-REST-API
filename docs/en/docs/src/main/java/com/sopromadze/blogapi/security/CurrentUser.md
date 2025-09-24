# Basic Information

|      |      |
|------|------|
| Name | CurrentUser |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/security/CurrentUser.java |
| Package Name | com.sopromadze.blogapi.security |
| Dependencies | ['org.springframework.security.core.annotation.AuthenticationPrincipal', 'java.lang.annotation.Documented', 'java.lang.annotation.ElementType', 'java.lang.annotation.Retention', 'java.lang.annotation.RetentionPolicy', 'java.lang.annotation.Target'] |
| Brief Description | The Java annotation `@CurrentUser` is used to mark method parameters or annotation types, retained at runtime, documentable, and inherits the functionality of `@AuthenticationPrincipal`. |

# Description

This is a Java annotation named CurrentUser, used to annotate method parameters or annotation types. It combines with Spring Security's @AuthenticationPrincipal annotation, is retained at runtime (RUNTIME policy), and will be included in JavaDoc documentation (@Documented). The primary purpose of this annotation is to facilitate obtaining information about the currently authenticated user.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| CurrentUser | annotation | Java annotation @CurrentUser, used to annotate method parameters or annotation types, retained at runtime, used in conjunction with @AuthenticationPrincipal. |



## Class CurrentUser

|      |      |
|------|------|
| Access Modifier | @Target({ ElementType.PARAMETER, ElementType.ANNOTATION_TYPE });@Retention(RetentionPolicy.RUNTIME);@Documented;@AuthenticationPrincipal;public |
| Type | annotation |
| Name | CurrentUser |
| Description | Java annotation @CurrentUser, used to annotate method parameters or annotation types, retained at runtime, used in conjunction with @AuthenticationPrincipal. |


### UML Class Diagram

```mermaid
classDiagram
    class CurrentUser {
        <<Interface>>
    }
    class AuthenticationPrincipal {
        <<Interface>>
    }
    class Target {
        <<Interface>>
    }
    class Retention {
        <<Interface>>
    }
    class Documented {
        <<Interface>>
    }

    CurrentUser --|> AuthenticationPrincipal : extends
    CurrentUser ..> Target : annotates
    CurrentUser ..> Retention : annotates
    CurrentUser ..> Documented : annotates
```

This code defines an annotation interface named `CurrentUser`, which inherits functionality through the `@AuthenticationPrincipal` meta-annotation and adds three meta-annotations (`@Target`, `@Retention`, and `@Documented`) to specify the annotation's usage scope (parameters and annotation types), retention policy (runtime), and documentation characteristics. The class diagram clearly illustrates the dependency and inheritance relationships between these annotations.


### Internal Method Call Graph

```mermaid
graph TD
    A["Meta-annotation Definition Process"]
    B["@Target: Specifies annotation targets as 'PARAMETER' and 'ANNOTATION_TYPE'"]
    C["@Retention: Sets retention policy to 'RUNTIME'"]
    D["@Documented: Marks annotation for inclusion in Javadoc"]
    E["@AuthenticationPrincipal: Inherits Spring Security annotation"]
    F["Final generation of '@CurrentUser' annotation"]

    A --> B
    A --> C
    A --> D
    A --> E
    B --> F
    C --> F
    D --> F
    E --> F
```

This flowchart illustrates the meta-annotation composition process for the custom `@CurrentUser` annotation in the Spring framework. By using `@Target` to define annotation scope, `@Retention` to ensure runtime visibility, `@Documented` to control documentation generation, and inheriting security features from `@AuthenticationPrincipal`, it ultimately synthesizes a custom annotation for retrieving current user identity. This design pattern is commonly used to simplify controller parameter injection and reduce repetitive security validation code.

### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|




