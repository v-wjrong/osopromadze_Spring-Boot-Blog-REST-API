# Basic Information

|      |      |
|------|------|
| Name | InfoRequest |
| Language | .java |
| Code Path | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/InfoRequest.java |
| Package Name | com.sopromadze.blogapi.payload |
| Dependencies | ['lombok.Data', 'javax.validation.constraints.NotBlank'] |
| Brief Description | The InfoRequest class contains fields such as address, company information, and geographic coordinates, with non-null validation for some fields. |

# Description

This is a Java class named InfoRequest, which uses the @Data annotation to automatically generate getter/setter methods. The class contains multiple fields, among which the fields street, suite, city, and zipcode are annotated with @NotBlank, indicating that these fields cannot be empty. Other fields such as companyName, catchPhrase, bs, website, phone, lat, and lng are optional with no non-null constraints. These fields are primarily used to store data such as address information, company details, and geographic coordinates.

# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| InfoRequest | class | The InfoRequest class includes fields such as address, company, and contact information, with street, suite, city, and zipcode being mandatory. |



## Class InfoRequest

|      |      |
|------|------|
| Access Modifier | @Data;public |
| Type | class |
| Name | InfoRequest |
| Description | The InfoRequest class includes fields such as address, company, and contact information, with street, suite, city, and zipcode being mandatory. |


### UML Class Diagram

```mermaid
classDiagram
    class InfoRequest {
        -String street
        -String suite
        -String city
        -String zipcode
        -String companyName
        -String catchPhrase
        -String bs
        -String website
        -String phone
        -String lat
        -String lng
        +String getStreet()
        +void setStreet(String street)
        +String getSuite()
        +void setSuite(String suite)
        +String getCity()
        +void setCity(String city)
        +String getZipcode()
        +void setZipcode(String zipcode)
        +String getCompanyName()
        +void setCompanyName(String companyName)
        +String getCatchPhrase()
        +void setCatchPhrase(String catchPhrase)
        +String getBs()
        +void setBs(String bs)
        +String getWebsite()
        +void setWebsite(String website)
        +String getPhone()
        +void setPhone(String phone)
        +String getLat()
        +void setLat(String lat)
        +String getLng()
        +void setLng(String lng)
    }
```

This code defines a Java class named `InfoRequest`, which uses Lombok's `@Data` annotation to automatically generate getter, setter, and other methods. The class contains multiple fields for storing address information (such as street, city, etc.), company information (such as companyName, website, etc.), and geographic coordinates (lat, lng). The fields street, suite, city, and zipcode are annotated with `@NotBlank`, indicating that these fields cannot be empty. This class may be used to receive form data submitted by clients or API request parameters.


### Internal Method Call Graph

```mermaid
graph TD
    A["Class InfoRequest"]
    B["Attribute: @NotBlank String street"]
    C["Attribute: @NotBlank String suite"]
    D["Attribute: @NotBlank String city"]
    E["Attribute: @NotBlank String zipcode"]
    F["Attribute: String companyName"]
    G["Attribute: String catchPhrase"]
    H["Attribute: String bs"]
    I["Attribute: String website"]
    J["Attribute: String phone"]
    K["Attribute: String lat"]
    L["Attribute: String lng"]
    M["Lombok Annotation: @Data"]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    A --> J
    A --> K
    A --> L
    A -.-> M
```

This flowchart illustrates the structure of the InfoRequest class, comprising 12 attributes and 1 Lombok annotation. Among them, the street, suite, city, and zipcode fields are annotated with @NotBlank validation constraints, while the others are optional fields. The @Data annotation automatically generates getter/setter, toString(), and other methods. This is a typical DTO class used to encapsulate address, company, and other related information, suitable for data transfer scenarios.

### Field List

| Name  | Type  | Description |
|-------|-------|------|
| companyName | String | Declare a private string variable companyName to store the company name. |
| suite | String | Non-empty string field suite |
| bs | String | Declare a private string variable bs. |
| city | String | The code defines a non-empty string variable `city`, using the `@NotBlank` annotation to ensure its value is neither empty nor consists solely of spaces. |
| street | String | Non-empty string field, indicating street information. |
| zipcode | String | The field zipcode cannot be empty, validate it using the @NotBlank annotation. |
| website | String | Declare a private string variable website. |
| catchPhrase | String | Private string variable used to store slogans or mottos. |
| phone | String | Define a private string type variable phone. |
| lat | String | Declare a private string variable lat. |
| lng | String | Declare a private string variable lng. |

### Method List

| Name  | Type  | Description |
|-------|-------|------|




