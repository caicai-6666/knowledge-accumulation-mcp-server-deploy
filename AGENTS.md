# 部署仓库协作规范

> 本文件适用于 `知识沉淀MCP Server`（`knowledge-accumulation-mcp-server`）的独立 deploy 仓库（`knowledge-accumulation-mcp-server-deploy`）维护、配置变更与上线核验。

---

## 仓库定位与边界

- **独立 deploy 仓库**：本仓库仅维护容器编排（`docker-compose.yaml`）、环境配置模板（`.env.example`）以及部署文档（[`README.md`](README.md)、[`CHANGELOG.md`](CHANGELOG.md)）。
- **单一编排入口**：所有服务、命名卷、网络与容器环境变量覆盖必须收口于根目录 `docker-compose.yaml`，严禁在业务源码仓中维护额外 Compose 碎片并用多 `-f` 串联。
- **开发期不使用 deploy**：日常本地开发直接在 IDE 中启动应用服务，不创建也不维护 `docker-compose.dev.yaml`；源码仓新增或变更环境变量时，需同步更新本仓库 `.env.example` 与 `docker-compose.yaml`。
- **源码仓库只读边界**：`Dockerfile`、`.dockerignore` 与业务代码由源码仓库自行维护，不在 deploy 仓库中直接拷贝或提交业务源码。

---

## 不可违背的安全红线

1. **禁止 `docker compose down --volumes`**：除非运维明确确认清空全部持久化数据卷且已完成有效备份，否则严禁执行 `--volumes` 或 `-v`。
2. **修改 `.env` 必须强制重建容器**：修改 `.env` 后必须执行 `docker compose up -d --force-recreate`（或 `docker compose up -d --no-deps --force-recreate backend`）；单独执行 `docker compose restart` 不会重新注入更新后的环境变量。
3. **仅使用 `--quiet` 校验配置**：验证 Compose 配置时一律运行 `docker compose config --quiet`，严禁输出或粘贴 `docker compose config` 的完整展开内容（会明文泄露 `.env` 密钥）。
4. **严禁覆盖已有 `.env`**：首次部署使用 `test -f .env || cp .env.example .env && chmod 600 .env`；版本升级仅增量补充新增键，严禁用 `.env.example` 覆盖既有 `.env`。
5. **升级必须对齐双方版本**：每次变更与上线必须在 [`CHANGELOG.md`](CHANGELOG.md) 中同时记录后端源码与 deploy 仓库双方提交号及镜像 ID。
6. **`health` 通过不等于业务链路已验证**：容器健康检查通过仅代表进程存活与本地探针响应，不代表外部模型、DeepSeek 搜索/专家接口、LibreOffice 文档转换或完整 MCP 调用链路已验证可用。

---

## 配置、编排与文档同步原则

1. **三方同步更新**：修改 `docker-compose.yaml`、`.env.example` 或基础设施配置时，必须同步更新 [`README.md`](README.md) 对应章节，并在 [`CHANGELOG.md`](CHANGELOG.md) 追加变更记录。
2. **容器内环境变量隔离**：通过 `env_file: .env` 注入基础配置后，必须在 `docker-compose.yaml` 的 `environment:` 中显式固定 `APP_ENV: production`、`APP_HOST: "0.0.0.0"`、`APP_PORT: "8000"`、`DATA_DIR: /workspace/data`、`OFFICE_CONVERTER_EXECUTABLE: soffice`，防止本地开发配置（如 `localhost`、本机 LibreOffice 绝对路径或 `./data`）穿透进容器；宿主机发布端口统一使用 `BACKEND_PORT`，不与容器内监听端口混用。
3. **密钥留空与特殊字符转义**：`.env.example` 中所有密钥、密码、Token、API Key 与私有地址必须严格留空；`.env` 中包含 `$`、`#`、空格或 JSON 的值必须使用单引号 `'...'` 包裹。
4. **白名单 `.gitignore` 维护**：本仓库 `.gitignore` 采用首行 `*` 默认全忽略 + 白名单显式放行策略，严禁取消 `.env`、嵌套源码目录（`/knowledge-accumulation-mcp-server/`）及 `/backup/` 的置底排除规则。
5. **跨项目访问一致性**：本服务作为公共通用 MCP 工具服务，宿主机仅绑定 `127.0.0.1` 与 `${DOCKER_HOST_GATEWAY}`（默认 `172.17.0.1`），不直接暴露局域网；其他 Compose 业务应用通过 `host.docker.internal:${BACKEND_PORT}/mcp` 访问，与 `middleware-service` 保持完全一致的接入范式。
