# 基础信息

|      |      |
|------|------|
| 名称 | InfoRequest |
| 编码语言 | .java |
| 代码路径 | Spring-Boot-Blog-REST-API/src/main/java/com/sopromadze/blogapi/payload/InfoRequest.java |
| 包名 | com.sopromadze.blogapi.payload |
| 依赖项 | ['lombok.Data', 'javax.validation.constraints.NotBlank'] |
| 概述说明 | InfoRequest类包含地址、公司信息和地理坐标等字段，部分字段有非空校验。 |

# 说明

这是一个名为InfoRequest的Java类，使用@Data注解自动生成getter/setter等方法。类中包含多个字段，其中street、suite、city和zipcode四个字段标注了@NotBlank注解，表示这些字段不能为空。其他字段如companyName、catchPhrase、bs、website、phone、lat和lng都是可选字段，没有非空限制。这些字段主要用于存储地址信息、公司信息和地理坐标等数据。

# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| InfoRequest | class | InfoRequest类包含地址、公司、联系信息等字段，其中street、suite、city、zipcode为必填项。 |



## 类 InfoRequest

|      |      |
|------|------|
| 访问范围 | @Data;public |
| 类型 | class |
| 名称 | InfoRequest |
| 说明 | InfoRequest类包含地址、公司、联系信息等字段，其中street、suite、city、zipcode为必填项。 |


### UML类图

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

这段代码定义了一个名为`InfoRequest`的Java类，使用了Lombok的`@Data`注解自动生成getter、setter等方法。该类包含多个字段，用于存储地址信息（如street、city等）、公司信息（如companyName、website等）以及地理坐标（lat、lng）。其中street、suite、city和zipcode字段有`@NotBlank`注解，表示这些字段不能为空。这个类可能用于接收客户端提交的表单数据或API请求参数。


### 内部方法调用关系图

```mermaid
graph TD
    A["类InfoRequest"]
    B["属性: @NotBlank String street"]
    C["属性: @NotBlank String suite"]
    D["属性: @NotBlank String city"]
    E["属性: @NotBlank String zipcode"]
    F["属性: String companyName"]
    G["属性: String catchPhrase"]
    H["属性: String bs"]
    I["属性: String website"]
    J["属性: String phone"]
    K["属性: String lat"]
    L["属性: String lng"]
    M["Lombok注解: @Data"]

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

该流程图展示了InfoRequest类的结构，包含12个属性和1个Lombok注解。其中street、suite、city、zipcode四个字段有@NotBlank验证约束，其余为可选字段。@Data注解自动生成getter/setter、toString等方法。这是一个典型的DTO类，用于封装地址、公司等关联信息，适用于数据传递场景。

### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| companyName | String | 声明一个私有字符串变量companyName，用于存储公司名称。 |
| suite | String | 非空字符串字段suite |
| bs | String | 声明一个私有字符串变量bs。 |
| city | String | 代码定义了一个非空字符串变量city，使用@NotBlank注解确保其值不为空或仅含空格。 |
| street | String | 非空字符串字段，表示街道信息。 |
| zipcode | String | 字段zipcode不能为空，使用@NotBlank注解校验。 |
| website | String | 声明一个私有字符串变量website。 |
| catchPhrase | String | 私有字符串变量，用于存储标语或口号。 |
| phone | String | 定义私有字符串类型变量phone。 |
| lat | String | 声明一个私有字符串变量lat。 |
| lng | String | 声明一个私有字符串变量lng。 |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|




