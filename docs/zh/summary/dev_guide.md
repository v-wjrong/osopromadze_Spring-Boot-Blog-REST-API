[回到首页](../README.md)

## 项目概览
### 项目基本信息
- **名称:** BlogAPI
- **GroupId (Maven):** com.sopromadze
- **ArtifactId (Maven):** blogapi
- **Version:** 0.0.1-SNAPSHOT
- **主要编程语言:** Java

## 先决条件
- **JDK 版本:** 1.8 (通过 Maven 的 `<java.version>` 属性明确指定)
- **构建工具版本:** Maven (通过 `pom.xml` 文件结构和 `project` 根标签确认)
- **网络连接中间件依赖:**
  - MySQL 数据库: `mysql-connector-java` (版本由 Spring Boot 2.1.8.RELEASE 父 POM 管理)
  - Spring Security OAuth2: `spring-security-oauth2` (版本范围 ≥2.3.5)
  - JSON Web Token 库: 
    - `jjwt` (版本 0.9.1)
    - `spring-security-jwt` (版本 1.0.9.RELEASE)

## 构建指南
### Maven 构建
- 构建命令:
    - 清理构建: `mvn clean`
    - 编译项目: `mvn compile`
    - 打包项目: `mvn package`
    - 安装到本地仓库: `mvn install`
    - 部署项目: `mvn deploy`
- 构建流程: 
    - Maven 的构建流程主要包括以下阶段：
        1. **清理 (clean)**: 删除之前构建生成的文件
        2. **编译 (compile)**: 编译项目源代码
        3. **测试 (test)**: 运行单元测试
        4. **打包 (package)**: 将编译后的代码打包成可分发的格式（如 JAR、WAR）
        5. **验证 (verify)**: 运行任何检查以验证包是否有效
        6. **安装 (install)**: 将包安装到本地仓库
        7. **部署 (deploy)**: 将包复制到远程仓库
- 打包目录: 
    - 打包后的 JAR 文件默认位于 `target/` 目录下
    - 主程序入口由 `spring-boot-maven-plugin` 配置为 `com.sopromadze.blogapi.BlogApiApplication`
    - 生成的 JAR 文件是一个可执行的 Spring Boot JAR，包含嵌入式 Tomcat 服务器

## 依赖管理
### 主要依赖
- **Spring Boot 核心**: 
  - `org.springframework.boot:spring-boot-starter` (继承自父POM 2.1.8.RELEASE)
  - `org.springframework.boot:spring-boot-starter-web` (Web支持)
  - `org.springframework.boot:spring-boot-starter-data-jpa` (JPA支持)
  - `org.springframework.boot:spring-boot-starter-security` (安全支持)
  - `org.springframework.boot:spring-boot-starter-aop` (AOP支持)
  - `org.springframework.boot:spring-boot-devtools` (开发工具)

- **数据库**: 
  - `mysql:mysql-connector-java` (MySQL驱动，runtime scope)

- **工具类**: 
  - `org.projectlombok:lombok:1.18.12` (代码生成，provided scope)
  - `org.modelmapper:modelmapper:2.3.5` (对象映射)
  - `org.apache.commons:commons-lang3` (通用工具)

- **安全**: 
  - `org.springframework.security:spring-security-jwt:1.0.9.RELEASE`
  - `org.springframework.security.oauth:spring-security-oauth2:[2.3.5,)`
  - `io.jsonwebtoken:jjwt:0.9.1`

- **测试**: 
  - `org.springframework.boot:spring-boot-starter-test` (test scope)
  - `org.mockito:mockito-all:2.0.2-beta` (test scope)
  - `org.hamcrest:hamcrest-library` (test scope)

### 添加/修改依赖
- **Maven:** 在 `pom.xml` 文件的 `<dependencies>` 标签中添加或修改 `<dependency>` 元素。例如：
  ```xml
  <dependency>
      <groupId>com.example</groupId>
      <artifactId>new-dependency</artifactId>
      <version>1.0.0</version>
  </dependency>
  ```

### 依赖版本管理
- **Maven (`<dependencyManagement>`):** 
  该POM通过继承`spring-boot-starter-parent`统一管理大部分Spring Boot依赖版本。显式指定的版本（如Lombok 1.18.12）会覆盖父POM定义。版本范围语法（如`[2.3.5,)`）允许自动接收兼容更新。



## 工程结构

```text
Spring-Boot-Blog-REST-API/
├── .github/                  # GitHub配置目录
│   ├── ISSUE_TEMPLATE/       # Issue模板
│   │   ├── bug_report.md     # Bug报告模板
│   │   └── feature_request.md # 功能请求模板
│   ├── workflows/            # GitHub Actions工作流
│   │   ├── build.yml         # 构建工作流
│   │   └── greetings.yml      # 问候工作流（推测）
│   ├── FUNDING.yml           # 项目资助信息
│   └── pull_request_template.md # PR模板
├── .git/                     # Git版本控制目录（标准）
├── docs/                     # 项目文档
│   ├── CONTRIBUTING.md       # 贡献指南
│   └── CODE_OF_CONDUCT.md    # 行为准则
├── src/                      # 源代码目录
│   ├── main/                 # 主代码
│   │   ├── java/             # Java源代码
│   │   │   └── com/sopromadze/blogapi/
│   │   │       ├── config/   # Spring配置类
│   │   │       ├── controller/ # REST控制器层
│   │   │       ├── exception/ # 异常处理
│   │   │       ├── model/    # 数据模型
│   │   │       │   ├── audit/ # 审计相关模型
│   │   │       │   ├── role/  # 角色模型
│   │   │       │   └── user/  # 用户模型
│   │   │       ├── payload/  # DTO数据传输对象
│   │   │       ├── repository/ # JPA数据仓库
│   │   │       ├── security/ # 安全相关
│   │   │       ├── service/  # 业务逻辑层
│   │   │       │   └── impl/ # 服务实现类
│   │   │       └── utils/    # 工具类
│   │   └── resources/        # 资源文件
│   │       ├── application.yml # 主配置文件
│   │       └── blogapi.sql   # 数据库脚本
│   └── test/                 # 测试代码（结构同main）
├── data/                     # 本地数据存储（推测）
├── Dockerfile                # Docker构建文件
├── docker-compose.yml        # Docker编排配置
├── LICENSE                   # 许可证文件
├── mvnw                      # Maven包装器脚本
├── mvnw.cmd                  # Maven包装器脚本（Windows）
├── pom.xml                   # Maven项目配置
├── README.md                 # 项目说明
├── SECURITY.md               # 安全策略
└── sonar-project.properties  # SonarQube配置
```

命名规约：采用标准Java包命名（com.sopromadze.blogapi）和kebab-case工程名（Spring-Boot-Blog-REST-API），配置文件使用.yml扩展名。

分层结构：典型Spring Boot分层架构，包含controller-service-repository三层模型，独立security模块处理认证，payload目录实现DTO模式，exception全局异常处理。

扩展设计：通过config目录实现可插拔配置，docker相关文件支持容器化部署，.github目录实现CI/CD流程，audit模型实现自动审计追踪。