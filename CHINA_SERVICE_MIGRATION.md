# 中国大陆服务落地与迁移方案

本文聚焦将本项目迁移到中国大陆可用的技术栈，目标服务为：**声网 RTC + 声网 AI 引擎（实时媒体处理）+ 阿里云 NLS ASR/TTS + 通义千问 LLM**，并配套阿里云主流数据与队列组件。内容围绕当前代码结构（FastAPI + ACS/Azure Speech + Azure OpenAI + Cosmos/AI Search/Queue）给出等价替换方案、改造范围与配置示例。

## 目标技术栈概览
- 语音/信令：声网 RTC（频道/Token）、声网 AI 引擎（可选降噪/语音事件）。
- ASR：阿里云智能语音交互（NLS 实时 ASR）。
- TTS：阿里云智能语音交互（NLS 流式 TTS）。
- LLM：阿里云通义千问（DashScope OpenAI 兼容接口）。
- 数据：MongoDB（阿里云 MongoDB）或自建；对象存储 OSS；向量检索 Elasticsearch 向量插件或 Milvus。
- 队列：阿里云消息服务 MNS（或 RocketMQ/Redis Stream）。
- 短信：阿里云短信。
- 监控：OpenTelemetry → 阿里云 ARMS/自建 OTLP Collector。

## 组件映射表

| 原服务/模块 | 现功能 | 中国大陆替代 | 关键改动点 |
| --- | --- | --- | --- |
| Azure Communication Services (ACS) Call Automation + WebSocket | 呼入/呼出、媒体流、录音、DTMF IVR | 声网 RTC + 声网云录制/旁路推流；IVR 用 DTMF 事件或 ASR 关键词 | 在 `app/main.py`、`helpers/call_events.py`、`helpers/call_utils.py` 抽象“语音适配层”，用声网 SDK 提供音频帧到 `audio_in/audio_out` 队列，提供挂断/放音/转接能力 |
| Azure AI Speech STT/TTS | 实时 ASR/TTS | 阿里云 NLS ASR/TTS | 新增 `AliNlsSttClient/AliNlsTtsClient`，替换 `SttClient/use_tts_client/_ssml_from_text`，保持 16k 单声道 PCM 接口与分片逻辑 |
| Azure OpenAI / Azure AI Inference | LLM 对话+工具调用 | 通义千问 (DashScope OpenAI 兼容) | `helpers/llm_worker.py` 更换客户端初始化/流式 delta 解析；工具不兼容时允许配置禁用或改成本地动作 |
| Azure AI Search + Azure OpenAI Embedding | RAG 向量检索 | 阿里云 ES 向量插件或 Milvus；Embedding 用通义向量 | 新实现 `ISearch` Provider，保持 `training_search_all` 接口；创建索引 schema（id/title/content/vectors） |
| Cosmos DB | 通话状态/消息存储 | MongoDB | 新实现 `IStore` Provider，复用 `call_get/call_create/call_search_*` 接口 |
| Azure Queue Storage | 事件队列 (call/post/sms/training) | 阿里云 MNS / RocketMQ / Redis Stream | 新实现 Queue Provider，保持 `trigger/send_message` |
| ACS/Twilio SMS | 短信 | 阿里云短信 | 新增 `AliSms` 实现 `ISms` |
| Azure App Configuration | 特性开关 | Redis/Consul/KV | 在 `helpers/features.py` 增加 provider 分支 |
| Application Insights | 观测 | ARMS/自建 OTLP | 调整 OTel exporter 终端 |

## 代码改造指南（按优先级）
1. **语音适配层**  
   - 在 `helpers/call_utils.py` 抽象接口：`start_audio_streaming/handle_media/handle_recognize_ivr/handle_transfer/handle_hangup/handle_recording`。  
   - 新增 `voice_providers/agora.py`：  
     - 下行：声网服务器/Cloud Proxy 取混音或单人轨 PCM → `audio_in.put()`。  
     - 上行：从 `audio_out` 取 PCM 通过声网数据流或自定义 RTP 推送。  
     - 挂断/转接：调用声网服务端 API；录音用云录制或旁路推流到 OSS。  
     - IVR：声网 DTMF 事件；若缺失 DTMF，使用 ASR 关键词模拟。
