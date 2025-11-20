# ACS → 阿里云 CCC 迁移清单

本文档详细列出将 Azure Communication Services (ACS) 迁移到阿里云云呼叫中心 (CCC) 所需的所有修改。

## 一、技术栈选择

### SDK 方案

**推荐方案**：使用阿里云 Python SDK

```bash
pip install aliyun-python-sdk-core
pip install aliyun-python-sdk-ccc
```

**备选方案**：直接调用 REST API（灵活但代码量大）

## 二、核心文件修改清单

### 2.1 主入口文件

#### `app/main.py`

**修改范围**: L15-22, L101-131, L580-701

**需要替换的内容**:

1. **导入语句** (L15-22)

   ```python
   # 移除
   from azure.communication.callautomation import (...)
   from azure.communication.callautomation.aio import CallAutomationClient

   # 替换为
   from aliyunsdkcore.client import AcsClient
   from aliyunsdkccc.request.v20200701 import (...)
   ```

2. **初始化客户端** (L101-107)

   ```python
   # 移除
   _source_caller = PhoneNumberIdentifier(...)
   _communication_services_jwks_client = jwt.PyJWKClient(...)

   # 替换为
   _ccc_client = AcsClient(
       access_key_id=CONFIG.ccc.access_key_id,
       access_key_secret=CONFIG.ccc.access_key_secret,
       region_id=CONFIG.ccc.region
   )
   ```

3. **WebSocket 处理** (L580-701)
   - **关键改动**: 阿里云 CCC 的 WebSocket 协议与 ACS 完全不同
   - 需要重写 `communicationservices_wss_post` 函数
   - 阿里云音频格式: 需查阅官方文档确认（可能是 PCM/Opus）

4. **回调 URL** (L704-737)
   - 替换 JWT 验证逻辑
   - 使用阿里云签名验证

---

### 2.2 呼叫事件处理

#### `app/helpers/call_events.py`

**修改范围**: L9-21, L53-101, L794-822

**需要替换的功能**:

| Azure ACS 功能 | 阿里云 CCC 对应功能 | 改动难度 |
|----------------|---------------------|----------|
| `answer_call()` (L78) | CCC 接听 API | ⭐⭐⭐ |
| `MediaStreamingOptions` (L68-75) | CCC 音频流配置 | ⭐⭐⭐⭐⭐ |
| `start_recording()` (L807) | CCC 录音 API | ⭐⭐ |
| `CallConnected` 事件 | CCC 呼叫建立事件 | ⭐⭐⭐ |

**重点难点**:

- `on_new_call()` (L53-101): 完全重写，适配 CCC 来电处理逻辑
- `_handle_recording()` (L794-822): 替换录音存储逻辑

---

### 2.3 呼叫工具函数

#### `app/helpers/call_utils.py`

**修改范围**: L26-40, L357-410

**需要替换的功能**:

1. **音频源生成** (L357-410)
   - Azure TTS SSML → 阿里云 NUI SSML
   - 音频格式转换

2. **DTMF 按键** (L26-40)
   - 替换为 CCC 的 DTMF 事件处理

3. **呼叫转接**
   - 替换 `transfer_call_to_participant()` 逻辑

---

### 2.4 SMS 服务

#### `app/persistence/communication_services.py`

**全文件重写**

**新文件**: `app/persistence/aliyun_sms.py`

```python
from aliyunsdkcore.client import AcsClient
from aliyunsdkdysmsapi.request.v20170525 import SendSmsRequest

class AliyunSms(ISms):
    def __init__(self, config: AliyunSmsModel):
        self._client = AcsClient(
            access_key_id=config.access_key_id,
            access_key_secret=config.access_key_secret,
            region_id='cn-hangzhou'
        )

    async def send(self, content: str, phone_number: str) -> bool:
        # 实现阿里云短信发送逻辑
        ...
```

---

### 2.5 配置文件

#### `app/helpers/config_models/communication_services.py`

**新建**: `app/helpers/config_models/aliyun_ccc.py`

