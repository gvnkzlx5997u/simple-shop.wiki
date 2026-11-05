# simple-shop 构建过程手册

## 后端构建与运行

在 `simple-shop-backend/` 目录执行：

```bash
mvn clean compile              # 仅编译，不需要数据库或 Docker
mvn test                       # 默认用 Testcontainers 启动一次性 MySQL；需要 Docker
mvn -Plocal-mysql test         # 改用本机 simple_shop_test；不需要 Docker
mvn clean verify               # 默认同上，含迁移测试与 ArchUnit
mvn -Plocal-mysql clean verify # 本机 MySQL 兜底路径
mvn spring-boot:run            # 启动，需要 MySQL；默认使用 simple_shop
```

- 默认测试镜像为 `mysql:8.0`，与部署使用的 MySQL 8.0 保持同一 tag；容器只存在于测试 JVM。
  首次运行需要拉取 `mysql:8.0` 与 `testcontainers/ryuk`，之后走本机 Docker 镜像缓存。
- `-Plocal-mysql` 使用 `TEST_DB_URL`（默认 `jdbc:mysql://localhost:3306/simple_shop_test`）；
  迁移测试会在本机创建随机命名临时库并删除；账号取 `TEST_DB_USERNAME`/`TEST_DB_PASSWORD`，
  缺省回退 `DB_USERNAME`/`DB_PASSWORD`（root/123456）。
- Testcontainers/JUnit/ArchUnit 都是 `test` scope，不会进入 `target/simple-shop.war`，生产部署无需 Docker。
- 应用启动时由 Flyway 自动执行 `V1__baseline_schema.sql` 与 `V2__seed_initial_data.sql`，随后由 `ddl-auto=validate` 校验实体与表结构。

构建产物为 `target/simple-shop.war`，可用 `java -jar` 启动。
容器部署由仓库根目录的 `deploy/docker-compose.yml` 编排；
本工程 `Dockerfile` 负责构建只含 REST 与 `/media` 的后端镜像。

## 配置

| 环境变量              | 默认值             | 说明                                                         |
|-----------------------|--------------------|--------------------------------------------------------------|
| `DB_URL`              | 本机 `simple_shop` | JDBC 连接串，已带 UTC 与 utf8mb4 参数                        |
| `DB_USERNAME`         | `root`             | 数据库账号                                                   |
| `DB_PASSWORD`         | `123456`           | 数据库口令                                                   |
| `MEDIA_DIR`           | `./data/media`     | 媒体根目录；兼容阶段一的 `IMAGE_DIR`，容器部署时必须挂持久卷 |
| `AUDIT_LOG_PATH`      | `logs`             | 审计日志目录，保留 90 天                                     |
| `SPRINGDOC_ENABLED`   | `true`             | 是否开放 `/v3/api-docs` 与 Swagger UI；生产建议设为 `false`  |
| `RATE_LIMIT_REGISTER` | 10                 | 注册每分钟限流                                               |
| `RATE_LIMIT_LOGIN`    | 10                 | 登录每分钟限流                                               |
| `RATE_LIMIT_SUBMIT`   | 10                 | 提交意向每分钟限流                                           |

媒体限制在 `application.yml` 的 `simple-shop.media` 下配置：

| 配置项                       | 默认值 | 说明                                     |
|------------------------------|--------|------------------------------------------|
| `goods-image-max-size`       | 5MB    | 商品主图/图集，只允许 JPG/PNG            |
| `description-image-max-size` | 5MB    | 描述内容块中的图片，与商品图片是独立限制 |
| `description-video-max-size` | 20MB   | 描述内容块中的视频，当前只接受 MP4       |

Spring 的 multipart 上限已调到 20MB/25MB，图片的 5MB 由 Service 按用途单独校验。

媒体 URL 形状：

- 商品图片：`/media/goods/uuuu/MM/<uuid>.jpg|png`
- 描述媒体：`/media/description/uuuu/MM/<uuid>.jpg|png|mp4`

数据库只存相对 URL；服务端回验时会同时检查用途目录、扩展名和文件是否存在。

## 前端启动与构建

### 1. 启动前端

先启动后端项目，再启动前端项目（买家端与卖家端一致）

```bash
npm install      # 首次
npm run dev -- --port <端口号>  #在某个端口上启动前端
```

`vite.config.ts` 已把 `/api` 与 `/media` 代理到 `http://localhost:8080`，
所以开发期同源、无 CORS。要换后端地址：

```bash
VITE_API_BASE_URL=http://其它地址:8080/api npm run dev
```

### 2. 构建

```bash
npm run build        # 输出到 dist/
npm run type-check   # 只做类型检查
```