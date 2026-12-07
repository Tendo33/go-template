<div align="center">

<img src="docs/assets/hero.webp" alt="go-template" width="100%" />

<br />

<h3>轻量务实的 Go 1.26 + Gin 与 React 19 全栈项目模板，以 Makefile 统一研发门禁、结构化观测与容器交付。</h3>

<p>
  <a href="VERSION"><img src="https://img.shields.io/badge/Version-0.1.0-00ADD8?style=flat&labelColor=0D1117" alt="Version 0.1.0" /></a>
  <a href="go.mod"><img src="https://img.shields.io/badge/Go-1.26%20%2B%20Gin-1F2937?style=flat&labelColor=0D1117&logo=go&logoColor=E5E7EB" alt="Go 1.26 + Gin" /></a>
  <a href="frontend/package.json"><img src="https://img.shields.io/badge/Frontend-React%2019%20%2B%20Vite%208-1F2937?style=flat&labelColor=0D1117&logo=vite&logoColor=E5E7EB" alt="React 19 + Vite 8" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-1F2937?style=flat&labelColor=0D1117" alt="MIT License" /></a>
</p>

<p>
  <a href="#核心亮点">核心亮点</a> &nbsp;·&nbsp;
  <a href="#快速开始">快速开始</a> &nbsp;·&nbsp;
  <a href="#架构设计">架构设计</a> &nbsp;·&nbsp;
  <a href="#派生指南">派生指南</a> &nbsp;·&nbsp;
  <a href="#makefile-与配置">Makefile 与配置</a>
</p>

<br />

<img src="docs/assets/showcase.webp" alt="go-template Showcase" width="100%" />

</div>

---

## 核心亮点

- **清晰的 Go 1.26 + Gin 分层边界** — 采用 `cmd/server` 入口与 `internal/{config,httpserver,model,observability,service}` 分层，启动期校验 `PORT`、`SERVICE_NAME`、`LOG_LEVEL`，不强绑数据库、ORM 或 gRPC。
- **请求级 zap 结构化观测** — 中间件自动透传或生成 `X-Request-ID`，通过 `observability.FromContext` 输出请求级日志；开发态采用彩色 console，非开发态输出 JSON，并预留 `trace_id` / `span_id` 上下文字段。
- **极简 React 19 + Vite 8 前端** — `frontend/` 基于 `pnpm`、React 19、TypeScript 6、Vite 8、Tailwind CSS 4 与 Vitest；内置 `/health` 联调示例与开发代理，刻意保持轻量、不预装重型 UI 组件库。
- **Makefile 门禁与多阶段容器** — `Makefile` 统一编排测试、`golangci-lint v2.11.4`、前后端构建与 `make ci-check`；`Dockerfile` 使用 `golang:1.26-alpine` 到非 root `alpine:3.22` 多阶段构建并内置 `HEALTHCHECK`。

---

## 快速开始

### 1. 克隆并安装依赖

```bash
git clone https://github.com/Tendo33/go-template.git
cd go-template

go mod download
pnpm --prefix frontend install

cp .env.example .env
cp frontend/.env.example frontend/.env.local
```

### 2. 启动后端与前端

```bash
# 启动后端（默认监听 :8080；也可用 make dev 开启 Air 热重载）
go run ./cmd/server

# 新终端启动前端（vite.config.ts 已自动将 /health 代理至 :8080）
pnpm --prefix frontend dev
```

### 3. 联调健康检查接口

```bash
curl http://localhost:8080/health
```

预期响应：

```json
{
  "status": "ok",
  "service": "go-template"
}
```

> [!NOTE]
> 如果你熟悉 Python 并准备快速切入本仓库的 Go 工程实践，仓库内置了一份配套指南：[`docs/go-for-python-developers.md`](docs/go-for-python-developers.md)。

---

## 架构设计

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#111827', 'primaryTextColor': '#F3F4F6', 'primaryBorderColor': '#374151', 'lineColor': '#6B7280', 'secondaryColor': '#1F2937', 'tertiaryColor': '#0D1117', 'fontFamily': 'ui-sans-serif, system-ui, sans-serif'}}}%%
flowchart LR
    FE["frontend/ (React 19 + Vite 8)"] -->|"HTTP /health"| CMD["cmd/server/main.go"]
    CMD --> HTTP["internal/httpserver (Gin + RequestID + zap)"]
    HTTP --> SVC["internal/service (HealthService)"]
    SVC --> MDL["internal/model"]
    CFG["internal/config (env + Validate)"] --> CMD
    OBS["internal/observability (zap + Context)"] --> HTTP
    OBS --> SVC

    classDef surface fill:#111827,stroke:#374151,color:#F3F4F6,stroke-width:1.2px
    classDef accent fill:#00ADD8,stroke:#00ADD8,color:#FFFFFF,stroke-width:1.2px
    class FE,CMD,SVC,MDL,CFG,OBS surface
    class HTTP accent
