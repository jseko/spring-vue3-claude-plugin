# Service 规范（Service Conventions）

服务类的结构和实现规范，强制使用接口、ServiceImpl类、用于数据传输的DTO以及事务管理。

---

## 基本结构

### 接口定义
```java
public interface ProactiveServicePointService extends IService<ProactiveServicePoint> {

    /**
     * 保存主动服务客户触点数据
     * @param requestDTO 请求DTO
     * @return 是否保存成功
     */
    boolean saveProactiveServicePoint(ProactiveServicePointRequestDTO requestDTO);
}
```

### 实现类
```java
@Service
@Slf4j
public class ProactiveServicePointServiceImpl
    extends ServiceImpl<ProactiveServicePointMapper, ProactiveServicePoint>
    implements ProactiveServicePointService {

    private final ProactiveServicePointMapper proactiveServicePointMapper;

    // 构造器注入
    public ProactiveServicePointServiceImpl(ProactiveServicePointMapper proactiveServicePointMapper) {
        this.proactiveServicePointMapper = proactiveServicePointMapper;
    }

    @Override
    @Transactional(rollbackFor = Exception.class)
    public boolean saveProactiveServicePoint(ProactiveServicePointRequestDTO requestDTO) {
        // 业务逻辑实现
    }
}
```

---

## 依赖注入规范

### 推荐：构造器注入
```java
private final ProactiveServicePointMapper proactiveServicePointMapper;

public ProactiveServicePointServiceImpl(ProactiveServicePointMapper proactiveServicePointMapper) {
    this.proactiveServicePointMapper = proactiveServicePointMapper;
}
```

### 可选：字段注入
```java
@Autowired
private ProactiveServicePointMapper proactiveServicePointMapper;
```

---

## 事务管理

### 基本使用
```java
@Transactional(rollbackFor = Exception.class)
public boolean saveProactiveServicePoint(ProactiveServicePointRequestDTO requestDTO) {
    // 业务逻辑
}
```

### 事务传播行为

| 传播行为 | 说明 |
|----------|------|
| `REQUIRED`（默认） | 如果存在事务则加入，否则新建 |
| `REQUIRES_NEW` | 新建事务，挂起当前事务 |
| `NESTED` | 嵌套事务 |

### 注意事项
- 必须指定`rollbackFor = Exception.class`
- 事务方法应为`public`
- 避免同类内部调用导致事务失效

---

## 数据转换

### 推荐：使用BeanUtils
```java
ProactiveServicePoint entity = new ProactiveServicePoint();
BeanUtils.copyProperties(requestDTO, entity);
```

### 可选：使用MapStruct
```java
@Mapper(componentModel = "spring")
public interface ProactiveServicePointConverter {
    ProactiveServicePointConverter INSTANCE = Mappers.getMapper(ProactiveServicePointConverter.class);

    ProactiveServicePoint dtoToEntity(ProactiveServicePointRequestDTO dto);
}
```

### 避免：手动字段映射
```java
// 不推荐
entity.setSessionId(requestDTO.getSessionId());
entity.setServiceType(requestDTO.getServiceType());
// ... 重复代码
```

---

## 异常处理

```java
@Override
@Transactional(rollbackFor = Exception.class)
public boolean saveProactiveServicePoint(ProactiveServicePointRequestDTO requestDTO) {
    try {
        // 业务逻辑
        return save(entity);
    } catch (Exception e) {
        log.error("保存主动服务客户触点数据异常，请求参数：{}，异常信息：{}",
            JSONObject.toJSONString(requestDTO), e.getMessage(), e);
        throw new RuntimeException("保存主动服务客户触点数据失败：" + e.getMessage());
        // 或使用自定义异常
        // throw new BusinessException("保存主动服务客户触点数据失败", e);
    }
}
```

---

## 注意事项

1. **接口与实现分离**：Service定义接口，ServiceImpl实现
2. **继承BaseService**：使用MyBatis-Plus的`IService`和`ServiceImpl`
3. **日志记录**：使用`@Slf4j`添加日志
4. **参数校验**：Service层进行业务校验
5. **返回DTO**：Controller层返回前转换为DTO
