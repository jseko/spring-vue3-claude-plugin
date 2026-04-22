# Spring Boot 配置规范（Spring Boot Configuration）

管理Spring Boot项目中的应用逻辑设计，定义Rest控制器、服务、仓库和数据传输对象的角色与职责。

---

## 项目结构

```
src/main/java/com/example/
├── controller/          # 控制层
├── service/             # 业务逻辑层
│   ├── impl/            # 实现类
├── mapper/              # 数据访问层
├── entity/              # 实体类
├── dto/                 # 数据传输对象
│   ├── request/         # 请求DTO
│   └── response/        # 响应DTO
├── config/              # 配置类
├── exception/           # 异常类
├── handler/             # 处理器
├── util/                # 工具类
└── Application.java     # 启动类

src/main/resources/
├── mapper/              # MyBatis XML文件
├── application.yml      # 主配置文件
├── application-dev.yml  # 开发环境配置
└── application-prod.yml # 生产环境配置
```

---

## 启动类规范

```java
@SpringBootApplication
@MapperScan("com.example.mapper")
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

### 常用注解

| 注解 | 用途 |
|------|------|
| `@MapperScan` | 扫描MyBatis Mapper接口 |
| `@ComponentScan` | 扫描Spring组件 |
| `@EnableScheduling` | 开启定时任务 |
| `@EnableAsync` | 开启异步支持 |
| `@EnableCaching` | 开启缓存支持 |
| `@EnableTransactionManagement` | 开启事务管理 |

---

## 配置文件规范

### application.yml
```yaml
server:
  port: 8080
  servlet:
    context-path: /api

spring:
  application:
    name: my-service
  profiles:
    active: dev
  datasource:
    type: com.zaxxer.hikari.HikariDataSource
    driver-class-name: oracle.jdbc.OracleDriver
    url: jdbc:oracle:thin:@host:port:SID
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
    hikari:
      minimum-idle: 5
      maximum-pool-size: 20
      idle-timeout: 300000
      max-lifetime: 1200000
      connection-timeout: 20000

mybatis-plus:
  mapper-locations: classpath*:/mapper/**/*.xml
  type-aliases-package: com.example.entity
  configuration:
    map-underscore-to-camel-case: true
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl
  global-config:
    db-config:
      id-type: assign_id
      logic-delete-field: isDeleted
      logic-delete-value: 1
      logic-not-delete-value: 0

# Redis配置
spring:
  data:
    redis:
      host: ${REDIS_HOST:localhost}
      port: ${REDIS_PORT:6379}
      password: ${REDIS_PASSWORD:}
      database: 0
      lettuce:
        pool:
          max-active: 20
          max-idle: 10
          min-idle: 5

# Elasticsearch配置
elasticsearch:
  host: ${ES_HOST:localhost}
  port: ${ES_PORT:9200}
  username: ${ES_USERNAME:elastic}
  password: ${ES_PASSWORD:changeme}
  index:
    chat-message: chat_messages

# WebSocket配置
websocket:
  endpoint: /ws
  allowed-origins: "*"
  heartbeat:
    enabled: true
    interval: 30000
```

---

## 配置类规范

### 数据源配置
```java
@Configuration
public class DataSourceConfig {

