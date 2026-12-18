# 版本升级与变更记录

本文件独立记录 `知识沉淀MCP Server`（`knowledge-accumulation-mcp-server`）deploy 仓库的历次版本变更、关联组件提交号、配置增量与迁移前置步骤。日常部署操作请查阅 [`README.md`](README.md)。

---

## 记录规范

每次生产升级或架构调整必须补充一条记录，至少包含：

1. **双方版本对齐**：deploy 提交号、后端源码提交号及服务镜像 ID。
2. **环境变量增量**：明确新增、变更或废弃的 `.env` 键名（只写键名与含义，严禁记录真实密钥）。
3. **数据卷迁移前置动作**：明确已有数据卷在升级前是否需要执行备份或迁移操作。
4. **回滚提示**：说明若回滚需恢复的镜像标签或配置回退项。

---

## 变更历史

### [准备钉钉核心连接基座与工作通知通用工具] - 2026-12-15

- **关联版本与提交号**：
  - deploy 仓库：`main`
  - 后端源码（`BACKEND_SOURCE`）：`736f2aa`
  - 容器镜像 ID：`<重建镜像后记录>`
- **变更内容**：
  - 后端参照 `knowledge-accumulation-be` 落地钉钉核心连接基座（`DingTalkProxySettings`、`DingTalkSettings`、`DingTalkHTTPClient`、`PinnedProxyTransport` 与 `DingTalkClient`），并新增通用 MCP 工具 `send_dingtalk_work_notification`（支持通过工作通知 `asyncsend_v2` 向指定员工发送 Markdown 通知卡片）；
  - 同步补充 deploy `.env.example` 与 `README.md` 可选配置说明，所有钉钉凭据与 `DINGTALK_AGENT_ID` 默认留空且未填时不影响容器正常启动。
- **环境变量变更**：
  - 新增可选配置 `DINGTALK_CORP_ID`、`DINGTALK_APP_KEY`、`DINGTALK_APP_SECRET`、`DINGTALK_AGENT_ID`、`DINGTALK_TIMEOUT_SECONDS`（默认 `10`）、`DINGTALK_PROXY_URL`（均由 `env_file: .env` 注入，密钥、AgentID 与代理地址严格留空）。
- **已有数据卷迁移前置步骤**：
  - 无（已有 `.env` 无需强制改动即可升级；如需启用钉钉能力或工作通知工具，按 `.env.example` 增量补充上述 6 项后执行 `docker compose up -d --build --force-recreate`）。
- **回滚注意事项**：
  - 回退至前一版本并按需清理 `.env` 中的 `DINGTALK_*` 配置，严禁使用 `docker compose down --volumes`。

---

### [VLLM_MLLM_TOOL_TAG_FILE 默认模板同步为 qwen4.txt] - 2026-12-10

- **关联版本与提交号**：
  - deploy 仓库：`main`
  - 后端源码（`BACKEND_SOURCE`）：`5d9eb1d`
  - 容器镜像 ID：`<重建镜像后记录>`
- **变更内容**：
  - 同步后端对 `qwen4.txt` 模型思考档位映射（`low -> "low"`、`medium -> "high"`、`xhigh -> "xhigh"`）的支持，将 deploy `.env.example` 中的 `VLLM_MLLM_TOOL_TAG_FILE` 默认示例值更新为 `qwen4.txt`。
- **环境变量变更**：
  - 更新 `VLLM_MLLM_TOOL_TAG_FILE` 默认模板值（由 `qwen3.8-flash-next-nvfp4.txt` 同步为 `qwen4.txt`）。
- **已有数据卷迁移前置步骤**：
  - 无（如已存在 `.env` 且目标 vLLM 模型切换为对应模板，同步调整 `VLLM_MLLM_TOOL_TAG_FILE` 后重建容器即可）。
- **回滚注意事项**：
  - 将 `.env` 中的 `VLLM_MLLM_TOOL_TAG_FILE` 恢复为原模板文件名并重建容器，严禁使用 `docker compose down --volumes`。

---

### [部署前配置同步与跨容器 Host 白名单加固] - 2026-12-03

