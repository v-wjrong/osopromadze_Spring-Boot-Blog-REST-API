# Basic Information

|      |      |
|------|------|
| Name | DateAudit |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/model/audit/DateAudit.java |
| Package Name | com.sopromadze.blogapi.model.audit |
| Dependencies | ['com.fasterxml.jackson.annotation.JsonIgnoreProperties', 'lombok.Data', 'org.springframework.data.annotation.CreatedDate', 'org.springframework.data.annotation.LastModifiedDate', 'org.springframework.data.jpa.domain.support.AuditingEntityListener', 'javax.persistence.Column', 'javax.persistence.EntityListeners', 'javax.persistence.MappedSuperclass', 'java.io.Serializable', 'java.time.Instant'] |
| Brief Description | The abstract class `DateAudit` is used for time auditing, containing a non-updatable creation time and an updatable modification time. These two fields are ignored during JSON serialization but allowed for deserialization. |

# Description

This is an abstract Java class named DateAudit, designed to implement entity auditing functionality. The class uses the @MappedSuperclass annotation to indicate it serves as a parent class for other entities. It contains two audit fields: createdAt, which records the creation time with the @CreatedDate annotation and is non-updatable; and updatedAt, which records the last modification time with the @LastModifiedDate annotation. The class implements the Serializable interface and defines a serialization ID. Auditing is enabled via @EntityListeners, and @JsonIgnoreProperties is used to exclude these two fields from JSON serialization (while still allowing deserialization).

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| DateAudit | class | The abstract class DateAudit is used for time auditing, containing creation and update time fields. It automatically manages these fields, prevents updates to the creation time, supports serialization, and ignores time fields in JSON while allowing their retrieval. |



## Class DateAudit

|      |      |
|------|------|
| Access Modifier | @MappedSuperclass;@Data;@EntityListeners(AuditingEntityListener.class);@JsonIgnoreProperties(;		value = { "createdAt", "updatedAt" },;		allowGetters = true;);public abstract |
| Type | class |
| Name | DateAudit |
| Description | The abstract class DateAudit is used for time auditing, containing creation and update time fields. It automatically manages these fields, prevents updates to the creation time, supports serialization, and ignores time fields in JSON while allowing their retrieval. |


### UML Class Diagram

```mermaid
classDiagram
    class DateAudit {
        <<Abstract>>
        -Instant createdAt
        -Instant updatedAt
        +Serializable serialVersionUID
    }
    class AuditingEntityListener {
        <<Interface>>
    }
    DateAudit --|> Serializable : implements
    DateAudit ..|> AuditingEntityListener : monitored by
    class JsonIgnoreProperties {
        <<Annotation>>
    }
    DateAudit .. JsonIgnoreProperties : annotated
    class MappedSuperclass {
        <<Annotation>>
    }
    DateAudit .. MappedSuperclass : annotated
    class CreatedDate {
        <<Annotation>>
    }
    DateAudit .. CreatedDate : annotated
    class LastModifiedDate {
        <<Annotation>>
    }
    DateAudit .. LastModifiedDate : annotated
    class EntityListeners {
        <<Annotation>>
    }
    DateAudit .. EntityListeners : annotated
```

Class diagram description:
DateAudit is an abstract base class designed for automatic auditing of entity creation and modification timestamps. Marked with @MappedSuperclass for JPA entity inheritance, it utilizes @EntityListeners to bind AuditingEntityListener for automatic field population. The class contains two Instant-type fields (createdAt and updatedAt) annotated with @CreatedDate and @LastModifiedDate respectively, while @JsonIgnoreProperties controls JSON serialization behavior. It implements the Serializable interface with a serialVersionUID field to ensure serialization compatibility.


### Internal Method Call Graph

```mermaid
graph TD
    A["Abstract Class DateAudit"]
    B["Annotation: @MappedSuperclass"]
    C["Annotation: @Data"]
    D["Annotation: @EntityListeners(AuditingEntityListener.class)"]
    E["Annotation: @JsonIgnoreProperties"]
    F["Field: private static long serialVersionUID"]
    G["Field: @CreatedDate Instant createdAt"]
    H["Field: @LastModifiedDate Instant updatedAt"]
    I["Annotation Parameter: value='createdAt,updatedAt'"]
    J["Annotation Parameter: allowGetters=true"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    E --> I
    E --> J
    G -->|"@Column nullable=false, updatable=false"| G
    H -->|"@Column nullable=false"| H
```

This flowchart illustrates the core structure and annotation relationships of the DateAudit abstract class. The class is marked as a JPA entity superclass via @MappedSuperclass, utilizes @Data for automatic getter/setter generation, and implements auditing functionality through @EntityListeners. @JsonIgnoreProperties controls JSON serialization behavior, while two Instant-type fields respectively mark creation and update timestamps, with database constraints set via @Column. The overall design achieves audit tracking and serialization control for entity classes.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| serialVersionUID = 1L | long | Declare a private static final serial version UID initialized to 1L. |
| createdAt | Instant | Entity creation time field, non-nullable and non-updatable, of type Instant. |
| updatedAt | Instant | Entity class fields, use the `@LastModifiedDate` annotation to automatically update the modification time, `@Column` to set the non-null constraint for the database column, and the `Instant` type to record the update time. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|




