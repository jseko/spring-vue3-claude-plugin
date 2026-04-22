# CLAUDE.md

## 项目概述

企业客服管理系统 (dianwangmeng) - Spring Boot 3 + Vue 3 + WebSocket 全栈客服平台

## 技术栈

### 前端
- Vue 3 (Composition API) + Element Plus
- Pinia + Vue Router + Vite + Axios

### 后端
- Spring Boot 3 + Java 17
- MyBatis-Plus + MySQL + Redis + Elasticsearch
- Spring Security + JWT + WebSocket

---

## Agents

### 代码审查
- `java-reviewer` - Java/Spring Boot 代码审查
- `typescript-reviewer` - TypeScript/Vue 代码审查
- `code-reviewer` - 通用代码审查兜底

### 安全与规划
- `security-reviewer` - 安全审计（JWT、权限、敏感数据）
- `planner` - 复杂功能实施计划生成

---

## Skills

### 项目特定
- `dianwangmeng-stack` - 项目技术栈速查

### 后端开发
- `springboot-patterns` - Spring Boot 架构模式
- `springboot-security` - Spring Security + JWT 认证

### 前端开发
- `frontend-patterns` - Vue 3 组件模式（Composition API + Pinia）

### API 与安全
- `api-design` - RESTful API 设计规范
- `security-review` - 安全审查清单

---

## Rules

### 分层架构规范 (Spring Boot + MyBatis-Plus)
- `rules/java/controller-conventions.md` - Controller 层规范 (REST 映射/参数绑定/返回值)
- `rules/java/service-conventions.md` - Service 层规范 (接口与实现/事务管理)
- `rules/java/dto-conventions.md` - DTO 设计规范 (RequestDTO/ResponseDTO/参数校验)
- `rules/java/entity-conventions.md` - Entity 规范 (MyBatis-Plus 注解/ID 策略)
- `rules/java/global-exception-handler.md` - 全局异常处理 (@RestControllerAdvice)
- `rules/java/apiresponse-conventions.md` - 统一响应格式 (ApiResponse)

### Spring Boot 配置规范
- `rules/spring-boot/spring-boot-configuration.md` - 项目配置 (含 WebSocket/Redis/ES)
- `rules/spring-boot/rest-api-rules.md` - REST API 设计规范 (HTTP 语义化/状态码)

---

## MCP Servers

### context7
- **功能**: 提供最新的库和框架文档查询
- **用途**: 查询 Spring Boot 3、Vue 3、Element Plus、MyBatis-Plus 等最新文档
- **触发**: 当需要查询框架 API、配置、版本迁移时自动使用

配置文件位置：`mcp-servers.json`

---

## 使用方式

### 代码审查
```bash
# Java/Spring Boot 代码审查
/java-review

# Vue/TypeScript 代码审查
/typescript-review

# 通用代码审查
/code-review

# 安全审计
/security-review
```

### 生成计划
```bash
/plan "实现聊天消息实时推送"
# 调用 planner agent，生成详细实施计划
```

### 查询最新文档
```bash
# 直接询问即可，context7 MCP 会自动提供最新文档
"Spring Boot 3.5 如何配置 WebSocket？"
"Element Plus 的 ElTable 如何实现虚拟滚动？"
"Vue 3 Composition API 的 defineModel 怎么用？"
```

---

## Hooks

本插件包含自动化提示 hooks（配置文件：`hooks/hooks.json`）：

| Hook | 触发时机 | 提示内容 |
|------|----------|----------|
| `post-edit-controller` | 编辑 Controller 后 | 提醒同步前端 API |
| `post-edit-java` | 编辑 Java 文件后 | 提醒运行 `mvn compile` 验证 |
| `post-edit-vue` | 编辑 Vue 文件后 | 提醒运行 `npm run build` 验证 |

---

## 工作流

1. **开发新功能前** → 运行 `/plan` 生成实施计划
2. **修改后端代码** → 运行 `/java-review` 审查
3. **修改前端代码** → 运行 `/typescript-review` 审查
4. **涉及安全变更** → 运行 `/security-review` 审计
5. **提交前** → 运行 `/code-review` 最终检查

---

## 注意事项

- 本插件专注于**代码质量**和**安全审查**
- 已移除测试相关模块（项目暂无测试实践）
- 已简化 hooks 配置，移除不适用的测试/覆盖率检查
- 使用 context7 MCP 获取最新框架文档，避免过时信息
