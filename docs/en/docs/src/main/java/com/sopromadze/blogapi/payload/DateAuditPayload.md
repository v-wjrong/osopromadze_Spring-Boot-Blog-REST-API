# Basic Information

|      |      |
|------|------|
| Name | DateAuditPayload |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/DateAuditPayload.java |
| Package Name | com.sopromadze.blogapi.payload |
| Dependencies | ['java.time.Instant'] |
| Brief Description | The abstract class DateAuditPayload includes fields for creation and update times along with their getter and setter methods. |

# Description

This is an abstract class named DateAuditPayload, designed to record time audit information. It contains two core attributes: createdAt represents the creation time, and updatedAt indicates the last update time. Both attributes are of the Instant type and are accessed and modified via getter and setter methods, respectively. The class provides basic time-tracking functionality and can be inherited by other classes to implement specific time audit requirements.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| DateAuditPayload | class | The abstract class DateAuditPayload includes creation time and update time attributes along with their getter and setter methods. |



## Class DateAuditPayload

|      |      |
|------|------|
| Access Modifier | public abstract |
| Type | class |
| Name | DateAuditPayload |
| Description | The abstract class DateAuditPayload includes creation time and update time attributes along with their getter and setter methods. |


### UML Class Diagram

```mermaid
classDiagram
    class DateAuditPayload {
        <<Abstract>>
        -Instant createdAt
        -Instant updatedAt
        +Instant getCreatedAt()
        +void setCreatedAt(Instant createdAt)
        +Instant getUpdatedAt()
        +void setUpdatedAt(Instant updatedAt)
    }
```

This code defines an abstract class `DateAuditPayload` for recording timestamp auditing information, containing two private attributes: creation time (`createdAt`) and update time (`updatedAt`), along with their corresponding getter and setter methods. The class is marked as abstract (`<<Abstract>>`), indicating that concrete functionality must be implemented by subclasses. It is suitable for scenarios requiring tracking of object creation and modification timestamps.


### Internal Method Call Graph

```mermaid
graph TD
    A["Abstract Class DateAuditPayload"]
    B["Property: Instant createdAt"]
    C["Property: Instant updatedAt"]
    D["Method: getCreatedAt()"]
    E["Method: setCreatedAt(Instant)"]
    F["Method: getUpdatedAt()"]
    G["Method: setUpdatedAt(Instant)"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
```

This code defines an abstract class `DateAuditPayload` containing two properties of type `Instant`: `createdAt` and `updatedAt`, representing creation time and update time respectively. The class provides four methods: `getCreatedAt()` and `getUpdatedAt()` for retrieving property values, and `setCreatedAt(Instant)` and `setUpdatedAt(Instant)` for setting property values. Being an abstract class, it cannot be instantiated directly and is primarily intended for inheritance by other classes.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| createdAt | Instant | Private member variable, of type Instant, representing the creation time. |
| updatedAt | Instant | The private variable updatedAt, of type Instant, represents the update timestamp. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getUpdatedAt | Instant | Methods to obtain the update time, returning the value of the updatedAt field as an Instant type. |
| getCreatedAt | Instant | Get the Instant object representing the creation time. |
| setCreatedAt | void | The method to set the creation time, with the parameter of type Instant, assigns the value to the member variable createdAt. |
| setUpdatedAt | void | This is a Java method used to set the updatedAt property of an object, with the parameter being an Instant-type updatedAt. The method assigns the passed value to the member variable of the object. |




