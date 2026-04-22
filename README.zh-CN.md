# Spring Vue3 Claude Code 插件

> **Spring Boot 3 + Vue 3 全栈开发专业 Claude Code 插件**

[![Version](https://img.shields.io/badge/version-1.0.0-blue)](https://github.com/your-org/spring-vue3-claude-plugin)
[![Claude](https://img.shields.io/badge/Claude-2.1.0+-green)](https://claude.ai/code)
[![License](https://img.shields.io/badge/license-MIT-orange)](LICENSE)

---

## 🎯 概述

本插件为 **Spring Boot 3 + Vue 3** 全栈应用开发提供全面支持，包括：

- 🏗️ **分层架构** - Controller/Service/DTO/Entity 规范
- 🔒 **安全认证** - Spring Security + JWT 认证模式
- 💾 **数据访问** - MyBatis-Plus ORM 规范
- 🎨 **前端框架** - Vue 3 Composition API + Element Plus 模式

---

## 💎 核心价值

### 🎓 **团队一致性**

- **标准化架构** - 全团队统一遵循 Controller/Service/DTO/Entity 分层架构
- **统一代码风格** - 一致的命名、格式化和结构规范
- **安全标准** - 内置 JWT、认证授权的安全模式

### 🚀 **开发效率**

- **自动化代码审查** - 智能代理在提交前捕获问题
- **即时 API 指导** - REST API 设计模式和最佳实践触手可及
- **智能提醒** - API 同步和构建验证的自动通知

### 📚 **知识获取**

- **最新文档** - Context7 MCP 提供实时的 Spring Boot 3.5、Vue 3 和 Element Plus 文档
- **安全清单** - 敏感数据处理的全面安全审查指南

---

## 🎯 适用场景

### **1. 新项目启动**

> **场景**: 启动新的 Spring Boot + Vue 3 系统

**没有插件的问题**:

- ❌ 团队成员间分层架构不一致
- ❌ DTO/Entity 设计模式不清晰
- ❌ 缺少全局异常处理

**使用插件后**:

- ✅ 从第一天起就建立标准的 Controller/Service/DTO/Entity 结构
- ✅ MyBatis-Plus Entity 规范和 ID 生成策略
- ✅ 统一响应格式的全局异常处理模式

```bash
# 生成项目结构
/plan "创建客服系统后端，使用 Spring Boot"
# → 生成符合规范的分层架构
```

---

### **2. API 开发**

> **场景**: 设计客户管理的 RESTful API

**没有插件的问题**:

- ❌ 接口命名和 HTTP 方法不一致
- ❌ 缺少请求/响应 DTO
- ❌ 没有统一的错误响应格式

**使用插件后**:

- ✅ 符合 REST 规范的 API 设计规则
- ✅ 带校验注解的 RequestDTO/ResponseDTO 模式
- ✅ 标准的 ApiResponse 包装格式

```bash
# 设计 API 接口
/api-design "客户 CRUD 操作"
# → 提供接口结构、DTO 和校验模式
```

---

### **3. 代码审查**

> **场景**: 审查新订单处理模块的 PR

**没有插件的问题**:

- ❌ 人工审查遗漏安全漏洞
- ❌ 审查者反馈不一致
- ❌ 架构验证耗时

**使用插件后**:

- ✅ 自动安全审计（SQL 注入、XSS、JWT 验证）
- ✅ 架构合规性检查（分层分离、事务边界）
- ✅ 每次审查标准一致

```bash
# 全面代码审查
/java-review
/security-review
# → 识别问题并提供修复建议
```


---

## 📦 包含内容

| 模块             | 数量 | 说明                                     |
| ---------------- | ---- | ---------------------------------------- |
| **Agents** | 5    | Java/TypeScript 代码审查、安全审计、规划 |
| **Skills** | 6    | Spring Boot、Vue 3、API 设计、安全模式   |
| **Rules**  | 8    | 分层架构、REST API、配置标准             |
| **Hooks**  | 3    | 自动提醒 API 同步和构建验证              |
| **MCP**    | 1    | Context7 最新框架文档查询                |

---

## 🚀 快速开始

### 通过插件管理器安装

```bash
# Claude Code CLI
/plugin install spring-vue3-claude-plugin

# 或从 GitHub 安装
plugin marketplace add https://github.com/your-org/spring-vue3-claude-plugin
```

### 手动安装

```bash
# 克隆插件
git clone https://github.com/your-org/spring-vue3-claude-plugin.git
cd spring-vue3-claude-plugin

# 复制到你的项目
cp -r . /path/to/your-project/.claude/
```

---

## 💡 使用方式

### 代码审查

```bash
# Java/Spring Boot 后端审查
/java-review

# Vue/TypeScript 前端审查
/typescript-review

# 安全审计
/security-review
```

### 规划与架构

```bash
# 生成实施计划
/plan "使用 WebSocket 实现实时聊天"

# API 设计指导
/api-design "客户管理接口设计"
```

### 文档查询

```bash
# 通过 Context7 MCP 自动获取最新文档
"Spring Boot 3.5 如何配置 WebSocket？"
"Element Plus ElTable 如何实现虚拟滚动？"
"Vue 3 的 defineModel 怎么用？"
```

---

## 📁 插件结构

```
spring-vue3-claude-plugin/
├── package.json                      # 插件元数据
├── .claude-plugin/
│   └── plugin.json                  # 插件配置
├── CLAUDE.md                        # 使用指南
├── README.md                        # 英文说明
├── README.zh-CN.md                  # 中文说明（本文件）
├── mcp-servers.json                 # MCP 服务器配置
│
├── agents/                          # 代码审查 agents
│   ├── java-reviewer.md
│   ├── typescript-reviewer.md
│   ├── code-reviewer.md
│   ├── security-reviewer.md
│   └── planner.md
│
├── skills/                          # 技术栈指南
│   ├── springboot-patterns/        # Spring Boot 架构
│   ├── springboot-security/        # 安全 + JWT
│   ├── frontend-patterns/          # Vue 3 模式
│   ├── api-design/                 # REST API 设计
│   └── security-review/            # 安全检查清单
│
├── rules/                           # 代码规范
│   ├── java/                        # 分层架构
│   │   ├── controller-conventions.md    # Controller 层规范
│   │   ├── service-conventions.md       # Service 层规范
│   │   ├── dto-conventions.md           # DTO 设计规范
│   │   ├── entity-conventions.md        # Entity 规范
│   │   ├── global-exception-handler.md  # 全局异常处理
│   │   └── apiresponse-conventions.md   # 统一响应格式
│   └── spring-boot/                 # 配置规范
│       ├── spring-boot-configuration.md # 项目配置
│       └── rest-api-rules.md            # REST API 规范
│
└── hooks/                           # 自动化
    └── hooks.json                   # 自动提醒
```

---

## 🛠️ 支持的技术栈

### 后端

| 组件            | 版本  |
| --------------- | ----- |
| Spring Boot     | 3.5.0 |
| Java            | 17    |
| MyBatis-Plus    | 最新  |
| Spring Security | 最新  |

### 前端

| 组件         | 版本 |
| ------------ | ---- |
| Vue          | 3.5+ |
| Element Plus | 最新 |
| Pinia        | 最新 |
| Vite         | 最新 |

---

## 📖 规范参考

### 分层架构

- **Controller 层** - REST 映射、参数绑定、响应格式
- **Service 层** - 接口与实现分离、事务管理
- **DTO** - RequestDTO/ResponseDTO、校验注解
- **Entity** - MyBatis-Plus 注解、ID 生成策略
- **全局异常处理** - @RestControllerAdvice 模式

### 配置规范

- Spring Boot 配置（WebSocket、Redis、Elasticsearch）
- REST API 设计（HTTP 语义、状态码）
- 安全配置（JWT、CORS、拦截器）

---

## 🔄 版本历史

| 版本  | 日期    | 变更     |
| ----- | ------- | -------- |
| 1.0.0 | 2025-04 | 首次发布 |

---

## 📄 开源协议

MIT License - 详见 [LICENSE](LICENSE)

---

## 🔗 相关链接

- [Spring Boot 官方文档](https://spring.io/projects/spring-boot)
- [Vue 3 官方文档](https://cn.vuejs.org)
- [Element Plus](https://element-plus.org/zh-CN)
- [Claude Code](https://claude.ai/code)

---

**维护者**: Spring Vue3 Plugin Team