    @Bean
    @ConfigurationProperties(prefix = "spring.datasource")
    public DataSource dataSource() {
        return DataSourceBuilder.create().build();
    }
}
```

### Web配置
```java
@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/**")
                .allowedOrigins("*")
                .allowedMethods("GET", "POST", "PUT", "DELETE")
                .allowedHeaders("*");
    }

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(new AuthInterceptor())
                .addPathPatterns("/**")
                .excludePathPatterns("/login", "/register");
    }
}
```

### Redis配置
```java
@Configuration
public class RedisConfig {

    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory factory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(factory);
        template.setKeySerializer(new StringRedisSerializer());
        template.setValueSerializer(new GenericJackson2JsonRedisSerializer());
        return template;
    }
}
```

### WebSocket配置
```java
@Configuration
@EnableWebSocket
public class WebSocketConfig implements WebSocketConfigurer {

    @Autowired
    private ChatWebSocketHandler chatWebSocketHandler;

    @Autowired
    private WebSocketAuthInterceptor authInterceptor;

    @Override
    public void registerWebSocketHandlers(WebSocketHandlerRegistry registry) {
        registry.addHandler(chatWebSocketHandler, "/ws/chat")
                .addInterceptors(authInterceptor)
                .setAllowedOrigins("*");
    }
}
```

### Spring Security配置
```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {

    @Autowired
    private JwtAuthenticationFilter jwtAuthenticationFilter;

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
                .csrf(csrf -> csrf.disable())
                .sessionManagement(session ->
                    session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/api/auth/**").permitAll()
                        .requestMatchers("/ws/**").authenticated()
                        .anyRequest().authenticated())
                .addFilterBefore(jwtAuthenticationFilter,
                    UsernamePasswordAuthenticationFilter.class)
                .build();
    }
}
```

### Elasticsearch配置
```java
@Configuration
public class ElasticsearchConfig {

    @Value("${elasticsearch.host}")
    private String host;

    @Value("${elasticsearch.port}")
    private int port;

    @Bean
    public RestHighLevelClient restHighLevelClient() {
        final CredentialsProvider credentialsProvider =
            new BasicCredentialsProvider();
        credentialsProvider.setCredentials(AuthScope.ANY,
            new UsernamePasswordCredentials("elastic", "changeme"));

        return new RestHighLevelClient(
            RestClient.builder(
                new HttpHost(host, port, "http"))
                .setHttpClientConfigCallback(httpClientBuilder ->
                    httpClientBuilder.setDefaultCredentialsProvider(credentialsProvider))
        );
    }
}
```

---

## 各层职责

### Controller层
- 接收HTTP请求
- 参数校验（基础校验）
- 调用Service层
- 封装响应结果
- **禁止**：编写业务逻辑、直接操作数据库

### Service层
- 实现业务逻辑
- 事务管理
- 业务校验
- 数据转换
- **禁止**：直接处理HTTP请求/响应

### Mapper层
- 数据库访问
- SQL编写
- 结果映射
- **禁止**：编写业务逻辑

---

## Bean注入规范

### 构造器注入（推荐）
```java
@Service
public class UserServiceImpl implements UserService {

    private final UserMapper userMapper;
    private final RedisTemplate<String, Object> redisTemplate;

    public UserServiceImpl(UserMapper userMapper,
                          RedisTemplate<String, Object> redisTemplate) {
        this.userMapper = userMapper;
        this.redisTemplate = redisTemplate;
    }
}
```

### 字段注入（可选）
```java
@Service
public class UserServiceImpl implements UserService {

    @Autowired
    private UserMapper userMapper;

    @Autowired
    private RedisTemplate<String, Object> redisTemplate;
}
```

---

## 日志配置

### 日志级别

| 级别 | 用途 |
|------|------|
| ERROR | 错误，需要立即处理 |
| WARN | 警告，需要注意 |
| INFO | 一般信息，业务流程记录 |
| DEBUG | 调试信息，开发时使用 |
| TRACE | 跟踪信息，最详细 |

### 使用规范
```java
@Slf4j
@Service
public class UserServiceImpl {

    public void process() {
        log.debug("开始处理...");
        log.info("用户 {} 登录成功", userName);
        log.warn("用户 {} 密码即将过期", userName);
        log.error("处理失败", exception);
    }
}
```

---

## 环境配置

### 多环境配置
```yaml
# application-dev.yml（开发环境）
logging:
  level:
    root: DEBUG

# application-test.yml（测试环境）
logging:
  level:
    root: INFO

# application-prod.yml（生产环境）
logging:
  level:
    root: WARN
  file:
    name: /var/log/app/application.log
```
