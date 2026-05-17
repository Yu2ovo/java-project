# 云课堂微服务系统

<div align="center">

[![Java](https://img.shields.io/badge/Java-1.8-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.3.7-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-Hoxton.SR9-blue.svg)](https://spring.io/projects/spring-cloud)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

一个基于 Spring Cloud 微服务架构的在线教育平台，提供课程管理、在线学习、媒体处理、订单支付等完整功能。

[功能特性](#功能特性) • [技术架构](#技术架构) • [快速开始](#快速开始) • [系统架构](#系统架构) • [模块说明](#模块说明)

</div>

---

## 📋 项目简介

云课堂微服务系统是一个企业级在线教育平台，采用前后端分离架构，后端基于 Spring Cloud 微服务体系构建。系统涵盖了在线教育平台的核心业务场景，包括课程发布、视频点播、在线学习、订单支付、内容搜索等功能模块。

## ✨ 功能特性

### 核心功能
- **课程管理**：课程信息管理、课程分类、教学计划、课程发布与审核
- **内容管理**：富文本编辑、课程详情页静态化、课程预览
- **媒体处理**：视频上传、视频转码、分布式文件存储（MinIO）
- **在线学习**：视频播放、学习进度跟踪、课程评价
- **订单支付**：课程购买、订单管理、支付集成
- **搜索服务**：基于 Elasticsearch 的全文检索、课程搜索
- **用户认证**：OAuth2.0 统一认证、JWT Token、权限控制
- **系统管理**：数据字典、用户管理、角色权限

### 技术亮点
- 微服务架构设计，服务独立部署、弹性伸缩
- 分布式事务处理（消息队列 + 本地消息表）
- Redis 缓存优化，提升系统性能
- 分布式任务调度（XXL-Job）
- 服务熔断降级（Hystrix/Sentinel）
- API 网关统一鉴权与路由
- Docker 容器化部署支持

## 🏗️ 技术架构

### 后端技术栈

| 技术 | 版本 | 说明 |
|------|------|------|
| Spring Boot | 2.3.7.RELEASE | 基础框架 |
| Spring Cloud | Hoxton.SR9 | 微服务框架 |
| Spring Cloud Alibaba | 2.2.6.RELEASE | 微服务组件 |
| Nacos | 2.x | 服务注册与配置中心 |
| Spring Cloud Gateway | 2.x | API 网关 |
| Spring Security OAuth2 | 2.x | 认证授权 |
| MyBatis Plus | 3.4.1 | ORM 框架 |
| MySQL | 8.0 | 关系型数据库 |
| Redis | 6.x | 缓存中间件 |
| Elasticsearch | 7.12.1 | 搜索引擎 |
| RabbitMQ | 3.x | 消息队列 |
| MinIO | 8.4.3 | 分布式文件存储 |
| XXL-Job | 2.3.1 | 分布式任务调度 |
| Swagger | 1.9.0 | API 文档 |
| Lombok | 1.18.8 | 代码简化工具 |
| FastJSON | 1.2.83 | JSON 处理 |

### 前端技术栈
- Vue.js 3.x
- Element Plus
- Axios
- Vue Router
- Vuex

## 🎯 系统架构

### 微服务架构图

```
┌─────────────────────────────────────────────────────────────┐
│                         前端应用层                            │
│              (管理端 + 学习端 + 教师端)                        │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    API Gateway (网关层)                       │
│              统一鉴权、路由转发、限流熔断                       │
└─────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
        ▼                     ▼                     ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  内容服务     │    │  媒体服务     │    │  学习服务     │
│ (Content)    │    │  (Media)     │    │ (Learning)   │
└──────────────┘    └──────────────┘    └──────────────┘
        │                     │                     │
        ▼                     ▼                     ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  订单服务     │    │  搜索服务     │    │  认证服务     │
│  (Orders)    │    │  (Search)    │    │   (Auth)     │
└──────────────┘    └──────────────┘    └──────────────┘
        │                     │                     │
        └─────────────────────┼─────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
        ▼                     ▼                     ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│    Nacos     │    │   RabbitMQ   │    │     Redis    │
│ 注册/配置中心 │    │   消息队列    │    │     缓存      │
└──────────────┘    └──────────────┘    └──────────────┘
```

### 业务流程

**课程发布流程**
```
课程编辑 → 课程审核 → 媒体审核 → 课程发布 → 索引同步 → 页面静态化 → CDN分发
```

**学习流程**
```
用户登录 → 课程选择 → 订单支付 → 获取凭证 → 视频播放 → 学习记录
```

## 📦 模块说明

```
cloudclass-plus-project
├── cloudclass-plus-parent          # 父工程，统一依赖管理
├── cloudclass-plus-base             # 基础模块，公共类和工具
├── cloudclass-plus-gateway          # API 网关服务
├── cloudclass-plus-auth             # 认证授权服务
├── cloudclass-plus-checkcode        # 验证码服务
├── cloudclass-plus-content          # 内容管理服务
│   ├── cloudclass-plus-content-model    # 数据模型
│   ├── cloudclass-plus-content-service  # 业务逻辑
│   └── cloudclass-plus-content-api      # 接口层
├── cloudclass-plus-media            # 媒体管理服务
│   ├── cloudclass-plus-media-model
│   ├── cloudclass-plus-media-service
│   └── cloudclass-plus-media-api
├── cloudclass-plus-learning         # 学习中心服务
│   ├── cloudclass-plus-learning-model
│   ├── cloudclass-plus-learning-service
│   └── cloudclass-plus-learning-api
├── cloudclass-plus-orders           # 订单支付服务
│   ├── cloudclass-plus-orders-model
│   ├── cloudclass-plus-orders-service
│   └── cloudclass-plus-orders-api
├── cloudclass-plus-search           # 搜索服务
├── cloudclass-plus-system           # 系统管理服务
├── cloudclass-plus-message-sdk      # 消息 SDK
└── cloudclass-plus-generator        # 代码生成器
```

### 核心服务说明

| 服务名称 | 端口 | 说明 |
|---------|------|------|
| cloudclass-plus-gateway | 63010 | API 网关，统一入口 |
| cloudclass-plus-auth | 63070 | 认证服务，OAuth2.0 |
| cloudclass-plus-content-api | 63040 | 内容管理服务 |
| cloudclass-plus-media-api | 63050 | 媒体管理服务 |
| cloudclass-plus-learning-api | 63030 | 学习中心服务 |
| cloudclass-plus-orders-api | 63060 | 订单支付服务 |
| cloudclass-plus-search | 63080 | 搜索服务 |
| cloudclass-plus-system-api | 63110 | 系统管理服务 |

## 🚀 快速开始

### 环境要求

- JDK 1.8+
- Maven 3.6+
- MySQL 8.0+
- Redis 6.0+
- Nacos 2.0+
- RabbitMQ 3.8+
- Elasticsearch 7.12+
- MinIO 8.4+
- XXL-Job 2.3+

### 基础环境搭建

#### 1. 安装 Nacos
```bash
# 下载 Nacos
wget https://github.com/alibaba/nacos/releases/download/2.0.3/nacos-server-2.0.3.tar.gz

# 解压并启动
tar -zxvf nacos-server-2.0.3.tar.gz
cd nacos/bin
sh startup.sh -m standalone

# 访问控制台: http://localhost:8848/nacos
# 默认账号密码: nacos/nacos
```

#### 2. 安装 MySQL
```bash
# 创建数据库
CREATE DATABASE cloudclass_content DEFAULT CHARACTER SET utf8mb4;
CREATE DATABASE cloudclass_media DEFAULT CHARACTER SET utf8mb4;
CREATE DATABASE cloudclass_users DEFAULT CHARACTER SET utf8mb4;
CREATE DATABASE cloudclass_learning DEFAULT CHARACTER SET utf8mb4;
CREATE DATABASE cloudclass_orders DEFAULT CHARACTER SET utf8mb4;
CREATE DATABASE cloudclass_system DEFAULT CHARACTER SET utf8mb4;

# 导入 SQL 脚本（脚本文件需要根据实际项目提供）
```

#### 3. 安装 Redis
```bash
# 启动 Redis
redis-server

# 或使用 Docker
docker run -d --name redis -p 6379:6379 redis:6.2
```

#### 4. 安装 RabbitMQ
```bash
# 使用 Docker 安装
docker run -d --name rabbitmq \
  -p 5672:5672 -p 15672:15672 \
  rabbitmq:3.8-management

# 访问管理界面: http://localhost:15672
# 默认账号密码: guest/guest
```

#### 5. 安装 Elasticsearch
```bash
# 使用 Docker 安装
docker run -d --name elasticsearch \
  -p 9200:9200 -p 9300:9300 \
  -e "discovery.type=single-node" \
  elasticsearch:7.12.1
```

#### 6. 安装 MinIO
```bash
# 使用 Docker 安装
docker run -d --name minio \
  -p 9000:9000 -p 9001:9001 \
  -e "MINIO_ROOT_USER=admin" \
  -e "MINIO_ROOT_PASSWORD=admin123456" \
  minio/minio server /data --console-address ":9001"

# 访问控制台: http://localhost:9001
```

### 项目启动

#### 1. 克隆项目
```bash
git clone https://github.com/yourusername/cloud-classroom.git
cd cloud-classroom
```

#### 2. 修改配置
在 Nacos 配置中心添加各服务的配置文件，或修改各服务的 `bootstrap.yml` 配置文件：
- 数据库连接信息
- Redis 连接信息
- RabbitMQ 连接信息
- MinIO 连接信息
- Nacos 服务地址

#### 3. 编译打包
```bash
# 编译整个项目
mvn clean install -DskipTests

# 或编译单个模块
cd cloudclass-plus-content
mvn clean package -DskipTests
```

#### 4. 启动服务

**方式一：IDE 启动**
按以下顺序启动各服务的 Application 主类：
1. GatewayApplication (网关)
2. AuthApplication (认证)
3. ContentApiApplication (内容)
4. MediaApiApplication (媒体)
5. LearningApiApplication (学习)
6. OrdersApiApplication (订单)
7. SearchApplication (搜索)
8. SystemApiApplication (系统)

**方式二：命令行启动**
```bash
# 启动网关
cd cloudclass-plus-gateway
java -jar target/cloudclass-plus-gateway-0.0.1-SNAPSHOT.jar

# 启动其他服务...
```

**方式三：Docker 启动**
```bash
# 构建镜像
mvn clean package docker:build

# 启动容器
docker-compose up -d
```

#### 5. 验证服务
访问 Nacos 控制台查看服务注册情况：http://localhost:8848/nacos

访问 API 文档：http://localhost:63010/swagger-ui.html

## 📖 API 文档

启动服务后，可通过以下地址访问各服务的 Swagger API 文档：

- 网关聚合文档：http://localhost:63010/swagger-ui.html
- 内容服务：http://localhost:63040/swagger-ui.html
- 媒体服务：http://localhost:63050/swagger-ui.html
- 学习服务：http://localhost:63030/swagger-ui.html
- 订单服务：http://localhost:63060/swagger-ui.html

## 🔧 配置说明

### Nacos 配置中心

在 Nacos 中需要配置以下命名空间和配置文件：

**命名空间**
- dev402：开发环境
- test：测试环境
- prod：生产环境

**公共配置（cloudclass-plus-common）**
- `swagger-dev.yaml`：Swagger 配置
- `logging-dev.yaml`：日志配置
- `redis-dev.yaml`：Redis 配置
- `feign-dev.yaml`：Feign 配置

**服务配置（cloudclass-plus-project）**
- `content-api-dev.yaml`：内容服务配置
- `media-api-dev.yaml`：媒体服务配置
- `learning-api-dev.yaml`：学习服务配置
- `orders-api-dev.yaml`：订单服务配置

### 数据库配置示例

```yaml
spring:
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: jdbc:mysql://localhost:3306/cloudclass_content?serverTimezone=UTC&useUnicode=true&useSSL=false
    username: root
    password: your_password
```

### Redis 配置示例

```yaml
spring:
  redis:
    host: localhost
    port: 6379
    password: 
    database: 0
    timeout: 5000
    lettuce:
      pool:
        max-active: 8
        max-idle: 8
        min-idle: 0
```

## 🐳 Docker 部署

### 构建镜像

项目已集成 Docker Maven 插件，可直接构建镜像：

```bash
# 修改 pom.xml 中的镜像仓库地址
# <imageName>your-registry:5000/${project.artifactId}:${project.version}</imageName>

# 构建并推送镜像
mvn clean package docker:build docker:push
```

### Docker Compose 部署

```yaml
version: '3'
services:
  gateway:
    image: cloudclass-plus-gateway:0.0.1-SNAPSHOT
    ports:
      - "63010:63010"
    environment:
      - SPRING_PROFILES_ACTIVE=prod
      - NACOS_SERVER_ADDR=nacos:8848
    depends_on:
      - nacos
      
  content-api:
    image: cloudclass-plus-content-api:0.0.1-SNAPSHOT
    ports:
      - "63040:63040"
    environment:
      - SPRING_PROFILES_ACTIVE=prod
      - NACOS_SERVER_ADDR=nacos:8848
    depends_on:
      - nacos
      - mysql
      - redis
      
  # 其他服务配置...
```

## 📊 性能优化

### 缓存策略
- 课程信息缓存（Redis）
- 热点数据缓存
- 多级缓存架构（本地缓存 + Redis）

### 数据库优化
- 读写分离
- 分库分表
- 索引优化
- SQL 优化

### 服务优化
- 服务熔断降级
- 限流保护
- 异步处理
- 消息队列削峰

## 🔐 安全说明

- 使用 OAuth2.0 + JWT 实现统一认证
- 网关层统一鉴权
- 敏感信息加密存储
- SQL 注入防护
- XSS 攻击防护
- CSRF 防护

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request 来改进项目。

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 提交 Pull Request

## 📄 开源协议

本项目采用 [Apache License 2.0](LICENSE) 开源协议。

## 📮 联系方式

- 项目地址：https://github.com/yourusername/cloud-classroom
- 问题反馈：https://github.com/yourusername/cloud-classroom/issues

## 🙏 致谢

感谢所有为本项目做出贡献的开发者。

---

<div align="center">

**如果这个项目对你有帮助，请给一个 ⭐️ Star 支持一下！**

Made with ❤️ by Cloud Classroom Team

</div>
