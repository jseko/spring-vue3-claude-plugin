# ApiResponse 规范（ApiResponse Conventions）

统一响应类的结构设计规范。

---

## 基本结构

```java
@Data
@NoArgsConstructor
@AllArgsConstructor
public class ApiResponse<T> {

    /**
     * 响应码：0-成功，其他-失败
     */
    private int result;

    /**
     * 响应消息
     */
    private String message;

    /**
     * 响应数据
     */
    private T data;
}
```

---

## 静态工厂方法

### 成功响应
```java
/**
 * 成功响应（无数据）
 */
public static <T> ApiResponse<T> success() {
    return new ApiResponse<>(0, "success", null);
}

/**
 * 成功响应（带数据）
 * @param data 响应数据
 */
public static <T> ApiResponse<T> success(T data) {
    return new ApiResponse<>(0, "success", data);
}

/**
 * 成功响应（自定义消息）
 * @param message 成功消息
 * @param data 响应数据
 */
public static <T> ApiResponse<T> success(String message, T data) {
    return new ApiResponse<>(0, message, data);
}
```

### 错误响应
```java
/**
 * 错误响应
 * @param message 错误消息
 */
public static <T> ApiResponse<T> error(String message) {
    return new ApiResponse<>(-1, message, null);
}

/**
 * 错误响应（带错误码）
 * @param result 错误码
 * @param message 错误消息
 */
public static <T> ApiResponse<T> error(int result, String message) {
    return new ApiResponse<>(result, message, null);
}

/**
 * 错误响应（带数据）
 * @param message 错误消息
 * @param data 错误数据
 */
public static <T> ApiResponse<T> error(String message, T data) {
    return new ApiResponse<>(-1, message, data);
}
```

---

## 使用示例

### Controller中使用
```java
@PostMapping("/save")
public ApiResponse<Boolean> saveProactiveServicePoint(...) {
    boolean result = service.saveProactiveServicePoint(requestDTO);
    return ApiResponse.success(result);
}
```

### 错误响应
```java
return ApiResponse.error("参数校验失败");
return ApiResponse.error(400, "请求参数错误");
```

---

## 响应码规范

| 响应码 | 含义 |
|--------|------|
| 0 | 成功 |
| -1 | 通用错误 |
| 400 | 请求参数错误 |
| 401 | 未授权 |
| 403 | 禁止访问 |
| 404 | 资源不存在 |
| 500 | 服务器内部错误 |

---

## 注意事项

1. **统一使用**：所有Controller方法都返回`ApiResponse`
2. **响应码约定**：与HTTP状态码区分，业务响应码放在body中
3. **泛型支持**：使用泛型支持不同类型的data字段
4. **不要暴露敏感信息**：message中不要包含堆栈跟踪等敏感信息
