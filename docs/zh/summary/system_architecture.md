# 系统架构

## 系统概览

本节概述了后端项目的核心功能、业务领域以及所采用的架构模式。

* **项目核心功能与业务领域：** 该项目是一个基于Spring Boot的博客REST API，主要功能包括博客文章的创建、管理、发布和用户认证。业务领域聚焦于内容管理系统（CMS），支持用户生成内容（UGC）和基本的社交功能（如评论和互动）。
* **架构模式：** 该项目采用**单体应用**架构模式。
* **架构模式支撑依据：**
    * `docker-compose.yml` 中仅定义了两个服务（`db`和`application`），且`application`服务是一个单一的应用容器。
    * `Dockerfile` 构建的是一个单一的JAR文件（`app.jar`），表明所有功能模块打包在一个可执行文件中。
    * 项目目录结构中未发现独立的服务目录（如 `services/` 或 `features/`），而是典型的Spring Boot单体应用结构。
    * 数据库配置（`application.yml`）显示所有数据访问集中在单一MySQL实例，未体现微服务特有的数据隔离策略。

## 核心组件与功能图谱

本节详细阐述了系统的主要组件及其职责，结合行业最佳实践补充了部分推断内容。

* **流量入口层 (Traffic Entry Layer)：**
    * **组件与职责：** 未明确配置独立的API网关或负载均衡器，推测流量直接通过Spring Boot内嵌的Tomcat服务器（默认端口8080）接收HTTP请求。职责包括请求路由、基础认证和CORS管理。
    * **实现考量：** 单体架构下，内嵌服务器足以处理流量；未来扩展时可引入Nginx作为反向代理和负载均衡器。
* **应用服务层 (Application Service Layer)：**
    * **服务清单与核心功能：**
        * **博客核心服务：** 提供博客文章的CRUD操作、分类管理和标签功能。技术基座为Spring Boot（Java 11），依赖Spring Data JPA和Hibernate实现数据持久化。
        * **用户认证服务：** 基于JWT（`jwtSecret`和`jwtExpirationInMs`配置）实现用户注册、登录和权限控制。技术栈包括Spring Security。
    * **内部结构洞察：** 典型的Spring Boot分层结构：
        * `api/`：REST控制器层，处理HTTP请求。
        * `domain/`：实体和业务逻辑层，包含JPA实体和领域服务。
        * `repository/`：数据访问层，通过Spring Data JPA接口与MySQL交互。
* **数据管理层 (Data Management Layer)：**
    * **数据存储组件识别与职责：**
        * **MySQL数据库：** 持久化存储博客文章、用户数据和评论。选型考量包括事务支持（ACID）和Spring生态的天然集成。
        * **潜在缓存需求：** 虽未显式配置，但高频访问的文章列表可引入Redis缓存以提升性能。

## 容器配置概览

本节列出了容器化服务的关键配置信息。

| 服务名称 (Service Name) | 容器镜像 (Container Image) | 暴露端口 (Exposed Ports) | 挂载卷 (Volumes) | 关键环境变量 (Key Env Vars) | 启动命令/入口点 (Startup Command/Entrypoint) |
| :---------------------- | :-------------------------- | :----------------------- | :--------------- | :-------------------------- | :------------------------------------------- |
| `blogapi-db`            | `mysql`                     | `3306:3306`              | `./data:/docker-entrypoint-initdb.d` | `MYSQL_DATABASE=blogapi`, `MYSQL_ROOT_PASSWORD=root` | MySQL默认启动命令 |
| `blogapi-application`   | 从`Dockerfile`构建          | `8080:8080`              | 无               | 通过`application.yml`注入（如数据库URL） | `java -jar /app.jar` |

## 服务间协作与数据流转

本节描述了系统内部的数据流动路径与交互模式。

* **核心通信路径：** 用户请求直接到达Spring Boot应用，由控制器层处理并调用领域服务，最终通过JPA与MySQL交互。无显式服务间调用，符合单体架构特征。
* **交互模式与协议：** 纯同步HTTP/REST交互，数据库访问通过JDBC。未发现消息队列或事件驱动设计。
* **共享与隔离：** 所有模块共享同一数据库实例，通过表级隔离（如`posts`、`users`表）。

## 整体架构概览图 (Mermaid 语法)

```mermaid
graph TD
    A[用户] -- HTTP --> B[Spring Boot应用 (Tomcat:8080)]
    subgraph 单体应用
        B --> C[博客控制器]
        B --> D[认证控制器]
        C --> E[领域服务]
        D --> E
        E --> F[JPA/Hibernate]
    end
    F -- JDBC --> G[MySQL]
```

## 架构师核心洞察与未来展望

本节分析了架构的关键考量点和未来演进方向。

* **弹性与扩展性策略：** 当前架构适合中小规模负载，可通过垂直扩展（提升容器资源）应对增长。如需水平扩展，需解耦模块为独立服务并引入分布式缓存。
* **高可用性与韧性设计：** 建议为MySQL配置主从复制，并部署多实例应用容器（通过`docker-compose scale`）。
* **安全防御体系：** 当前使用JWT和数据库密码明文（需改进为Secret管理）。建议添加HTTPS和定期密钥轮换。
* **运维可观测性与自动化：** GitHub Actions已实现基础CI，可补充Prometheus监控和ELK日志聚合。
* **性能优化潜力：** 引入Redis缓存高频查询（如热门文章列表），优化JPA查询（N+1问题）。
* **技术栈合理性评估：** Spring Boot+MySQL组合成熟且团队友好，适合快速迭代。
* **未来演进路径：** 若需支持多租户或复杂交互，可逐步拆分为微服务（如独立评论服务），并引入Spring Cloud和Kafka。



