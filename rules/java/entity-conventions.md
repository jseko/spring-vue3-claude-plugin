# Entity 规范（Entity Conventions）

实体类的设计标准，包括用于数据库交互的注解、ID生成策略和关系配置。

---

## 基本规范

### 类级别注解
- `@Data`：Lombok注解，自动生成getter/setter
- 可选`@TableName("表名")`：指定对应的数据库表名

### 字段级别注解

| 注解 | 用途 |
|------|------|
| `@TableId` | 标记主键字段 |
| `@TableField` | 标记普通字段，可指定列名 |
| `@TableLogic` | 标记逻辑删除字段 |

---

## ID生成策略

### MyBatis-Plus支持的主键策略

```java
@TableId(value = "ID", type = IdType.ASSIGN_ID)
private String id;
```

| 策略 | 说明 |
|------|------|
| `AUTO` | 数据库ID自增 |
| `NONE` | 无策略，需手动设置 |
| `INPUT` | 手动输入 |
| `ASSIGN_ID` | 分配ID（雪花算法） |
| `ASSIGN_UUID` | 分配UUID |

### 推荐做法
- 使用`ASSIGN_ID`（雪花算法）生成分布式唯一ID
- 或使用`ASSIGN_UUID`生成UUID
- 避免使用时间戳+UUID的拼接方式

---

## 字段映射规范

```java
@Data
@TableName("APP_BIZ_proactiveservicepoint")
public class ProactiveServicePoint {

    @TableId(value = "ID", type = IdType.ASSIGN_ID)
    private String id;

    @TableField("SESSION_ID")
    private String sessionId;

    @TableField("SERVICE_TYPE")
    private String serviceType;

    @TableField("INPUTDATE")
    private Date inputDate;

    @TableLogic
    @TableField("IS_DELETED")
    private Integer isDeleted;
}
```

---

## 注意事项

1. **字段命名**：Java使用驼峰命名，数据库使用下划线命名
2. **时间字段**：使用`Date`或`LocalDateTime`
3. **逻辑删除**：使用`@TableLogic`标记，避免物理删除
4. **注释完整**：每个字段添加中文注释说明业务含义
5. **避免敏感字段**：Entity中可包含数据库完整字段，但DTO中需脱敏