```

---

## 派生指南

基于模板新建业务仓库时，建议第一步就完成重命名、版本对齐和基线验证：

1. **预览并重命名项目标识**

   ```bash
   sh ./scripts/rename_project.sh \
     --project-name my-new-project \
     --module-name github.com/acme/my-new-project \
     --frontend-package-name @acme/my-new-project-frontend \
     --dry-run

   sh ./scripts/rename_project.sh \
     --project-name my-new-project \
     --module-name github.com/acme/my-new-project \
     --frontend-package-name @acme/my-new-project-frontend
   ```

   脚本会同步替换 `go.mod` 模块名、`internal/config/config.go` 默认服务名、`frontend/package.json` 的 `name` 及仓库内的对应引用。

2. **同步模板版本号**

   ```bash
   sh ./scripts/update_version.sh --version 0.2.0 --dry-run
   sh ./scripts/update_version.sh --version 0.2.0
   ```

   以根目录 [`VERSION`](VERSION) 为单一事实来源，自动同步 `frontend/package.json`。

3. **执行完整校验**

   ```bash
   make ci-check
   ```

> [!IMPORTANT]
> 本仓库以 [`Makefile`](Makefile) 作为唯一命令入口，提交前请运行 `make ci-check`（涵盖后端测试、构建、lint、前端测试 / 构建及 Docker 镜像构建）。仓库协作约定见 [`AGENTS.md`](AGENTS.md) 与 [`CLAUDE.md`](CLAUDE.md)。

---

## Makefile 与配置

### Makefile 命令参考

| 目标 | 行为 |
| :--- | :--- |
| `make dev` | 通过 `air` 启动后端热重载开发服务 |
| `make test` | 运行 `go test ./...` |
| `make lint` | 运行 `golangci-lint@v2.11.4 run` |
| `make fmt` | 使用 `gofmt -w` 格式化 `cmd` 与 `internal` |
| `make build` | 运行 `go build ./...` |
| `make frontend-test` | 运行 `pnpm --prefix frontend test --run` |
| `make frontend-build` | 运行 `pnpm --prefix frontend build`（`tsc -b && vite build`） |
| `make fullstack` | 顺序执行 `test`、`build`、`lint`、`frontend-test`、`frontend-build` |
| `make docker-build` | 构建本地镜像 `go-template:local` |
| `make ci-check` | 执行 `fullstack` + `docker-build` 全量门禁 |

### 环境变量与日志行为

| 变量名 | 默认值 | 位置 | 说明 |
| :--- | :--- | :--- | :--- |
| `APP_ENV` | `development` | `.env.example` | `development` / `dev` / `local` 使用彩色 console 日志，其余环境输出 JSON |
| `PORT` | `8080` | `.env.example` | 监听端口（启动校验范围 `1–65535`） |
| `LOG_LEVEL` | `INFO` | `.env.example` | 支持 `DEBUG`、`INFO`、`WARN`、`ERROR` |
| `SERVICE_NAME` | `go-template` | `.env.example` | 服务标识，同时写入日志字段与 `/health` 响应 |
| `VITE_API_BASE_URL` | `http://localhost:8080` | `frontend/.env.example` | 前端请求后端 API 的基地址 |

---

## 附录

<details>
<summary><strong>项目目录结构（Project Structure）</strong></summary>

```text
go-template/
├── cmd/server/                   # Go 服务入口（main.go）
├── internal/
│   ├── config/                   # 环境变量加载与启动校验
│   ├── httpserver/               # Gin 路由、RequestID/zap 中间件、Server 组装
│   ├── model/                    # HTTP 响应模型
│   ├── observability/            # zap logger 与 context 传递（request_id / trace_id / span_id）
│   └── service/                  # 业务服务（当前内置 HealthService）
├── frontend/                     # React 19 + TypeScript 6 + Vite 8 + Tailwind 4
│   ├── src/app/                  # 页面入口与 Vitest 用例
│   ├── src/lib/                  # API helper
│   ├── src/styles/               # 全局样式
│   └── src/test/                 # 测试环境初始化
├── scripts/                      # rename_project.sh 与 update_version.sh
├── docs/                         # go-for-python-developers.md 与文档资源
├── .github/workflows/ci.yml      # backend / frontend / docker 三阶段 CI
├── Dockerfile                    # 多阶段 Alpine 构建（非 root + HEALTHCHECK）
├── Makefile                      # 唯一命令入口
├── VERSION                       # 版本号单一事实来源
└── AGENTS.md / CLAUDE.md         # AI 协作规范入口
```

</details>

<details>
<summary><strong>容器构建与发版清单（Docker &amp; Release）</strong></summary>

### 构建本地容器镜像

```bash
docker build -t go-template:local .
```

`Dockerfile` 采用 `golang:1.26-alpine` 静态编译（`CGO_ENABLED=0`，遵循 BuildKit `TARGETOS` / `TARGETARCH`），运行阶段基于 `alpine:3.22` 非 root `app` 用户，并内置对 `http://127.0.0.1:${PORT:-8080}/health` 的 `HEALTHCHECK`。

### 手工发版建议流程

本仓库内置 CI，不自动发布 GitHub Release，建议按以下步骤手工发版：

1. 执行 `make ci-check` 确认前后端与镜像均通过。
2. 运行 `sh ./scripts/update_version.sh --version <x.y.z>` 同步 `VERSION` 与 `frontend/package.json`。
3. 提交变更并手工创建 / 推送 `v<x.y.z>` tag，按需在 GitHub 补充 Release Notes。

</details>

---

<div align="center">
  <sub>Released under the <a href="LICENSE">MIT License</a> &nbsp;·&nbsp; Built by <a href="https://github.com/Tendo33">Tendo33</a></sub>
</div>