- **关联版本与提交号**：
  - deploy 仓库：`main`
  - 后端源码（`BACKEND_SOURCE`）：`3272674`
  - 容器镜像 ID：`<构建镜像后记录>`
- **变更内容**：
  - 后端与 deploy 仓库同步新增 `MCP_ALLOWED_HOSTS` / `MCP_ALLOWED_ORIGINS`，解决 MCP SDK 默认仅放行回环 `Host` 导致同级容器通过 `host.docker.internal:22100` 调用 `/mcp` 返回 `HTTP 421 Invalid Host header` 的问题；
  - 升级 `Dockerfile` 与 `docker-compose.yaml` 健康检查探针以动态跟随 `APP_PATH_PREFIX` 并绕过容器代理变量，补充 `TZ=Asia/Shanghai`、`stop_grace_period: 30s` 及单实例单 worker 运行约束说明。
- **环境变量变更**：
  - 新增 `MCP_ALLOWED_HOSTS`、`MCP_ALLOWED_ORIGINS`、`TZ`（默认 `Asia/Shanghai`）。
- **已有数据卷迁移前置步骤**：
  - 无（如已存在 `.env`，按 `.env.example` 增量补充上述 3 项后执行 `docker compose up -d --build --force-recreate`）。
- **回滚注意事项**：
  - 回退至前一版本并按需调整 `.env`，严禁使用 `docker compose down --volumes`。

---

### [中间件平台注册与心跳接入] - 2026-11-26

- **关联版本与提交号**：
  - deploy 仓库：`main`
  - 后端源码（`BACKEND_SOURCE`）：`a036def`
  - 容器镜像 ID：`<重建镜像后记录>`
- **变更内容**：
  - 对齐兄弟项目（`knowledge-accumulation-be`、`contract-service-be`、`project-management-be`），为后端接入 `middleware-service` 平台注册登录与后台心跳会话服务（默认平台代号 `mcp-server`，暂不对 `/mcp` 入站请求做 Bearer 鉴权拦截）；
  - 未配置 `MIDDLEWARE_BASE_URL` 与 `MIDDLEWARE_SECRET` 时保持离线运行，不影响启动与现有能力。
- **环境变量变更**：
  - 新增 `MIDDLEWARE_BASE_URL`、`MIDDLEWARE_PLATFORM_CODE`（默认 `mcp-server`）、`MIDDLEWARE_SECRET`、`MIDDLEWARE_REQUEST_TIMEOUT_SECONDS`（默认 `30`）、`MIDDLEWARE_RETRY_INTERVAL_SECONDS`（默认 `30`）。
- **已有数据卷迁移前置步骤**：
  - 无（仅补充 `.env` 中所需 `MIDDLEWARE_*` 键并重建后端容器即可；需先在 `middleware-service-deploy/platform.yaml` 中登记 `mcp-server` 平台配置）。
- **回滚注意事项**：
  - 回退至前一版本并删除或置空 `.env` 中的 `MIDDLEWARE_*` 配置，严禁使用 `docker compose down --volumes`。

---

### [初始化基线] - 2026-11-24

- **关联版本与提交号**：
  - deploy 仓库：`main`（初始化基线）
  - 后端源码（`BACKEND_SOURCE`）：`7ea92eb`
  - 容器镜像 ID：`<首次构建后记录>`
- **变更内容**：
  - 完成 `knowledge-accumulation-mcp-server-deploy` 独立部署仓库初始化（仅后端模式），启用 `docker-compose.yaml` 单入口编排、白名单 `.gitignore` 与密钥留空 `.env.example`；
  - 对齐 `middleware-service-deploy` 网络暴露方式（`127.0.0.1` + `${DOCKER_HOST_GATEWAY}` 绑定宿主机 `22100` 端口），启用 `init: true` 回收 LibreOffice 子进程。
- **环境变量变更**：
  - 初始基线键集见 `.env.example`。
- **已有数据卷迁移前置步骤**：
  - 无（首次初始化）。
- **回滚注意事项**：
  - 严禁在回滚过程中使用 `docker compose down --volumes` 清空持久化命名卷。
