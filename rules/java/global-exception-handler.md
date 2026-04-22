# GlobalExceptionHandler 规范（GlobalExceptionHandler Conventions）

全局异常处理类的结构规范，统一处理应用程序中的异常。

---

## 基本结构

```java
@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {

    // 各类异常处理方法...
}
```

---

## 异常处理方法

### 参数校验异常
```java
@ExceptionHandler(MethodArgumentNotValidException.class)
public ApiResponse<Void> handleValidationException(MethodArgumentNotValidException e) {
    String message = e.getBindingResult().getFieldErrors().stream()
            .map(error -> error.getField() + ": " + error.getDefaultMessage())
            .collect(Collectors.joining(", "));
    log.warn("参数校验失败：{}", message);
    return ApiResponse.error(400, message);
}
```

### 业务异常
```java
@ExceptionHandler(BusinessException.class)
public ApiResponse<Void> handleBusinessException(BusinessException e) {
    log.warn("业务异常：{}", e.getMessage());
    return ApiResponse.error(e.getCode(), e.getMessage());
}
```

### 非法参数异常
```java
@ExceptionHandler(IllegalArgumentException.class)
public ApiResponse<Void> handleIllegalArgumentException(IllegalArgumentException e) {
    log.warn("非法参数：{}", e.getMessage());
    return ApiResponse.error(400, e.getMessage());
}
```

### 系统异常
```java
@ExceptionHandler(Exception.class)
public ApiResponse<Void> handleException(Exception e) {
    log.error("系统异常：{}", e.getMessage(), e);
    return ApiResponse.error(500, "系统繁忙，请稍后重试");
}
```

---

## 自定义业务异常

```java
@Data
public class BusinessException extends RuntimeException {

    private final int code;

    public BusinessException(String message) {
        super(message);
        this.code = -1;
    }

    public BusinessException(int code, String message) {
        super(message);
        this.code = code;
    }

    public BusinessException(String message, Throwable cause) {
        super(message, cause);
        this.code = -1;
    }
}
```

---

## 完整示例

```java
@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ApiResponse<Void> handleValidationException(MethodArgumentNotValidException e) {
        String message = e.getBindingResult().getFieldErrors().stream()
                .map(error -> error.getField() + ": " + error.getDefaultMessage())
                .collect(Collectors.joining(", "));
        log.warn("参数校验失败：{}", message);
        return ApiResponse.error(400, message);
    }

    @ExceptionHandler(BusinessException.class)
    public ApiResponse<Void> handleBusinessException(BusinessException e) {
        log.warn("业务异常：{}", e.getMessage());
        return ApiResponse.error(e.getCode(), e.getMessage());
    }

    @ExceptionHandler(IllegalArgumentException.class)
    public ApiResponse<Void> handleIllegalArgumentException(IllegalArgumentException e) {
        log.warn("非法参数：{}", e.getMessage());
        return ApiResponse.error(400, e.getMessage());
    }

    @ExceptionHandler(Exception.class)
    public ApiResponse<Void> handleException(Exception e) {
        log.error("系统异常：{}", e.getMessage(), e);
        return ApiResponse.error(500, "系统繁忙，请稍后重试");
    }
}
```

---

## 注意事项

1. **异常日志**：记录异常日志但不要暴露给客户端
2. **安全考虑**：不要返回堆栈跟踪给客户端
3. **分类处理**：针对不同类型的异常提供不同的处理逻辑
4. **统一响应**：所有异常处理都返回`ApiResponse`格式
