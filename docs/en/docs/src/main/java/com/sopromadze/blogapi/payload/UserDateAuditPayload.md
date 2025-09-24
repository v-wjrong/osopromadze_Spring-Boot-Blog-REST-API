# Basic Information

|      |      |
|------|------|
| Name | UserDateAuditPayload |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/UserDateAuditPayload.java |
| Package Name | com.sopromadze.blogapi.payload |
| Dependencies | ['lombok.Data', 'lombok.EqualsAndHashCode'] |
| Brief Description | The abstract class `UserDateAuditPayload` extends `DateAuditPayload` and includes creator and updater fields, using Lombok annotations to automatically generate `equals`, `hashCode`, and getter/setter methods. |

# Description

The content describes an abstract Java class named `UserDateAuditPayload`, which extends the `DateAuditPayload` class. This class uses the Lombok annotation `@Data` to automatically generate getter, setter, and other methods, and ensures the inclusion of parent class attributes when generating `equals` and `hashCode` methods through `@EqualsAndHashCode(callSuper = true)`. The class contains two `Long` type attributes: `createdBy` and `updatedBy`, which are used to record the identifiers of the creator and updater, respectively.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| UserDateAuditPayload | class | The abstract class `UserDateAuditPayload` extends `DateAuditPayload` and includes `createdBy` and `updatedBy` fields, utilizing Lombok annotations to automatically generate `equals`, `hashCode`, and data methods. |



## Class UserDateAuditPayload

|      |      |
|------|------|
| Access Modifier | @EqualsAndHashCode(callSuper = true);@Data;public abstract |
| Type | class |
| Name | UserDateAuditPayload |
| Description | The abstract class `UserDateAuditPayload` extends `DateAuditPayload` and includes `createdBy` and `updatedBy` fields, utilizing Lombok annotations to automatically generate `equals`, `hashCode`, and data methods. |


### UML Class Diagram

```mermaid
classDiagram
    class DateAuditPayload {
        <<Abstract>>
    }
    
    class UserDateAuditPayload {
        <<Abstract>>
        -Long createdBy
        -Long updatedBy
    }
    
    DateAuditPayload <|-- UserDateAuditPayload : Inheritance
```

This class diagram illustrates an inheritance relationship where the abstract class `UserDateAuditPayload` extends `DateAuditPayload`. `UserDateAuditPayload` adds two private attributes: `createdBy` and `updatedBy`, which record the user IDs responsible for creation and update operations. Due to the use of Lombok's `@Data` and `@EqualsAndHashCode` annotations, this class automatically generates getter/setter, equals, and hashCode methods. With the `callSuper=true` configuration, these methods take into account the fields of the parent class. This design is commonly used in audit trail scenarios, extending basic timestamp auditing functionality to include user operation information.


### Internal Method Call Graph

```mermaid
graph TD
    A["Abstract Class UserDateAuditPayload"]
    B["Inherits from: DateAuditPayload"]
    C["Property: Long createdBy"]
    D["Property: Long updatedBy"]
    E["Lombok Annotation: @EqualsAndHashCode(callSuper=true)"]
    F["Lombok Annotation: @Data"]

    A -->|inherits| B
    A --> C
    A --> D
    A -.-> E
    A -.-> F
```

This flowchart illustrates the structure of the abstract class UserDateAuditPayload, which inherits from the base class DateAuditPayload. It contains two Long-type properties: createdBy and updatedBy, and utilizes Lombok's @Data annotation to automatically generate getter/setter methods, along with the @EqualsAndHashCode annotation to implement equality comparison including parent class fields. The class is designed to record the user IDs of entity creators and updaters, serving as a typical implementation for audit trail functionality.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| updatedBy | Long | The field updatedBy is of type long integer, recording the ID of the last updater. |
| createdBy | Long | Private long integer variable, recording the creator ID. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|




