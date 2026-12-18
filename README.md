# 知识沉淀MCP Server · 部署

本仓库为 `知识沉淀MCP Server`（`knowledge-accumulation-mcp-server`）的独立部署配置仓库（仅后端模式），仅负责容器编排、环境模板与部署运行维护，不存放业务源码与运行数据。

> 仓库协作边界与安全红线见 [`AGENTS.md`](AGENTS.md)，历次版本升级与迁移记录见 [`CHANGELOG.md`](CHANGELOG.md)。

---

## 阅读入口

- [1. 部署范围与版本](#1-部署范围与版本)
- [2. 目录与源码](#2-目录与源码)
- [3. 首次启动](#3-首次启动)
- [4. 访问地址与网络](#4-访问地址与网络)
- [5. 数据卷与初始化边界](#5-数据卷与初始化边界)
- [6. 配置原则与外部依赖](#6-配置原则与外部依赖)
- [7. 升级与回滚](#7-升级与回滚)
- [8. 排查清单](#8-排查清单)
- [9. 提交边界与验证记录](#9-提交边界与验证记录)

---

## 1. 部署范围与版本

| 服务名 | 本仓库负责内容 | 源码或外部依赖说明 |
| --- | --- | --- |
| `backend` | 镜像构建触发、环境变量隔离注入、`backend-data` 命名卷挂载、`/health` 健康检查与端口映射 | 源码位于 `BACKEND_SOURCE`（自身维护 `Dockerfile`、`.dockerignore`、`requirements.txt`、`assets/fonts/` 与 `/health` 端点） |

- **版本与升级记录**：逐次版本变更、双方提交号对齐、新增配置项与迁移步骤统一记录在 [`CHANGELOG.md`](CHANGELOG.md)。

---

## 2. 目录与源码

```text
knowledge-accumulation-mcp-server-deploy/
├── AGENTS.md                 # 部署协作规范与安全红线
├── README.md                 # 常驻部署操作手册（本文件）
├── CHANGELOG.md              # 独立版本升级、提交号与迁移记录
├── .env.example              # 环境变量模板（密钥与私有地址严格留空）
├── .gitignore                # 白名单忽略规则（忽略 .env、嵌套源码与 backup/）
└── docker-compose.yaml       # 统一生产主编排文件（单一入口）
```

### 源码放置与开发期约定

1. **部署期默认嵌套布局**：`.env.example` 与 `docker-compose.yaml` 默认按部署期将源码克隆在 deploy 目录内部编写（`BACKEND_SOURCE=./knowledge-accumulation-mcp-server`），并由 `.gitignore` 屏蔽嵌套源码目录。
2. **开发期平级切换**：若在本地将源码仓库与 deploy 仓库平级放置，仅需在本机 `.env` 中覆盖 `BACKEND_SOURCE=../knowledge-accumulation-mcp-server`，切勿修改 `.env.example` 的部署期默认结构。
3. **开发期不使用 deploy**：本仓库不提供 `docker-compose.dev.yaml`。本地开发直接在 IDE 中启动后端服务并保持与本仓库 `.env.example` 配置键名同步。

---

## 3. 首次启动

> **前置条件**：已安装 Docker 与 Docker Compose 插件；`BACKEND_SOURCE` 指向的源码目录已就位且包含 `Dockerfile`、`.dockerignore`、`requirements.txt`、`assets/fonts/` 与 `/health` 端点。

1. **安全创建 `.env`（严禁覆盖已有 `.env`）**：
   ```bash
   test -f .env || cp .env.example .env
   chmod 600 .env
   ```
2. **核对 Docker 网桥网关并填写 `.env` 中的必填配置**：
   - 执行 `docker network inspect bridge` 确认宿主机网桥网关地址并写入 `DOCKER_HOST_GATEWAY`（默认 `172.17.0.1`）；
   - 填写 `VLLM_MLLM_BASE_URL`、`VLLM_MLLM_API_KEY`（若需要）及 `DEEPSEEK_API_KEY`；
   - 如需接入 `middleware-service` 平台会话注册与心跳，填写 `MIDDLEWARE_BASE_URL`（如 `http://host.docker.internal:22000`）、`MIDDLEWARE_PLATFORM_CODE`（默认 `mcp-server`）与 `MIDDLEWARE_SECRET`（留空则离线运行）；含 `$`、`#`、空格或 JSON 的值使用单引号包裹；
   - 如需启用钉钉企业内部应用连接或工作通知发送能力，填写可选配置 `DINGTALK_CORP_ID`、`DINGTALK_APP_KEY`、`DINGTALK_APP_SECRET`、`DINGTALK_AGENT_ID`、`DINGTALK_TIMEOUT_SECONDS` 与 `DINGTALK_PROXY_URL`（全部留空不影响容器正常启动）。
3. **静态校验 Compose 配置（严禁输出展开密钥）**：
   ```bash
   docker compose config --quiet
   ```
4. **构建并启动服务，等待服务进入 `healthy` 状态**：
   ```bash
   docker compose up -d --build --wait
   ```
5. **核对容器状态与本地探针响应**：
   ```bash
   docker compose ps
   curl -fsS "http://127.0.0.1:${BACKEND_PORT:-22100}/health"
   ```

---

## 4. 访问地址与网络

| 服务 | 宿主机监听地址（回环 + Docker 网关） | 容器内网地址 | 说明 |
| --- | --- | --- | --- |
| `backend` | `http://${BIND_ADDRESS:-127.0.0.1}:${BACKEND_PORT:-22100}`<br>`http://${DOCKER_HOST_GATEWAY:-172.17.0.1}:${BACKEND_PORT:-22100}` | `http://backend:8000` | 宿主机通过 `BACKEND_PORT` 映射容器固定端口 `8000`；MCP 端点为 `/mcp`，健康检查为 `/health` |

- **跨业务应用访问方式（对齐 `middleware-service`）**：其他 Compose 业务应用（如 `project-management-be`、`knowledge-accumulation-be`、`contract-service-be`）无需加入公共网络，只需在各自 Compose 中配置 `extra_hosts: ["host.docker.internal:host-gateway"]`，并设置 MCP 地址为 `http://host.docker.internal:22100/mcp` 即可直连。
- **Host 白名单与单实例约束**：MCP Streamable HTTP 启用了 DNS Rebinding 防护，默认放行 `127.0.0.1:*`、`localhost:*`、`[::1]:*`、`host.docker.internal:*`、`backend:*` 与 `172.17.0.1:*`；若 `DOCKER_HOST_GATEWAY` 或外部访问域名不同，需在 `.env` 的 `MCP_ALLOWED_HOSTS` 中同步放行（禁止使用通配符 `*`）。此外，因第 2 梯队缓存池与中间件平台会话驻留在进程内存中，部署保持单实例、单 worker 运行。
- **绑定地址安全**：`BIND_ADDRESS` 默认 `127.0.0.1`，`DOCKER_HOST_GATEWAY` 默认 `172.17.0.1`，不直接绑定局域网或 `0.0.0.0`。

---

## 5. 数据卷与初始化边界

| 命名卷名 | 挂载服务 | 容器内路径 | 用途说明 |
| --- | --- | --- | --- |
| `backend-data` | `backend` | `/workspace/data` | 后端应用运行时持久化数据目录（当前各通用工具以内存 LRU 缓存池与无状态执行为主，预留统一运行数据卷） |

- **持久化与卷隔离原则**：业务运行数据统一使用顶层声明的命名卷，不使用宿主机业务目录 bind 挂载；变更 `.env` 中的 `COMPOSE_PROJECT_NAME` 会切换全新的命名卷命名空间，不会删除或迁移旧卷。
- **数据安全红线**：**严禁执行 `docker compose down --volumes`**（除非已确认备份并明确需要清空全部持久卷）。

---

## 6. 配置原则与外部依赖

1. **环境变量隔离与拓扑固定**：`backend` 通过 `env_file: .env` 读取运行配置，同时 `docker-compose.yaml` 的 `environment:` 段显式固定 `APP_ENV=production`、`APP_HOST=0.0.0.0`、`APP_PORT=8000`、`DATA_DIR=/workspace/data`、`OFFICE_CONVERTER_EXECUTABLE=soffice`，避免本地开发的 `localhost` 或宿主机 LibreOffice 路径污染容器。
2. **特殊字符单引号规范**：`.env` 中若包含 `$`、`#`、空格或 JSON 字符串，必须使用单引号 `'...'` 包裹，防止 Compose 误插值或提前截断。
3. **修改 `.env` 生效方式**：修改 `.env` 后必须执行 `docker compose up -d --force-recreate`（或 `docker compose up -d --no-deps --force-recreate backend`），仅执行 `restart` 不会重读 `.env`。
4. **访问宿主机或内网外部服务**：`backend` 已配置 `extra_hosts: ["host.docker.internal:host-gateway"]`。当 `VLLM_MLLM_BASE_URL` 或 `MIDDLEWARE_BASE_URL` 指向宿主机服务时，部署期 `.env` 必须使用 `http://host.docker.internal:<端口>`（例如中间件默认 `http://host.docker.internal:22000`），**切勿把本地开发期 `.env` 中的 `127.0.0.1` 直接复制进容器部署 `.env`**，并确保宿主机监听容器网桥可达地址且防火墙放行。
5. **中间件平台注册与心跳（可选接入）**：当同时配置 `MIDDLEWARE_BASE_URL` 与 `MIDDLEWARE_SECRET` 时，后端会在后台自动向 `middleware-service` 注册登录并按心跳间隔续期（平台代号由 `MIDDLEWARE_PLATFORM_CODE` 指定，默认 `mcp-server`）；两项均留空时离线运行，不阻塞容器启动与 `/mcp` 端点调用。
6. **钉钉核心连接与固定出口代理（可选接入）**：`DINGTALK_CORP_ID`、`DINGTALK_APP_KEY`、`DINGTALK_APP_SECRET`、`DINGTALK_AGENT_ID`、`DINGTALK_TIMEOUT_SECONDS` 与 `DINGTALK_PROXY_URL` 通过 `env_file: .env` 注入容器；未填钉钉凭据时不阻塞容器启动（调用 `send_dingtalk_work_notification` 发送工作通知时必须配置正整数 `DINGTALK_AGENT_ID`）。配置 `DINGTALK_PROXY_URL` 时将严格走显式代理（禁止系统代理且代理失败绝不回退直连）；若代理运行在宿主机上，容器内须填写 `http://host.docker.internal:<端口>`，**切勿填写 `127.0.0.1`**。

---

## 7. 升级与回滚

1. **记录双方基准版本**：升级前在 [`CHANGELOG.md`](CHANGELOG.md) 记录升级前的 deploy 提交号、后端源码提交号与当前运行镜像 ID（`docker compose images`）。
2. **增量同步配置**：拉取最新代码后对比 `.env.example` 与现有 `.env`，仅人工补入新增配置键，**严禁覆盖既有 `.env`**。
3. **验证并滚动重建**：
   ```bash
   docker compose config --quiet
   docker compose up -d --build --no-deps --force-recreate backend
   ```
4. **回滚原则**：回滚时切换源码与 deploy 至目标提交或使用已记录的旧镜像标签直接 `docker compose up -d --no-build --force-recreate`，禁止在事故现场无基线盲目重新构建覆盖旧镜像。

---

## 8. 排查清单

### 常用只读诊断命令

```bash
docker compose ps
docker compose logs --tail=200 backend
docker compose ps --format json backend
```

### 常见异常与优先检查项

| 异常表现 | 优先检查项 |
| --- | --- |
| `docker compose config --quiet` 报错退出 | 检查 `.env` 是否存在，以及 `VLLM_MLLM_BASE_URL`、`DEEPSEEK_API_KEY` 必填项是否仍为空 |
| 修改 `.env` 后容器内配置未生效 | 确认是否仅运行了 `restart`；请改用 `docker compose up -d --force-recreate` |
| `backend` 健康检查持续 `unhealthy` | 核对容器内监听端口是否为 `8000`、`/health` 是否正常响应、探针是否绕过容器内代理 |
| 其他业务容器无法连接 `host.docker.internal:22100` | 核对 `DOCKER_HOST_GATEWAY` 是否与 `docker network inspect bridge` 一致，以及宿主机防火墙放行规则 |
| 跨容器或网关调用 `/mcp` 返回 `HTTP 421 Invalid Host header` | 检查请求 `Host` 头是否已加入 `.env` 的 `MCP_ALLOWED_HOSTS` 白名单（例如 `host.docker.internal:*` 或实际网桥 IP `172.17.0.1:*`） |
| `file_conversion` Office 转换失败或 OOM | 检查容器 `BACKEND_MEM_LIMIT`（默认 `2g`）是否充足及镜像内 LibreOffice/字体是否完整 |

---

## 9. 提交边界与验证记录

- **Git 提交边界**：仅提交 deploy 编排、环境示例模板（密钥留空）与文档；`.env`、嵌套源码目录（`/knowledge-accumulation-mcp-server/`）与 `backup/` 必须保持被 `.gitignore` 忽略。
- **校验安全**：向日志或外部渠道提供验证结果时，**严禁粘贴 `docker compose config` 的完整展开输出**，仅记录 `docker compose config --quiet` 退出状态、容器 `ps` 状态与脱敏后的接口验证结果。
- **链路验收提醒**：`healthcheck` 通过仅表示服务进程存活；生产上线后仍须独立验证 `/mcp` 工具发现、搜索/网页/专家外部依赖链路与 `file_conversion` 转换链路。
