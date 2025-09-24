[Go to Homepage](../README.md)

## Project Overview  
### Basic Project Information  
- **Name:** BlogAPI  
- **GroupId (Maven):** com.sopromadze  
- **ArtifactId (Maven):** blogapi  
- **Version:** 0.0.1-SNAPSHOT  
- **Primary Programming Language:** Java  

## Prerequisites  
- **JDK Version:** 1.8 (based on Maven's `<java.version>` property)  
- **Build Tool Version:** Maven (identified by `pom.xml` file structure and content)  
- **Network/Dependency Middleware:**  
  - MySQL: `mysql-connector-java` (version not explicitly specified, managed by Spring Boot parent POM)  
  - Spring Security OAuth2: `spring-security-oauth2` (version range `[2.3.5,)`)  
  - JSON Web Token: `jjwt` (version `0.9.1`)  

## Build Guide  
### Maven Build  
- Build Commands:  
    - Clean build: `mvn clean`  
    - Compile project: `mvn compile`  
    - Package project: `mvn package`  
    - Install to local repository: `mvn install`  
    - Deploy project: `mvn deploy`  
- Build Process:  
    - The Maven build process primarily includes the following phases:  
        1. **Clean (clean):** Deletes the `target` directory and generated build files.  
        2. **Compile (compile):** Compiles the project's source code.  
        3. **Test (test):** Runs unit tests.  
        4. **Package (package):** Packages the compiled code into a JAR or WAR file.  
        5. **Verify (verify):** Runs checks to validate the package.  
        6. **Install (install):** Installs the package into the local Maven repository.  
        7. **Deploy (deploy):** Copies the package to a remote repository.  
- Output Directory:  
    - The packaged file (e.g., JAR or WAR) is generated in the `target/` directory.  
    - For example, this project's packaged file is `blogapi-0.0.1-SNAPSHOT.jar`, located in the `target/` directory.  
    - If the `spring-boot-maven-plugin` is used, the packaged file will be an executable JAR containing all dependencies.  

## Dependency Management  
### Key Dependencies  
- **Spring Boot Starter:** Core Spring Boot dependency providing auto-configuration support (`org.springframework.boot:spring-boot-starter`)  
- **Database:**  
  - MySQL connector (`mysql:mysql-connector-java`, runtime scope)  
  - Spring Data JPA (`org.springframework.boot:spring-boot-starter-data-jpa`)  
- **Web Development:**  
  - Spring MVC (`org.springframework.boot:spring-boot-starter-web`)  
  - AOP support (`org.springframework.boot:spring-boot-starter-aop`)  
- **Security:**  
  - Spring Security (`org.springframework.boot:spring-boot-starter-security`)  
  - JWT support (`org.springframework.security:spring-security-jwt:1.0.9.RELEASE`)  
  - OAuth2 (`org.springframework.security.oauth:spring-security-oauth2:[2.3.5,)`)  
  - JJWT (`io.jsonwebtoken:jjwt:0.9.1`)  
- **Utility Libraries:**  
  - Lombok (`org.projectlombok:lombok:1.18.12`, provided scope)  
  - ModelMapper (`org.modelmapper:modelmapper:2.3.5`)  
  - Apache Commons Lang3 (`org.apache.commons:commons-lang3`)  
- **Testing:**  
  - Spring Boot Test (`org.springframework.boot:spring-boot-starter-test`, test scope)  
  - Mockito (`org.mockito:mockito-all:2.0.2-beta`, test scope)  
  - Spring Security Test (`org.springframework.security:spring-security-test`, test scope)  
  - Hamcrest (`org.hamcrest:hamcrest-library`, test scope)  
- **Development Tools:**  
  - Spring Boot DevTools (`org.springframework.boot:spring-boot-devtools`)  
  - JAXB API (`javax.xml.bind:jaxb-api`)  
  - Jackson JSR310 support (`com.fasterxml.jackson.datatype:jackson-datatype-jsr310`)  

### Adding/Modifying Dependencies  
- **Maven:** Add or modify `<dependency>` elements within the `<dependencies>` tag in the `pom.xml` file.  

### Dependency Version Management  
- **Maven (`<dependencyManagement>`):**  
  - Most Spring Boot-related dependency versions are managed by inheriting `spring-boot-starter-parent` (version 2.1.8.RELEASE).  
  - Explicitly specified versions override the parent POM's defaults (e.g., Lombok, Mockito).  
  - Version range syntax can be used for dynamic version control (e.g., `[2.3.5,)` for OAuth2 denotes a minimum version of 2.3.5).

## Project Structure

```text
Spring-Boot-Blog-REST-API/
├── .github/                  # GitHub Configuration Directory
│   ├── ISSUE_TEMPLATE/       # Issue Templates
│   │   ├── bug_report.md     # Bug Report Template
│   │   └── feature_request.md # Feature Request Template
│   ├── workflows/            # GitHub Actions Workflows
│   │   ├── build.yml         # Build Workflow
│   │   └── greetings.yml      # Greetings Workflow (presumed)
│   ├── FUNDING.yml           # Project Funding Information
│   └── pull_request_template.md # PR Template
├── .git/                     # Git Version Control Directory (Standard)
├── docs/                     # Project Documentation
│   ├── CONTRIBUTING.md       # Contribution Guidelines
│   └── CODE_OF_CONDUCT.md    # Code of Conduct
├── src/                      # Source Code Directory
│   ├── main/                 # Main Code
│   │   ├── java/             # Java Source Code
│   │   │   └── com/sopromadze/blogapi/
│   │   │       ├── config/   # Spring Configuration Classes
│   │   │       ├── controller/ # REST Controller Layer
│   │   │       ├── exception/ # Exception Handling
│   │   │       ├── model/    # Data Models
│   │   │       │   ├── audit/ # Audit-related Models
│   │   │       │   ├── role/  # Role Models
│   │   │       │   └── user/  # User Models
│   │   │       ├── payload/  # DTO (Data Transfer Objects)
│   │   │       ├── repository/ # JPA Repositories
│   │   │       ├── security/ # Security Components
│   │   │       ├── service/  # Business Logic Layer
│   │   │       │   └── impl/ # Service Implementation Classes
│   │   │       └── utils/    # Utility Classes
│   │   └── resources/        # Resource Files
│   │       ├── application.yml # Main Configuration File
│   │       └── blogapi.sql   # Database Script
│   └── test/                 # Test Code (Mirrors main Structure)
├── data/                     # Local Data Storage (presumed)
├── Dockerfile                # Docker Build File
├── docker-compose.yml        # Docker Compose Configuration
├── LICENSE                   # License File
├── mvnw                      # Maven Wrapper Script
├── mvnw.cmd                  # Maven Wrapper Script (Windows)
├── pom.xml                   # Maven Project Configuration
├── README.md                 # Project Description
├── SECURITY.md               # Security Policy
└── sonar-project.properties  # SonarQube Configuration
```

Naming Conventions: Standard Java package naming (com.sopromadze.blogapi) and kebab-case project name (Spring-Boot-Blog-REST-API), configuration files use .yml extension.

Layered Architecture: Typical Spring Boot layered structure with controller-service-repository three-tier model, dedicated security module for authentication, payload directory for DTO pattern, and global exception handling.

Extension Design: Pluggable configuration via config directory, Docker-related files for containerized deployment, .github directory for CI/CD pipelines, and audit models for automatic audit trails.