2. **ASR/TTS 替换**  
   - 实现 `AliNlsSttClient`（WebSocket API），保持 `pull_recognition()`/`push_audio()` 接口和 VAD/AEC 兼容。  
   - 实现 `AliNlsTtsClient`（实时流式 TTS），替换 SSML 生成逻辑但保留 `_chunk_for_tts` 分片与 400 字符限制。  
   - 语音样式：阿里云不支持 Azure `style` 时，可将 `style` 转文本提示或忽略。
3. **LLM 客户端切换**  
   - 在 `helpers/llm_worker.py` 增加 DashScope OpenAI 兼容客户端；流式 delta 字段与 Azure OpenAI 相同则直通，否则写 shim 适配 `choices[0].delta`.  
   - 工具调用：通义支持 function call，若需关闭工具，允许配置 `llm.tools_enabled=false`，或保持 `llm_tools.py`，让工具执行时调用本地函数。  
   - 调整 `config_models/llm.py` 增加 `provider: qwen`、`api_key`。
4. **数据与检索**  
   - 实现 `MongoStore`（替换 `CosmosDbStore`），接口保持不变以兼容 `call_transac`。  
   - 实现 `AliEsSearch` 或 `MilvusSearch`，字段：`id/title/content/vectors`，TopN/阈值配置沿用 `AiSearchModel`。  
   - Embedding：调用通义向量 API，维度配置写入 config。
5. **队列/SMS/配置/监控**  
   - 队列：`QueueModel` 增加 provider，新增 `MnsQueue` 实现 `trigger/send_message/delete_message`。  
   - 短信：`AliSms` 实现 `send(content, number)`；`SmsModel` 增加 `mode: ali_sms`。  
   - 特性开关：在 `features.py` 增加 KV/Redis 实现，保留缓存接口。  
   - OTel exporter 指向 ARMS/自建 Collector，保持 span 属性结构。
6. **配置文件示例（新增字段）**
```yaml
providers:
  voice: agora
  asr_tts: ali_nls
  llm: qwen
  search: ali_es   # 或 milvus
  store: mongo
  queue: mns
  sms: ali_sms

agora:
  app_id: xxx
  app_certificate: xxx
  channel_prefix: ccai-

ali_nls:
  app_key: xxx
  access_key_id: xxx
  access_key_secret: xxx

qwen:
  api_key: xxx
  endpoint: https://dashscope.aliyuncs.com/compatible-mode/v1
  fast_model: qwen-long
  slow_model: qwen-plus
  context: 8192

search:
  endpoint: https://xxx.elasticsearch.aliyuncs.com
  index: trainings
  embedding_model: text-embedding-v1
  embedding_dimensions: 1536

store:
  mongo_uri: mongodb+srv://...
  database: callcenter
  collection: calls

queue:
  mns_endpoint: https://xxx.mns.cn-hangzhou.aliyuncs.com
  call_name: call
  post_name: post
  sms_name: sms
  training_name: training

sms:
  ali:
    access_key_id: xxx
    access_key_secret: xxx
    sign_name: xxx
    template_code: SMS_xxx
```

## 迁移步骤建议
1. **抽象接口**：先在语音层、存储层、LLM 层引入 provider 参数，保持默认 Azure 行为，确保编译通过。  
2. **本地循环测试**：用假数据源（PCM 文件/回声）跑通 `load_llm_chat` 与 VAD/AEC，验证 `audio_in/audio_out` 管道无回声阻塞。  
3. **接入声网**：实现 Agora 适配器，打通实时音频通路和挂断，录音先用旁路推流到 OSS。  
4. **接入阿里云 NLS**：替换 STT/TTS，验证识别延迟、TTS 分片与回传时序。  
5. **切换 LLM 到 Qwen**：跑通流式输出与工具调用（或关闭工具），验证回调与句子分割。  
6. **替换数据/检索/队列/SMS**：完成 Mongo/ES/MNS/短信接入，保持 API 兼容 `/call`、`/report`。  
7. **观测与开关**：更换 OTel 导出端点，确认特性开关读写可用。  
8. **回归与压测**：对 VAD、超时、软/硬超时、录音、回呼流程做端到端测试。

## 测试清单（落地后）
- 呼入/呼出能建立频道，双向音频通。  
- ASR 实时转写，TTS 正常分片播放，长句不被截断。  
- LLM 流式响应，工具调用/无工具模式均无异常。  
- 录音文件在 OSS 可用；`/report` 能读取 Mongo 数据。  
- 队列触发 post/sms/training 正常；短信发送成功。  
- 观测数据在 ARMS/OTLP Collector 可见。  
- 超时/静音/挂断/IVR 场景行为与预期一致。