```python
from pydantic import BaseModel, Field

class AliyunCccModel(BaseModel):
    access_key_id: str
    access_key_secret: str
    region: str = "cn-shanghai"
    instance_id: str  # CCC 实例 ID
    phone_number: str
    skill_group_id: str  # 技能组 ID
```

#### `config.yaml`

```yaml
# 替换
communication_services:
  endpoint: xxx
  phone_number: xxx
  access_key: xxx

# 为
aliyun_ccc:
  access_key_id: LTAI5xxx
  access_key_secret: xxx
  region: cn-shanghai
  instance_id: ccc-xxx
  phone_number: "+8613800138000"
  skill_group_id: skg-xxx
```

---

## 三、WebSocket 协议差异

### Azure ACS 协议

```json
{
  "kind": "AudioData",
  "audioData": {
    "data": "<base64音频>",
    "silent": false
  }
}
```

### 阿里云 CCC 协议（需要查阅官方文档）

**目前已知信息**:

- 使用不同的消息格式
- 音频编码可能是 PCM 16kHz 16bit
- 需要心跳包维持连接

**待确认**:

- [ ] WebSocket URL 格式
- [ ] 音频数据封装格式
- [ ] 事件通知机制
- [ ] 鉴权方式

---

## 四、迁移步骤

### 第一阶段：调研与准备

- [ ] 阅读阿里云 CCC [官方文档](https://help.aliyun.com/product/63047.html)
- [ ] 确认 WebSocket 音频流协议
- [ ] 申请阿里云 CCC 实例和测试号码
- [ ] 配置 AccessKey 和权限

### 第二阶段：核心功能迁移

1. **基础设施** (1-2天)
   - [ ] 安装阿里云 SDK
   - [ ] 创建 `aliyun_ccc.py` 配置模型
   - [ ] 更新 `config.yaml`

2. **来电接听** (3-5天)
   - [ ] 重写 `on_new_call()`
   - [ ] 适配 WebSocket 音频流
   - [ ] 测试来电接通

3. **音频处理** (3-5天)
   - [ ] 适配音频编解码
   - [ ] 测试双向语音流
   - [ ] 优化延迟

4. **DTMF 和 IVR** (2-3天)
   - [ ] 替换按键识别逻辑
   - [ ] 测试语言选择菜单

5. **呼叫控制** (2-3天)
   - [ ] 实现挂断
   - [ ] 实现转接
   - [ ] 实现录音

6. **短信发送** (1天)
   - [ ] 创建 `aliyun_sms.py`
   - [ ] 集成到主流程

### 第三阶段：测试与优化

- [ ] 端到端测试（来电 + 对话 + 挂断）
- [ ] 压力测试（并发呼叫）
- [ ] 延迟优化
- [ ] 错误处理完善

---

## 五、风险与挑战

| 风险项 | 影响 | 缓解措施 |
|--------|------|----------|
| WebSocket 协议不兼容 | ⭐⭐⭐⭐⭐ | 提前验证 PoC，确认协议可行性 |
| 音频格式不匹配 | ⭐⭐⭐⭐ | 实现编解码适配层 |
| SDK 文档不完善 | ⭐⭐⭐ | 直接使用 REST API 备选 |
| 延迟增加 | ⭐⭐⭐ | 使用同区域服务，优化网络 |

---

## 六、参考资料

- [阿里云云呼叫中心文档](https://help.aliyun.com/product/63047.html)
- [阿里云 CCC API](https://help.aliyun.com/document_detail/63043.html)
- [Python SDK](https://help.aliyun.com/document_detail/53090.html)
- [阿里云短信服务](https://help.aliyun.com/product/44282.html)

---

## 七、检查清单

### 开发前

- [ ] 确认阿里云 CCC 实例已创建
- [ ] 确认测试号码已绑定
- [ ] 确认 AccessKey 权限配置正确
- [ ] 完成 PoC 验证（最小可行 WebSocket 连接）

### 开发中

- [ ] 每个功能点编写单元测试
- [ ] 保持与原有接口的兼容性
- [ ] 文档同步更新

### 上线前

- [ ] 完整的端到端测试
- [ ] 性能基准测试
- [ ] 回滚方案准备
