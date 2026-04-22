---
name: dianwangmeng-stack
description: 企业客服管理系统技术栈速查与最佳实践（Spring Boot 3 + Vue 3 + WebSocket）
origin: DWM
---

# 企业客服管理系统技术栈指南

快速参考项目架构、关键模式和常见陷阱。

## 何时使用

- 添加新功能前查阅架构模式
- 解决跨栈问题（CORS、WebSocket 握手）
- 新成员快速上手项目
- 调试技术栈特定问题

---

## 技术栈概览

### 前端
- **框架**: Vue 3 (Composition API with `<script setup>`)
- **UI 库**: Element Plus (自动导入)
- **状态管理**: Pinia (Composition API 模式)
- **路由**: Vue Router (权限守卫)
- **构建工具**: Vite
- **HTTP 客户端**: Axios (自动注入 JWT)

### 后端
- **框架**: Spring Boot 3.5.0 (Java 17)
- **ORM**: MyBatis-Plus
- **数据库**: MySQL (主库) + Redis (缓存) + Elasticsearch (搜索)
- **安全**: Spring Security + JWT (jjwt 0.12.6)
- **实时通信**: WebSocket
- **构建工具**: Maven

---

## 前端关键点

### 状态管理 (Pinia)

```javascript
// 定义 Store (Composition API 模式)
export const useUserStore = defineStore('user', () => {
  const token = ref(localStorage.getItem('token'))
  const permissions = ref([])
  
  function login(credentials) {
    // 登录逻辑
  }
  
  function hasPermission(code) {
    return permissions.value.includes(code)
  }
  
  return { token, permissions, login, hasPermission }
})

// 使用 Store
const userStore = useUserStore()
if (userStore.hasPermission('chat:send')) {
  // 允许发送消息
}
```

### API 调用

```javascript
// 统一通过 src/api/ 模块
import { getCustomers, createCustomer } from '@/api/customer'

// Axios 自动注入 JWT token
const customers = await getCustomers({ page: 1, size: 20 })
```

**关键配置** (`src/utils/request.js`):
- 请求拦截器: 自动添加 `Authorization: Bearer <token>`
- 响应拦截器: 401 自动跳转登录，统一错误处理

### 权限控制

```javascript
// 路由守卫 (src/router/index.js)
{
  path: '/customers',
  component: MyCustomers,
  meta: { permission: 'customers:view' }
}

// 组件内检查
<template>
  <el-button v-if="hasPermission('customers:edit')" @click="edit">
    编辑
  </el-button>
</template>

<script setup>
import { useUserStore } from '@/stores/user'
const userStore = useUserStore()
const hasPermission = (code) => userStore.hasPermission(code)
</script>
```

### WebSocket 客户端

```javascript
// src/utils/websocket.js
class WebSocketClient {
  connect(token) {
    this.ws = new WebSocket(`ws://localhost:8080/ws/chat?token=${token}`)
    this.ws.onmessage = (event) => {
      const message = JSON.parse(event.data)
      // 处理消息
    }
  }
  
  send(message) {
    this.ws.send(JSON.stringify(message))
  }
}
```

**自动重连**: 连接断开后 5 秒自动重连

---

## 后端关键点

### 三层架构

```
Controller (HTTP 请求/响应)
    ↓
Service (业务逻辑 + 事务)
    ↓
Mapper (数据访问 MyBatis-Plus)
```

**示例**:

```java
@RestController
@RequestMapping("/api/customers")
public class CustomerController {
  private final CustomerService customerService;
  
  // 构造器注入（推荐）
  public CustomerController(CustomerService customerService) {
    this.customerService = customerService;
  }
  
  @GetMapping
  public ResponseEntity<Page<CustomerDTO>> list(Pageable pageable) {
    return ResponseEntity.ok(customerService.list(pageable));
  }
}

@Service
public class CustomerService {
  private final CustomerMapper customerMapper;
  
  @Transactional
  public CustomerDTO create(CreateCustomerRequest request) {
    // 业务逻辑
  }
}

public interface CustomerMapper extends BaseMapper<Customer> {
  // MyBatis-Plus 自动实现 CRUD
}
```

### 安全过滤链

```
请求 → JwtAuthenticationFilter (验证 JWT)
     → Spring Security FilterChain (权限检查)
     → Controller
