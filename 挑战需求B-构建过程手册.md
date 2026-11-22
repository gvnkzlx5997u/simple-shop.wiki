# 构建与运行

运行项目，常用命令如下：

```bash
# 后端
cd simple-shop-backend
mvn clean verify                 # 默认 Testcontainers，需要 Docker
mvn -Plocal-mysql clean verify   # 无 Docker 时连本机 simple_shop_test
mvn spring-boot:run              # 启动，默认连本机 simple_shop

# 卖家前端
cd simple-shop-seller-frontend
npm ci
npm run build                    # 类型检查 + 生产构建
npm run test:unit                # 单元测试（test/ 目录，无需后端）
npm run test:api                 # 接口连通性（需后端，不可达自动跳过）

# 买家前端
cd simple-shop-buyer-frontend
npm ci
npm run build                    # 内含 vue-tsc 类型检查（test/ 也纳入）
npm run test:unit                # 单元测试（test/ 目录，无需后端）
```
