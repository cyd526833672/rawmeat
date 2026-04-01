# 猫生骨肉食材计算工具

本仓库已按 `docs/spec.md` 和 `docs/api-contract.yaml` 重组为前后端分离最小 demo：

- `backend`：Spring Boot 4 后端，负责规则校验、计算和 API 返回。
- `frontend`：Tauri v2 + React + TypeScript + Vite 前端，当前只做接口联通演示。
- `docs`：业务规则、接口契约和 thread 规划文档。

## 目录结构

```text
.
├── backend
├── frontend
│   └── src-tauri
├── docs
└── README.md
```

## 本地启动前准备

建议按仓库技术基线安装以下环境：

- JDK 25
- Maven 3.9+
- Node.js 18+
- Rust stable
- Tauri v2 官方依赖（macOS 需安装 Xcode Command Line Tools）

## IDEA / WebStorm 使用方式

推荐分开打开两个子工程：

- IntelliJ IDEA 打开 [backend](/Users/caoyidi/workspace/rawmeat/backend)
- WebStorm 打开 [frontend](/Users/caoyidi/workspace/rawmeat/frontend)

详细配置见 [docs/ide-setup.md](/Users/caoyidi/workspace/rawmeat/docs/ide-setup.md)。

## 本地启动命令

### 1. 启动后端

```bash
cd backend
mvn spring-boot:run
```

默认监听：`http://localhost:8080`

### 2. 启动前端 Web 开发模式

```bash
cd frontend
npm install
npm run dev
```

默认访问：`http://localhost:1420`

Vite 已代理 `/api` 到 `http://localhost:8080`，因此前端 demo 可直接请求后端接口。

### 3. 启动 Tauri 桌面模式

```bash
cd frontend
npm install
npm run tauri:dev
```

## 已实现接口

- `GET /api/health`
- `GET /api/recipe/default-rules`
- `POST /api/recipe/validate`
- `POST /api/recipe/calculate`

## 后端实现说明

- 接口字段和返回结构严格对齐 `docs/api-contract.yaml`
- 计算逻辑、warning 规则、rounding 规则严格对齐 `docs/spec.md`
- `/api/recipe/validate` 返回校验结果，不阻断 warning
- `/api/recipe/calculate` 遇到业务错误时返回 `400` 和 `ErrorResponse`

## 最小 demo 使用方式

1. 先启动 `backend`
2. 再启动 `frontend`
3. 打开首页后点击按钮，可分别演示：
   - 健康检查
   - 默认规则读取
   - 使用规范中的默认示例做一次后端计算

## 示例请求

```json
{
  "weightKg": 4.2,
  "ageGroup": "ADULT",
  "neutered": true,
  "activityLevel": "NORMAL",
  "goal": "MAINTAIN",
  "ratio": {
    "muscleMeat": 80,
    "rawBone": 10,
    "liver": 5,
    "otherOrgans": 5
  }
}
```
# rawmeat
# rawmeat