```

**JWT 验证** (`JwtAuthenticationFilter`):
1. 从 `Authorization` header 提取 token
2. 验证签名和过期时间
3. 加载用户权限到 `SecurityContext`

**权限注解**:
```java
@PreAuthorize("hasRole('ADMIN')")
@PreAuthorize("hasAuthority('customers:edit')")
```

### WebSocket 架构

```
客户端 → /ws/chat (握手)
       → WebSocketAuthInterceptor (JWT 验证)
       → ChatWebSocketHandler (消息路由)
       → Redis (客户-客服映射)
       → MySQL (消息持久化)
       → Elasticsearch (消息索引)
```

**消息流程**:
1. 客户端建立 WebSocket 连接（携带 JWT token）
2. `WebSocketAuthInterceptor` 验证 token
3. `ChatWebSocketHandler` 根据用户角色路由消息
4. 消息存储到 MySQL
5. 定时任务同步到 Elasticsearch

### 数据层

**MySQL** (结构化数据):
- 用户、客户、任务、聊天消息

**Redis** (缓存):
- 用户 session
- 快捷回复
- 客户-客服映射关系

**Elasticsearch** (全文搜索):
- 聊天消息搜索
- 客户信息搜索

---

## 常见陷阱

### 1. Element Plus 组件已自动导入

❌ **错误**:
```javascript
import { ElButton } from 'element-plus'
```

✅ **正确**:
```vue
<template>
  <el-button>按钮</el-button>
</template>
<!-- 无需手动 import -->
```

### 2. 后端 DTO 修改后需同步前端

❌ **错误**: 只修改后端 DTO，忘记更新前端

✅ **正确**: 
1. 修改后端 `CustomerDTO`
2. 运行 `/api-sync` 检查
3. 更新前端 API 类型定义

### 3. WebSocket 认证失败

**常见原因**:
- JWT token 格式错误（缺少 `Bearer` 前缀）
- Token 过期
- 握手时未传递 token

**排查**:
```bash
# 检查 WebSocket 握手请求
# 浏览器开发者工具 → Network → WS → Headers
```

### 4. Elasticsearch 索引未同步

**问题**: 聊天消息搜索不到

**原因**: `ChatMessageMigrationTask` 定时任务未运行

**解决**:
```java
// 检查定时任务配置
@Scheduled(cron = "0 */5 * * * ?") // 每 5 分钟
public void syncToElasticsearch() {
  // 同步逻辑
}
```

### 5. CORS 配置错误

**问题**: 前端请求被 CORS 阻止

**检查**:
```java
// backend/src/main/java/config/CorsConfig.java
@Bean
public CorsConfigurationSource corsConfigurationSource() {
  CorsConfiguration config = new CorsConfiguration();
  config.setAllowedOrigins(List.of("http://localhost:5173")); // Vite 默认端口
  config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE"));
  config.setAllowCredentials(true);
  return source;
}
```

---

## 快速排查清单

### 前端问题

- [ ] 检查 Axios 请求是否携带 JWT token
- [ ] 检查路由权限 `meta.permission` 是否正确
- [ ] 检查 Pinia store 状态是否正确初始化
- [ ] 检查 WebSocket 连接状态

### 后端问题

- [ ] 检查 Controller 是否添加 `@PreAuthorize`
- [ ] 检查 Service 是否使用 `@Transactional`
- [ ] 检查 MyBatis-Plus Mapper 查询是否正确
- [ ] 检查 Redis 连接是否正常
- [ ] 检查 Elasticsearch 索引是否存在

### 跨栈问题

- [ ] 检查 CORS 配置
- [ ] 检查 API 路径是否一致（前后端）
- [ ] 检查 DTO 字段名是否匹配
- [ ] 检查权限码是否一致

---

## 开发命令速查

### 前端

```bash
cd frontend
npm install              # 安装依赖
npm run dev              # 启动开发服务器 (http://localhost:5173)
npm run build            # 生产构建
npm run lint             # 代码检查
npm run test:unit        # 单元测试
```

### 后端

```bash
cd backend
mvn clean install        # 构建项目
mvn spring-boot:run      # 运行应用 (http://localhost:8080)
mvn test                 # 运行测试
mvn checkstyle:check     # 代码风格检查
```

---

## 相关 Skills

- `permission-system` - 权限系统详细指南
- `websocket-debug` - WebSocket 调试技巧
- `fullstack-testing` - 全栈测试策略
- `api-design-dwm` - API 设计规范

---

**记住**: 遇到问题先查本指南，90% 的常见问题都有解决方案。
