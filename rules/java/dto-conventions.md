# DTO 规范（DTO Conventions）

数据传输对象（DTO）的设计与实现规范。

---

## 基本规范

### 分类定义
- **RequestDTO**：处理创建/更新请求
- **ResponseDTO**：处理查询响应

### 注解要求
- 使用`@Data`注解（Lombok）简化getter/setter
- 参数校验使用Validation API注解
- 命名采用驼峰命名法

---

## 参数校验规范

### 常用校验注解

| 注解 | 用途 |
|------|------|
| `@NotBlank` | 字符串非空且非空白 |
| `@NotNull` | 对象非空 |
| `@Size(min, max)` | 字符串/集合长度限制 |
| `@Pattern(regexp)` | 正则表达式匹配 |
| `@Min` / `@Max` | 数值范围限制 |
| `@Email` | 邮箱格式验证 |

### 规范构造函数
必须指定一个简洁的规范构造函数，以验证输入参数数据（如适当地验证非空、非空白等）。

---

## 示例代码

```java
@Data
public class ProactiveServicePointRequestDTO {

    @NotBlank(message = "会话ID不能为空")
    private String sessionId;

    @NotBlank(message = "服务类型不能为空")
    private String serviceType;

    private String sceneName;

    private String isAuthenticationFlag;

    private String authenticationCustomerName;

    @NotBlank(message = "登录手机号不能为空")
    private String loginPhone;

    // ... 其他字段
}
```

---

## 注意事项

1. **不要暴露敏感字段**：如密码、内部ID等
2. **结构清晰**：职责单一，避免臃肿
3. **使用包装类型**：如`Long`而不是`long`，便于判空
4. **注释完整**：复杂字段添加中文注释
