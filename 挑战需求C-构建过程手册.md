# 挑战需求C-构建过程手册

## 前端构建
在各个前端的目录下运行，产物为/dist目录下
```bash
npm run build
```

## 后端构建
在后端的目录下运行，产物为.war
```bash
mvn clean verify
```

## 镜像预构建
在**构建机**的仓库根目录：
```bash
cd deploy
docker compose build --pull          # --pull 必须带，原因见 §11 的 CVE 说明
```
产物：
| 镜像 | 大小 | 说明 |
| --- | --- | --- |
| `simple-shop-backend` | ~574MB | 三阶段构建，`eclipse-temurin:21-jre` 运行时，`appuser` |
| `simple-shop-frontend` | ~74MB | `nginx:1.30-alpine`，含买家与卖家两套 SPA |

