# Spring Vue3 Claude Code Plugin

> **Professional Claude Code plugin for Spring Boot 3 + Vue 3 full-stack development**

[![Version](https://img.shields.io/badge/version-1.0.0-blue)](https://github.com/your-org/spring-vue3-claude-plugin)
[![Claude](https://img.shields.io/badge/Claude-2.1.0+-green)](https://claude.ai/code)
[![License](https://img.shields.io/badge/license-MIT-orange)](LICENSE)

---

## 🎯 Overview

This plugin provides comprehensive development support for **Spring Boot 3 + Vue 3** full-stack applications, including:

- 🏗️ **Layered Architecture** - Controller/Service/DTO/Entity conventions
- 🔒 **Security** - Spring Security + JWT authentication patterns
- 🔌 **Real-time** - WebSocket configuration and best practices
- 🔍 **Search** - Elasticsearch integration patterns
- 💾 **Data** - MyBatis-Plus ORM conventions
- 🎨 **Frontend** - Vue 3 Composition API + Element Plus patterns

---

## 💎 Key Benefits

### 🎓 **Team Consistency**

- **Standardized Architecture** - Enforce Controller/Service/DTO/Entity layered architecture across all team members
- **Unified Code Style** - Consistent naming, formatting, and structure conventions
- **Security Standards** - Built-in security patterns for JWT, authentication, and authorization

### 🚀 **Development Efficiency**

- **Automated Code Review** - Catch issues before commit with intelligent agents
- **Instant API Guidance** - REST API design patterns and best practices at your fingertips
- **Smart Reminders** - Auto-notifications for API synchronization and build validation

### 📚 **Knowledge Access**

- **Latest Documentation** - Context7 MCP provides real-time access to Spring Boot 3.5, Vue 3, and Element Plus docs
- **Architecture Patterns** - Proven patterns for WebSocket, Redis, and Elasticsearch integration
- **Security Checklists** - Comprehensive security review guidelines for sensitive data handling

---

## 🎯 Use Cases

### **1. New Project Setup**

> **Scenario**: Starting a new Spring Boot + Vue 3 customer service system

**Problems Without Plugin**:

- ❌ Inconsistent layer architecture across team members
- ❌ Unclear DTO/Entity design patterns
- ❌ Missing global exception handling

**With Plugin**:

- ✅ Standardized Controller/Service/DTO/Entity structure from day one
- ✅ MyBatis-Plus entity conventions and ID generation strategies
- ✅ Global exception handler patterns with unified response format

```bash
# Generate project structure
/plan "Create customer service backend with Spring Boot"
# → Generates layered architecture with proper conventions
```

---

### **2. API Development**

> **Scenario**: Designing RESTful APIs for customer management

**Problems Without Plugin**:

- ❌ Inconsistent endpoint naming and HTTP methods
- ❌ Missing request/response DTOs
- ❌ No unified error response format

**With Plugin**:

- ✅ REST API design rules with proper HTTP semantics
- ✅ RequestDTO/ResponseDTO patterns with validation
- ✅ Standardized ApiResponse wrapper format

```bash
# Design API endpoints
/api-design "Customer CRUD operations"
# → Provides endpoint structure, DTOs, and validation patterns
```

---

### **3. Code Review**

> **Scenario**: Reviewing PR for new order processing module

**Problems Without Plugin**:

- ❌ Manual review misses security vulnerabilities
- ❌ Inconsistent feedback across reviewers
- ❌ Time-consuming architecture validation

**With Plugin**:

- ✅ Automated security audit (SQL injection, XSS, JWT validation)
- ✅ Architecture compliance checking (layer separation, transaction boundaries)
- ✅ Consistent review criteria every time

```bash
# Comprehensive code review
/java-review
/security-review
# → Identifies issues and provides fix suggestions
```

---

## 📦 What's Included

| Module           | Count | Description                                             |
| ---------------- | ----- | ------------------------------------------------------- |
| **Agents** | 5     | Java/TypeScript code review, security audit, planning   |
| **Skills** | 6     | Spring Boot, Vue 3, API design, security patterns       |
| **Rules**  | 8     | Layered architecture, REST API, configuration standards |
| **Hooks**  | 3     | Auto-reminders for API sync and build validation        |
| **MCP**    | 1     | Context7 for latest framework documentation             |

---

## 🚀 Quick Start

### Install via Plugin Manager

```bash
# Claude Code CLI
/plugin install spring-vue3-claude-plugin

# Or from GitHub
plugin marketplace add https://github.com/your-org/spring-vue3-claude-plugin
```

### Manual Installation

```bash
# Clone the plugin
git clone https://github.com/your-org/spring-vue3-claude-plugin.git
cd spring-vue3-claude-plugin

# Copy to your project
cp -r . /path/to/your-project/.claude/
```

---

## 💡 Usage

### Code Review

```bash
# Java/Spring Boot backend review
/java-review

# Vue/TypeScript frontend review
/typescript-review

# Security audit
/security-review
```

### Planning & Architecture

```bash
# Generate implementation plan
/plan "Implement real-time chat with WebSocket"

# API design guidance
/api-design "Customer management endpoints"
```

### Documentation Query

```bash
# Automatic latest docs via Context7 MCP
"How to configure WebSocket in Spring Boot 3.5?"
"Element Plus ElTable virtual scrolling?"
"Vue 3 defineModel usage?"
```

---

## 📁 Plugin Structure

```
spring-vue3-claude-plugin/
├── package.json                      # Plugin metadata
├── .claude-plugin/
│   └── plugin.json                  # Plugin configuration
├── CLAUDE.md                        # Usage guide
├── mcp-servers.json                 # MCP server config
│
├── agents/                          # Code review agents
│   ├── java-reviewer.md
│   ├── typescript-reviewer.md
│   ├── code-reviewer.md
│   ├── security-reviewer.md
│   └── planner.md
│
├── skills/                          # Tech stack guides
│   ├── springboot-patterns/        # Spring Boot architecture
│   ├── springboot-security/        # Security + JWT
│   ├── frontend-patterns/          # Vue 3 patterns
│   ├── api-design/                 # REST API design
│   └── security-review/            # Security checklist
│
├── rules/                           # Code standards
│   ├── java/                        # Layered architecture
│   │   ├── controller-conventions.md
│   │   ├── service-conventions.md
│   │   ├── dto-conventions.md
│   │   ├── entity-conventions.md
│   │   ├── global-exception-handler.md
│   │   └── apiresponse-conventions.md
│   └── spring-boot/                 # Configuration
│       ├── spring-boot-configuration.md
│       └── rest-api-rules.md
│
└── hooks/                           # Automation
    └── hooks.json                   # Auto-reminders
```

---

## 🛠️ Tech Stack Support

### Backend

| Component       | Version |
| --------------- | ------- |
| Spring Boot     | 3.5.0   |
| Java            | 17      |
| MyBatis-Plus    | Latest  |
| Spring Security | Latest  |

### Frontend

| Component    | Version |
| ------------ | ------- |
| Vue          | 3.5+    |
| Element Plus | Latest  |
| Pinia        | Latest  |
| Vite         | Latest  |

---

## 📖 Rules Reference

### Layered Architecture

- **Controller** - REST mapping, parameter binding, response format
- **Service** - Interface/implementation separation, transaction management
- **DTO** - RequestDTO/ResponseDTO, validation annotations
- **Entity** - MyBatis-Plus annotations, ID generation strategy
- **Global Exception Handler** - @RestControllerAdvice patterns

### Configuration

- Spring Boot configuration (WebSocket, Redis, Elasticsearch)
- REST API design (HTTP semantics, status codes)
- Security configuration (JWT, CORS, interceptors)

---

## 🔄 Version History

| Version | Date    | Changes         |
| ------- | ------- | --------------- |
| 1.0.0   | 2025-04 | Initial release |

---

## 📄 License

MIT License - see [LICENSE](LICENSE) for details.

---

## 🔗 Links

- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [Vue 3 Documentation](https://vuejs.org)
- [Element Plus](https://element-plus.org)
- [Claude Code](https://claude.ai/code)

---

**Maintained by**: Spring Vue3 Plugin Team
