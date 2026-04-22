# Controller 规范（Controller Conventions）

RestController类的相关标准，包括API路由映射、HTTP方法注解、依赖注入以及异常处理规范。

---

## 类级别规范

### 必需注解
- `@RestController`：标记为REST控制器
- `@RequestMapping`：指定类级别的API路由前缀

```java
@RestController
@RequestMapping("/api/proactiveServicePoint")
@Slf4j
public class ProactiveServicePointController {
    // ...
}
```

---

## 方法级别规范

### HTTP方法注解

| 操作 | 注解 | 示例 |
|------|------|------|
| 创建 | `@PostMapping` | `@PostMapping("/save")` |
| 查询 | `@GetMapping` | `@GetMapping("/list")` |
| 更新 | `@PutMapping` | `@PutMapping("/update")` |
| 删除 | `@DeleteMapping` | `@DeleteMapping("/delete/{id}")` |

### 参数绑定

| 注解 | 用途 |
|------|------|
| `@PathVariable` | URL路径参数 |
| `@RequestParam` | URL查询参数 |
| `@RequestBody` | 请求体（JSON） |
| `@Valid` | 参数校验 |

### 方法示例
```java
@PostMapping("/save")
public ApiResponse<Boolean> saveProactiveServicePoint(
        @RequestBody @Valid ProactiveServicePointRequestDTO requestDTO) {
    boolean result = proactiveServicePointService.saveProactiveServicePoint(requestDTO);
    return ApiResponse.success(result);
}
```

---

## 依赖注入规范

### 推荐：构造器注入
```java
private final ProactiveServicePointService proactiveServicePointService;

public ProactiveServicePointController(ProactiveServicePointService proactiveServicePointService) {
    this.proactiveServicePointService = proactiveServicePointService;
}
```

### 可选：字段注入
```java
@Autowired
private ProactiveServicePointService proactiveServicePointService;
```

---

## 返回值规范

### 统一响应格式
方法返回值必须是泛型类型为`ApiResponse`的对象：

```java
@PostMapping("/save")
public ApiResponse<Boolean> saveProactiveServicePoint(...) {
    // ...
}
```

### 或包装为ResponseEntity
```java
@PostMapping("/save")
public ResponseEntity<ApiResponse<Boolean>> saveProactiveServicePoint(...) {
    // ...
}
```

---

## 异常处理规范

### 方式1：使用全局异常处理器（推荐）
Controller不处理异常，统一交给`GlobalExceptionHandler`：
```java
@PostMapping("/save")
public ApiResponse<Boolean> saveProactiveServicePoint(
        @RequestBody @Valid ProactiveServicePointRequestDTO requestDTO) {
    boolean result = proactiveServicePointService.saveProactiveServicePoint(requestDTO);
    return ApiResponse.success(result);
}
```

### 方式2：方法内try-catch（不推荐）
如需在方法内处理，必须通过自定义全局异常处理器处理异常：
```java
@PostMapping("/save")
public ApiResponse<Boolean> saveProactiveServicePoint(
        @RequestBody @Valid ProactiveServicePointRequestDTO requestDTO) {
    try {
        boolean result = proactiveServicePointService.saveProactiveServicePoint(requestDTO);
        return ApiResponse.success(result);
    } catch (Exception e) {
        // 通过GlobalExceptionHandler处理
        throw new BusinessException("保存失败", e);
    }
}
```

---

## 禁止事项

1. **禁止在Controller中编写业务逻辑**
   - 业务逻辑应放在Service层
   - Controller仅负责请求转发和响应封装

2. **禁止直接操作数据库**
   - 不要直接调用Mapper
   - 通过Service层访问数据

3. **禁止使用Map作为入参/出参**
   - 使用定义好的DTO类
   - 保证接口契约清晰

---

## 完整示例

```java
@RestController
@RequestMapping("/api/proactiveServicePoint")
@Slf4j
public class ProactiveServicePointController {

    private final ProactiveServicePointService proactiveServicePointService;

    public ProactiveServicePointController(ProactiveServicePointService proactiveServicePointService) {
        this.proactiveServicePointService = proactiveServicePointService;
    }

    /**
     * 保存主动服务客户触点数据
     * @param requestDTO 请求参数
     * @return 保存结果
     */
    @PostMapping("/save")
    public ApiResponse<Boolean> saveProactiveServicePoint(
            @RequestBody @Valid ProactiveServicePointRequestDTO requestDTO) {
        boolean result = proactiveServicePointService.saveProactiveServicePoint(requestDTO);
        return ApiResponse.success(result);
    }
}
```
