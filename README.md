
# Spring-Boot-Blog-REST-API

## 概述  
该工程是一个基于Spring Boot构建的博客系统后端，核心定位为提供标准化内容管理服务的轻量级引擎，类似数字出版领域的"微型WordPress"。主要解决个人及中小型团队在内容创作、发布和权限管理方面的全流程需求，通过模块化设计实现快速部署。  

架构采用分层式单体设计，通过Spring Security实现认证授权，JPA处理数据持久化，形成Controller-Service-Repository三级调用链。核心资源包括JWT令牌体系、标准化DTO交互模型和自动化审计日志，例如通过JwtAuthenticationFilter实现无状态认证。技术栈聚合了Spring生态核心组件，类似用Lombok简化POJO开发，ModelMapper处理对象转换。  

## 什么是Spring-Boot-Blog-REST-API?  
该系统由用户认证、内容管理、权限控制三大模块构成，形成"认证网关→业务处理→数据落地"的协同流程。基于RESTful协议实现资源操作，例如通过JWT的HS256算法签发令牌，类似分布式Session方案。模块间通过标准化DTO交互，如PageDTO统一分页响应，AlbumRequest规范相册创建参数。  

技术实现上采用声明式开发范式，如PostRepository通过派生查询自动生成SQL，类似智能ORM代理。典型应用场景包括个人博客运营（如JWT登录后管理文章标签）、团队协作平台（ADMIN角色分配审阅权限）等。具体案例体现为：用户登录触发AuthController签发令牌，随后在PostController执行分页查询时，由JwtAuthenticationFilter验证权限层级，最终通过PageDTO返回结构化数据。

## 快速导航

### 💻 开发者

- [开发指南](docs/zh/summary/dev_guide.md) - 快速上手项目开发


- [模块说明](docs/zh/docs/_module.md) - 项目模块详细说明


### 🏗️ 架构师

- [系统架构](docs/zh/summary/system_architecture.md) - 系统架构


### ↔️ API 文档

- <a href='https://code2docs.ai/wiki/osopromadze/Spring-Boot-Blog-REST-API/29a2558f5dfe9d65cd4ac8f23184f27ce939d0aa/api-viewer.html' target='_blank'>API 文档</a> - API 文档

