# CLI Agents Docker

本仓库包含各种 CLI 智能体的 Docker 配置。它包括一个基础镜像和针对不同用途的专用镜像。

## 项目结构

- **agent-base**: 基于 Ubuntu 24.04 的基础镜像，已配置中文环境 (zh_CN.UTF-8)、阿里云镜像源以及亚洲/上海时区。
- **qodercli**: qodercli 智能体的 Docker 配置。
- **qwen-code**: qwen-code 智能体的 Docker 配置。
- **.github/workflows**: 包含 CI/CD 工作流，主要用于发布 Docker 镜像。

## 快速开始

### 前置要求

- Docker
- Docker Compose

### 构建与运行

你可以使用 Docker Compose 来构建并运行服务：

```bash
docker-compose up --build -d
```

构建特定服务：

```bash
docker-compose build agent-base
```

## 镜像说明

镜像配置构建为：
- `kit101z/agent-base:latest`
- `kit101z/qodercli:latest`
- `kit101z/qwen-code:latest`

## 许可证

[MIT](LICENSE)
