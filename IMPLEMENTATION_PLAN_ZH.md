# 基于 Go 的外呼系统架构设计

## 概述

本文档概述了一个基于 Go 的外呼系统架构，该系统与现有的 Python Call Center AI 服务集成。Go 系统将处理活动管理、拨号逻辑和结果处理，而 Python 服务仍负责实际的 AI 对话处理。

## 架构组件

### 1. Go 外呼服务 (新建)

负责业务逻辑、活动管理和拨号编排。

* **活动管理器 (Campaign Manager)**: 管理电话号码列表和呼叫任务。
* **拨号器 (Dialer)**: 获取挂起的任务并通过 Python 服务 API 发起呼叫。
* **Webhook 处理器 (Webhook Handler)**: 接收来自 Python 服务的呼叫状态更新和分析结果。
* **数据库 (DB)**: 存储活动数据、呼叫状态和分析结果（已确定使用 **MongoDB**）。

### 2. Python Call Center AI 服务 (现有)

负责 AI 对话、STT/TTS 和电话集成。

* **API**: `POST /call` 用于发起呼叫。
* **事件循环 (Event Loop)**: 处理 ACS 事件。
* **智能分析 (Intelligence)**: 生成摘要并提取理赔数据。
* **通话后钩子 (Post-Call Hook)**: 需要修改以向 Go 服务发送 Webhook。

## 集成流程

1. **发起呼叫**:
    * Go 服务选择一个要拨打的号码。
    * Go 服务调用 Python 服务 `POST /call`，附带 `phone_number`、`task` (提示词) 和 `claim` (数据结构)。
    * Python 服务返回 `call_id`。
    * Go 服务存储 `call_id` 并将状态更新为“拨号中”。

2. **呼叫执行**:
    * Python 服务通过 Azure Communication Services 处理呼叫。
    * AI 根据提供的 `task` 进行对话。

3. **通话后分析**:
    * 通话结束。
    * Python 服务运行 `on_end_call` -> `_intelligence_synthesis`。
    * **新增**: Python 服务向 Go 服务发送 Webhook，包含呼叫结果 (JSON)。

4. **结果处理**:
    * Go 服务接收 Webhook。
    * Go 服务更新活动状态（例如“已完成”、“需跟进”）。
    * Go 服务存储提取的数据（理赔信息）。

## 需要的更改

### Python 服务

* 添加 Webhook 配置（URL + 密钥）。
* 修改 `_trigger_post_event` 或 `on_end_call`，在智能分析生成完成后，将 `CallStateModel` 数据通过 POST 请求发送到配置的 Webhook URL。

### Go 服务 (待构建)

* **API**: `POST /webhook/call-result`
* **Worker**: 轮询循环或队列消费者以触发呼叫。
* **数据模型**: 映射 `CallStateModel` 以进行结果解析。

## 数据契约 (Webhook 载荷)

Webhook 载荷将是 `CallStateModel` 的 JSON 表示，包含：

* `call_id`: UUID
* `claim`: 提取的数据 (JSON)
* `synthesis`: 通话摘要和满意度评分。
* `messages`: 完整文字记录（可选，可能很大）。
* `recording_url`: 如果已启用。

## Go 实现建议

* **框架**: Gin 或 Echo 用于 HTTP 服务器。
* **HTTP 客户端**: Resty 或标准 `net/http`。
* **并发**: 拨号器使用 Worker Pool 模式来控制并发（每秒呼叫数）。

## 迁移分支策略 (Migration Branching Strategy)

为了确保迁移过程的可控性和稳定性，我们将采用 **Feature Branch** 工作流。每个核心功能的迁移将在独立的分支上进行开发和测试。

### 分支清单

| 优先级 | 分支名称 | 功能描述 | 关键改动 |
| :--- | :--- | :--- | :--- |
| **High** | `feat/migrate-db-mongodb` | **数据库迁移** (Cosmos DB -> MongoDB) | 实现 MongoDB 适配器，替换 Cosmos DB 依赖。 |
| **High** | `feat/migrate-comm-agora` | **通讯服务迁移** (ACS -> 声网 RTC) | 重写音频处理逻辑，适配声网 RTC 实时音视频。 |
| **Medium** | `feat/migrate-llm-qwen` | **大模型迁移** (Azure OpenAI -> Qwen) | 替换 OpenAI 客户端，适配通义千问/DeepSeek API。 |
| **Medium** | `feat/migrate-speech-aliyun` | **语音服务迁移** (Azure Speech -> Aliyun) | 替换 STT/TTS SDK，优化中文语音交互。 |
| **Low** | `feat/migrate-storage-oss` | **对象存储迁移** (Blob -> OSS) | 替换录音文件存储后端。 |
| **Low** | `feat/migrate-queue-redis` | **队列迁移** (Queue Storage -> Redis) | 使用 Redis 替代 Azure Queue Storage 进行任务排队。 |
| **Low** | `feat/migrate-search-es` | **搜索迁移** (AI Search -> Elasticsearch) | 适配 Elasticsearch 进行向量检索和知识库查询。 |

### 工作流规范

1. 从 `main` 分支拉取新分支 (e.g., `git checkout -b feat/migrate-db-mysql`).
2. 在分支内完成代码修改、单元测试和本地验证。
3. 提交代码前需进行 Code Review。
4. 验证通过后合并回 `main`。

## 部署策略 (Deployment Strategy)

### 部署方式

原项目使用 Docker 容器部署在 Azure Container Apps。迁移到国内后，我们将采用 **传统 ECS + systemd** 的方式部署，不使用容器化方案。

**理由**:

* 简化运维复杂度
* 更直接的性能调优
* 避免容器管理开销

### 部署步骤概要

1. 在阿里云 ECS 上安装 Python 3.13 环境
2. 使用 `uv` 或 `pip` 安装项目依赖
3. 配置 systemd service 文件管理 Python 进程
4. 使用 Nginx 作为反向代理（可选）

### Systemd Service 示例

```ini
[Unit]
Description=Call Center AI Service
After=network.target

[Service]
Type=simple
User=www-data
WorkingDirectory=/opt/call-center-ai
Environment="PATH=/opt/call-center-ai/.venv/bin"
ExecStart=/opt/call-center-ai/.venv/bin/granian --interface asgi --host 0.0.0.0 --port 8080 --workers 4 app.main:api
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

### 管理命令

```bash
# 启动服务
sudo systemctl start call-center-ai

# 开机自启
sudo systemctl enable call-center-ai

# 查看状态
sudo systemctl status call-center-ai

# 查看日志
sudo journalctl -u call-center-ai -f
```
