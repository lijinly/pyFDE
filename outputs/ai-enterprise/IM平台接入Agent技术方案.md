# 办公 IM 平台接入 Agent 技术方案

> 整理日期：2026-12-03
> 主题：钉钉 / 企业微信 / 飞书作为交互入口，把自研 Agent 集成进去
> 配套：《AI_Agent研发技术架构》《AI企业赋能落地手册》

---

## 目录

- [第 0 部分：先说结论](#第-0-部分先说结论)
- [第 1 部分：三个平台的接入模式选型](#第-1-部分三个平台的接入模式选型)
- [第 2 部分：统一抽象层设计](#第-2-部分统一抽象层设计)
- [第 3 部分：逐平台落地步骤](#第-3-部分逐平台落地步骤)
- [第 4 部分：五种交互形态](#第-4-部分五种交互形态)
- [第 5 部分：工程必做项](#第-5-部分工程必做项)
- [第 6 部分：安全与权限](#第-6-部分安全与权限)
- [第 7 部分：会话与上下文映射](#第-7-部分会话与上下文映射)
- [第 8 部分：代码骨架](#第-8-部分代码骨架)
- [第 9 部分：排障手册](#第-9-部分排障手册)
- [第 10 部分：落地路线](#第-10-部分落地路线)
- [附录](#附录)

---

# 第 0 部分：先说结论

## 0.1 核心判断

**IM 接入不是"接一个 webhook"，而是给 Agent 建一个"跨平台的组织交互面"。**

三个平台的入站协议、凭证体系、流式机制、卡片格式**四者全不相同**，但对 Agent 来说应该只暴露一套接口。**Adapter 层是整个方案的核心工程量所在。**

## 0.2 三个必记的技术事实

| 事实 | 影响 |
|------|------|
| **三平台的长连接都无需公网地址** | 内网部署可行，不用折腾反向代理和域名备案 |
| **企微有"智能机器人"这个 AI 专用入口** | 不要用普通自建应用的群机器人方案，那条路没有流式能力 |
| **飞书的"群机器人 Webhook"只有出站能力** | 拿它做双向交互是新手最常见的坑 |

## 0.3 接入方式选型速查

| 场景 | 推荐 |
|------|------|
| 内网部署 / 无公网 IP / 快速试点 | **长连接**（三平台都支持） |
| 已有公网入口 / 需要多副本高可用 | Webhook（企微、飞书） |
| 需要在飞书发富卡片、按 open_id 做数据隔离 | 飞书自建应用（不能群机器人） |
| 需要在企微走流式打字机效果 | 企微**智能机器人** + `aibot_respond_msg` |

> **关于企微长连接的限制**：每个机器人同时只能有 **1 条**长连接，新连接会踢掉旧连接。高可用要走主备选举（主备都尝试连，检测到被踢则切换），**不能简单多副本部署**。这比 Webhook 复杂，所以有公网服务时优先 Webhook。

---

# 第 1 部分：三个平台的接入模式选型

## 1.1 飞书的三层模型（最容易搞混）

| 层级 | 能力 | 凭证体系 | 典型场景 |
|------|------|---------|---------|
| **第 1 层 群机器人** | Webhook 单向推送 | Webhook 地址 + 加签 secret | 设备离线告警、库存跌破安全线推群 |
| **第 2 层 自建应用** | 出站 + 用户身份 | App ID / App Secret | 富卡片下发、按 open_id 做数据隔离 |
| **第 3 层 事件订阅** | 双向交互 | 自建应用 + 事件权限 + 长连接 | 群里 @机器人触发工具调用 |

> **关键点**：第 1 层和第 2/3 层是**两套独立凭证**。群机器人没有 App ID/Secret，纯出站，**你拿它收不到任何消息**。做双向闭环必须用自建应用。

## 1.2 两种入站模式的工程对比

| 维度 | HTTP 回调 / Webhook | WebSocket 长连接 |
|------|-------------------|----------------|
| 公网入口 | 需要，配置域名和证书 | 不需要 |
| 网络策略 | 开放 Ingress，防火墙规则多 | 只需服务端能出站访问平台 WS 域名 |
| 加解密 | 需要（企微必须，钉钉 Stream 不需要） | 企微长连接免加解密 |
| 开发调试 | 需要穿透工具，链路长 | 本地起服务直连，体验极好 |
| 生产部署 | 适合已有 API 网关统一审计 | 适合大多数常规微服务 |
| 运维复杂度 | 较高，需关注回调超时与重试 | 较低，连接状态由 SDK 维护 |
| 高可用 | 无状态，更抗故障 | **企微单连接限制**，需主备 |

**选型建议**：
- 开发环境和中小型项目 → **长连接**
- 公司有统一 API 网关，希望所有外部回调走同一入口做审计 → **回调模式**
- **不要为了"高级"硬上长连接**——企微它是单连接，多副本部署要做主备选举，反而比 Webhook 复杂

## 1.3 三个平台入站能力对照

| 能力 | 钉钉 | 企业微信 | 飞书 |
|------|------|---------|------|
| Stream/WS 长连接 | ✅ Stream 模式 | ✅ WebSocket | ✅ WS 长连接 |
| HTTP 回调 | ✅ | ✅ Webhook | ✅ 事件订阅 |
| 免公网地址 | ✅ Stream | ✅ WS 长连接 | ✅ WS 长连接 |
| 免加解密 | ✅ Stream | ✅（仅长连接） | ✅（WS 模式） |
| 流式回复 | ✅ AI 卡片流式更新 | ✅ `msgtype=stream` | ✅ CardKit 流式卡片 |
| 交互式卡片审批 | ✅ | ✅ 模板卡片 | ✅ |
| 主动推送 | ✅ | ✅ `aibot_send_msg` | ✅ |
| 多模态输入 | ✅ 图片/文件/语音/视频/图文混排 | ✅ 图文混排/图片/语音/文件/视频/引用 | ✅ |
| 通讯录检索 | ✅（需申请权限） | ✅（需申请权限） | ✅（需申请权限） |

---

# 第 2 部分：统一抽象层设计

## 2.1 为什么必须做 Adapter 层

如果 Agent 代码里直接写 `if platform == "dingtalk": ...`，会遇到三个问题：

1. **改一个平台要动 Agent 核心逻辑**，违反《AI_Agent研发技术架构》里的分层原则
2. **流式状态机在三个平台语义完全不同**（企微 content 全量、钉钉卡片实例 ID、飞书 CardKit 元素），无法在 Agent 层统一
3. **卡片审批回调的处理逻辑会散落各处**

## 2.2 三层接口定义

### 接口一：入站消息（InboundMessage）

```python
from dataclasses import dataclass, field
from enum import Enum
from typing import Any, Optional
import time

class ChatType(str, Enum):
    SINGLE = "single"
    GROUP = "group"

class MessageType(str, Enum):
    TEXT = "text"
    IMAGE = "image"
    FILE = "file"
    VOICE = "voice"
    VIDEO = "video"
    MIXED = "mixed"      # 图文混排
    REFERENCE = "reference"
    CARD_ACTION = "card_action"   # 卡片按钮点击

@dataclass
class InboundMessage:
    """平台无关的入站消息"""
    platform: str            # dingtalk / wecom / feishu
    msg_id: str              # 平台唯一 msgid，用于幂等去重
    chat_id: str             # 会话 ID
    chat_type: ChatType
    user_id: str             # 用户唯一标识（平台内）
    user_name: Optional[str]
    msg_type: MessageType
    content: str             # 归一化后的纯文本
    raw: dict[str, Any]      # 原始平台 payload，排障用
    mentioned_bot: bool = True
    reply_to_msg_id: Optional[str] = None   # 引用消息溯源
    assets: list[str] = field(default_factory=list)  # 附件引用
    timestamp: float = field(default_factory=time.time)
    # 卡片回调专用
    card_action: Optional[dict] = None
    session_key: Optional[str] = None   # Adapter 预生成的会话路由键
```

### 接口二：出站消息（OutboundMessage）

```python
@dataclass
class OutboundMessage:
    """平台无关的出站消息"""
    text: str = ""
    markdown: str = ""
    card: Optional["CardSpec"] = None
    reply_to_msg_id: Optional[str] = None
    at_users: list[str] = field(default_factory=list)
    # 主动推送场景（无入站触发）
    target_chat_id: Optional[str] = None
    target_user_id: Optional[str] = None
```

### 接口三：卡片（CardSpec）

```python
@dataclass
class CardSpec:
    """平台无关的卡片定义，由 Adapter 渲染成各自格式"""
    title: str
    sections: list[dict]        # [{title, text, fields:[{label,value}]}]
    actions: list["CardAction"] = field(default_factory=list)
    markdown: str = ""
    footer: str = ""
    # 流式更新用的稳定标识
    stream_key: Optional[str] = None

@dataclass
class CardAction:
    action_id: str              # 回调时凭此路由
    label: str
    style: str = "default"      # default / primary / danger
    value: dict[str, Any] = field(default_factory=dict)
    confirm: bool = False       # 是否二次确认
```

## 2.3 Adapter 接口定义

```python
from abc import ABC, abstractmethod
from typing import AsyncIterator, Optional

class PlatformAdapter(ABC):
    """所有 IM 平台的统一适配器"""

    platform: str = ""

    # ---- 生命周期 ----
    @abstractmethod
    async def connect(self) -> None: ...
    @abstractmethod
    async def disconnect(self) -> None: ...
    @abstractmethod
    def is_healthy(self) -> bool: ...

    # ---- 入站 ----
    @abstractmethod
    async def listen(self) -> AsyncIterator[InboundMessage]:
        """产出归一化后的入站消息流"""

    # ---- 出站 ----
    @abstractmethod
    async def send(self, msg: OutboundMessage, ctx: "MessageContext") -> "SendResult": ...

    @abstractmethod
    async def update_stream(self, stream_key: str, text: str, finished: bool) -> None:
        """更新流式消息。平台语义差异由 Adapter 内部消化"""

    @abstractmethod
    async def push_card(self, card: CardSpec, ctx: "MessageContext") -> str:
        """下发卡片并返回 card_key，供后续更新"""

    # ---- 能力声明 ----
    def capabilities(self) -> "Capabilities":
        return Capabilities()

@dataclass
class Capabilities:
    streaming: bool = True
    interactive_card: bool = True
    proactive_push: bool = True
    multimodal_input: bool = True
    max_content_bytes: int = 20480
    stream_timeout_s: int = 600
```

## 2.4 会话路由键

**核心设计**：把三个平台完全不同的会话标识归一成一个稳定的路由键。

```python
def build_session_key(msg: InboundMessage) -> str:
    """
    单聊：平台 + user_id（个人长期会话）
    群聊：平台 + chat_id（群会话隔离）
    """
    if msg.chat_type == ChatType.SINGLE:
        return f"{msg.platform}:user:{msg.user_id}"
    return f"{msg.platform}:chat:{msg.chat_id}"
```

**这与《AI_Agent研发技术架构》第 6.8 节的结论一致**：群组会话相互独立隔离，私聊消息共享主会话。**同一个 Agent 在不同平台的会话互不干扰**，避免上下文串味。

---

# 第 3 部分：逐平台落地步骤

## 3.1 钉钉

### 配置步骤

```
1. 企业管理员账号登录 open.dingtalk.com（个人账号建不了企业应用）
2. 应用开发 → 企业内部开发 → 创建应用
3. 凭证与基础信息页 → 复制 Client ID(AppKey) + Client Secret(AppSecret)
   ⚠️ AppSecret 只在创建时显示一次，关掉页面就再也看不到，只能重置
   ⚠️ 重置后旧密钥立即失效
4. 应用能力 → 添加「机器人」
5. 机器人配置 → 消息接收模式选 **Stream 模式**（不填 HTTP 回调地址）
6. 权限管理 → 申请：
   - qyapi_robot_sendmsg        企业内机器人发送消息
   - Card.Streaming.Write       AI 卡片流式更新
   - Card.Instance.Write        卡片实例创建与更新
   （按需）通讯录用户搜索与个人信息读取
   （按需）知识库空间节点读取、文档内容读取
7. 版本管理与发布 → 创建新版本 → 填写版本号 → 发布到 RELEASE
8. 加入群聊或私聊使用
```

### 关键陷阱

**「配了但没生效」是最常见的问题**，原因永远是**版本没发布到 RELEASE**：

| 现象 | 原因 | 解决 |
|------|------|------|
| 权限加了还报错 | 版本未发布到 RELEASE | version create → publish |
| 机器人搜不到 | 版本未发布到 RELEASE | 同上 |
| robotStatus=UNCONFIGURED | 还没配过机器人 | robot config 创建 |
| robotStatus=OFFLINE | 机器人已停用 | robot enable 启用 |

### 权限最小化原则

> 只需要发消息的就别开通讯录读取；给 Agent 的权限越大，出事半径越大。

### 开发者 CLI（可选，加速）

钉钉提供了 `dws` 命令行，可脚本化应用管理：

```bash
dws dev app create --name "AI 助理" --yes
dws dev app permission add --scope-values "qyapi_robot_sendmsg,Card.Streaming.Write" --yes
dws dev app robot config --name "AI 助理" --yes
dws dev app version create + publish
dws dev connect --unified-app-id
```

**最佳实践**：先 `--dry-run` 再 `--yes`；写完回读确认；每步用 `get/status` 验证；审批人由你选，CLI 不自动替你选。

## 3.2 企业微信

### 两种模式配置

#### 模式 A：Webhook 短连接

```
1. 智能对话机器人控制台 → 应用管理 → 机器人 → 新建机器人 → 获取机器人ID → 发布
2. 企业微信应用平台 → 应用管理 → 创建应用
3. 设置 API 接收消息 → URL: https://{你的域名}/api/wechat/work/chat
4. Token + EncodingAESKey 随机获取
5. 保存后到应用配置页查看 Secret
6. 配置企业可信 IP
```

**域名要求**：域名主体需与企业微信的认证主体相同或相关。

**加解密必须做**：接收与被动回复消息都是加密的，按回调和回复的加解密方案处理。妥善保管 URL、Token、EncodingAESKey。

#### 模式 B：WebSocket 长连接（推荐给内网部署）

```
1. 获取流式调用连接信息：调用 ApplyForStreamAccessToken 接口
   → 返回 AccessToken、ChannelId、StreamSecret，有效期 2 小时
2. 用 StreamSecret + 当前时间戳(Timestamp) 生成会话接口签名
3. 连接 wss://openws.work.weixin.qq.com
4. 订阅事件 aibot_msg_callback（收到用户消息）
5. 定期发 ping 心跳，官方建议 30 秒间隔
```

**两套凭证别搞混**：
| 模式 | 凭证 |
|------|------|
| 长连接 | BotID + Secret |
| Webhook | Token + EncodingAESKey |

**模式互斥**：长连接与「设置接收消息地址」二选一，切换会使另一模式失效。

### 流式状态机（企微最关键的实现细节）

```json
{
  "cmd": "aibot_respond_msg",
  "headers": { "req_id": "REQUEST_ID" },
  "body": {
    "msgtype": "stream",
    "stream": {
      "id": "STREAMID",
      "finish": false,
      "content": "正在为您查询天气信息...",
      "feedback": { "id": "FEEDBACKID" }
    }
  }
}
```

**四个必须记对的规则**：

| 规则 | 说明 |
|------|------|
| **content 是全量不是增量** | 每次推送都要带完整文本，只传 delta 会显示错乱 |
| **finish=true 后不可再更新** | 封死 |
| **10 分钟红线** | 从首次推送起 10 分钟内必须 finish，否则自动结束 |
| **单连接限制** | 每机器人同时仅 1 条长连接，新连接 `aibot_subscribe` 会踢掉旧连接 |

### 主动推送

`aibot_send_msg` 可在无消息触发时推送（定时提醒、告警）。
**限流**：会话发消息限 **30 条/分钟、1000 条/小时**。

### Webhook 模式的流式刷新

若开发者回复消息类型包含流式消息，企业微信在未收到结束前会**不断向回调 URL 推送刷新请求**（最多 6–10 分钟）。

> 注意：官方文档两处分别写 6 分钟和 10 分钟，**实现时按 6 分钟设计更安全**。

### 交互场景支持

| 场景 | 支持 |
|------|------|
| 群里 @智能机器人发文本 | ✅ |
| 群里 @机器人发图文混排 | ✅ |
| 单聊发图片/语音/文件/视频 | ✅ |
| 群里 @机器人发引用消息 | ✅ |

**并发限制**：用户跟同一个智能机器人最多同时有 3 条消息交互中。

## 3.3 飞书

### 配置步骤

```
1. 飞书开放平台 → 创建「飞书智能体应用」（新版入口，自动完成很多手动配置项）
2. 填写应用名称 → 创建
3. 凭证与基础信息 → 复制 App ID + App Secret
   ⚠️ App Secret 不要发群里、不要截图公开
4. 应用能力 → 添加「机器人」
5. 事件和回调 → 选长连接模式 → 添加事件「接收消息」(im.message.receive_v1)
6. 权限管理 → 申请所需权限（读消息、发消息、通讯录、卡片等）
7. 版本管理与发布 → 创建版本 → 发布
8. 若企业开启免审规则可能自动通过，否则需管理员审批
```

### 推荐配置（实测最优）

```bash
# 通道配置
appId       = <飞书 App ID>
appSecret   = <飞书 App Secret>
enabled     = true
connectionMode = websocket     # 推荐
dmPolicy    = pairing           # 私聊配对授权
groupPolicy = allowlist        # 群白名单
requireMention = true          # 群里必须 @ 才响应
```

### 策略配置说明

| 配置 | 取值 | 作用 |
|------|------|------|
| `dmPolicy` | `pairing` / `open` / `allowlist` | 私聊准入。`pairing` 需配对码，最安全 |
| `groupPolicy` | `allowlist` / `open` | 群准入。生产环境务必用 allowlist |
| `requireMention` | `true` | 群里必须 @ 机器人，防止打扰 |

> **生产环境铁律**：`groupPolicy` 必须用 `allowlist`，`requireMention` 必须为 `true`。否则你的 Agent 会在每个群里插话，第一天就会被踢。

### 事件去重

飞书在消息事件推送时因网络原因可能重复推送。**如果业务逻辑里有扣款、建单这类幂等性敏感操作，一定要在事件层做去重。**

### 确定性路由

来自飞书的消息处理完毕后，**回复始终返回到飞书**，模型不会自行选择输出渠道。这是飞书渠道的一个好设计，值得在自己的 Adapter 里照抄。

---

# 第 4 部分：五种交互形态

## 4.1 形态总览

| 形态 | 场景 | 实现 |
|------|------|------|
| **被动问答** | 群里 @机器人问问题 | 入站 → 上下文 → LLM → 出站 |
| **流式打字机** | 长回答逐步显示 | `update_stream` 循环推送 |
| **交互卡片审批** | Agent 要做高危操作 | 推卡片 → 等按钮回调 → 继续执行 |
| **主动推送** | 日报、告警、定时任务 | `send` 带 target，不依赖入站 |
| **跨渠道接力** | 一个平台接需求，另一个平台交付 | 会话映射 + 权限确认 |

## 4.2 流式打字机（三个平台实现差异）

| 平台 | 流式标识 | 内容语义 | 更新方式 |
|------|---------|---------|---------|
| 钉钉 | 卡片实例 ID | 卡片内容字段 | 更新同一张 AI 卡片的流式字段 |
| 企微 | `stream.id`（自建） | **全量文本** | 同 id 重复推送刷新 |
| 飞书 | CardKit 元素 | 卡片元素序列 | 更新流式卡片元素 |

**Adapter 统一封装**：

```python
class StreamSession:
    """把三个平台差异封装的流式会话"""

    def __init__(self, adapter: PlatformAdapter, ctx: MessageContext, stream_key: str):
        self.adapter = adapter
        self.ctx = ctx
        self.stream_key = stream_key
        self.buffer = ""       # 累积全量文本
        self.started = False
        self.deadline = time.time() + adapter.capabilities().stream_timeout_s

    async def write(self, delta: str) -> None:
        self.buffer += delta
        # 三个平台 content 语义不同：企微传全量，其他平台传增量部分由 Adapter 内部转换
        await self.adapter.update_stream(
            self.stream_key, self.buffer, finished=False
        )

    async def finish(self) -> None:
        # 硬截止：临近 deadline 强制收尾，防止平台侧自动结束留下半截
        if time.time() > self.deadline - 30:
            await self.adapter.update_stream(self.stream_key, self.buffer, finished=True)
            return
        await self.adapter.update_stream(self.stream_key, self.buffer, finished=True)
```

> **企微的 10 分钟红线要在 `finish()` 里兜住**。长任务应该主动分段发 `finish=true` 再开新的 `stream.id`，而不是死等一个流到底。

## 4.3 交互卡片审批（HITL 的 IM 实现）

这是 IM 作为 Agent 入口最大的价值——**审批动作发生在用户已经熟悉的界面里**。

### 流程

```
Agent 需要高危操作
  → Adapter.push_card(CardSpec with actions)
  → 平台渲染卡片，用户看到「批准 / 拒绝」按钮
  → 用户点击 → 平台回调 card_action 事件
  → Adapter 转成 InboundMessage(msg_type=CARD_ACTION)
  → Agent 校验权限 + 校验审批人身份
  → 批准则继续执行，拒绝则终止
```

### 卡片定义（平台无关）

```python
card = CardSpec(
    title="⚠️ 需要确认：批量退款",
    sections=[
        {
            "title": "操作详情",
            "text": "本次将对 37 笔订单发起退款",
            "fields": [
                {"label": "订单号", "value": "SO-2026-1203-001 ~ 037"},
                {"label": "退款总额", "value": "¥ 128,400.00"},
                {"label": "发起人", "value": "张三（财务部）"},
            ],
        }
    ],
    actions=[
        CardAction(action_id="approve_refund", label="批准", style="primary"),
        CardAction(action_id="reject_refund", label="拒绝", style="danger"),
    ],
)
```

### 审批回调的安全校验（必做）

```python
def handle_card_action(msg: InboundMessage, agent_ctx) -> str:
    action = msg.card_action
    # 1. 审批人权限校验：谁有权确认这个操作
    if not can_approve(action.value["amount"], msg.user_id):
        return "您没有权限确认该操作，已通知发起人"
    # 2. 时效校验：审批窗口过期（如 10 分钟）
    if time.time() - action.value["created_at"] > 600:
        return "审批已过期，请重新发起"
    # 3. 幂等：同一个 action_id 只处理一次
    if dedup_store.exists(action["action_id"]):
        return "该操作已处理"
    dedup_store.save(action["action_id"])
    # 4. 绑定关系校验：确认人 ≠ 发起人（职责分离）
    if msg.user_id == action.value["requester_id"]:
        return "不能确认自己发起的操作"
    return "approved" if action.value["action_id"] == "approve_refund" else "rejected"
```

> **四条校验一个都不能省**。卡片按钮是「任何人可点」的入口，权限校验缺失等于把审批权开放给了全公司。

## 4.4 主动推送

```python
async def push_daily_report(adapter: PlatformAdapter, target_chat_id: str):
    card = CardSpec(
        title="每日运营报告 · 2026-12-03",
        sections=[{
            "title": "核心指标",
            "fields": [
                {"label": "在租车辆", "value": "1,284 台"},
                {"label": "今日毛利率", "value": "23.4%"},
                {"label": "异常订单", "value": "7 单（待处理）"},
            ],
        }],
        actions=[CardAction(action_id="view_detail", label="查看详情", style="primary")],
    )
    await adapter.push_card(card, MessageContext(target_chat_id=target_chat_id))
```

**主动推送的限流与去重**：

| 平台 | 限制 |
|------|------|
| 企微 | 会话发消息 30 条/分钟、1000 条/小时 |
| 飞书 | 按应用维度限流，需在开放平台配额中配置 |
| 钉钉 | 按机器人维度限流 |

**建议**：所有主动推送走一个**统一的推送队列**，带：
- 频控（同一群同一类型消息 N 分钟内不重复）
- 免打扰（夜间静默时段）
- 失败重试 + 死信队列

## 4.5 跨渠道接力

一个 Persistent Agent 接入多个 IM 平台，在飞书接需求、到钉钉交付。

**实现要点**：

```python
# 会话与 Agent 身份解耦
class AgentIdentity:
    """Agent 拥有独立身份，Session 只是调度资源"""
    agent_id: str
    name: str
    duties: str
    skills: list[str]
    connectors: list[str]
    # 跨渠道白名单
    allowed_platforms: set[str]
    allowed_chats: dict[str, set[str]]   # platform -> chat_ids

# 任务接续
async def handle(msg: InboundMessage, agent: AgentIdentity):
    session_key = build_session_key(msg)
    task_state = await store.load_or_create(session_key, agent.agent_id)
    # 任务状态跨渠道保存，换平台时凭 task_state 继续
    result = await run_agent(agent, task_state, msg)
    await store.save(session_key, task_state)
```

**跨群分享需要审批**：

用户私聊 Agent 时，跨群分享需核对**来源群、接收方、内容**，选择「一次批准」或「永久批准」；长期授权可在权限页撤销。

> 这是在便利性与数据安全之间设边界。**跨渠道能力必须配跨渠道审批**，否则一个 Agent 就能把你的内部数据洗到任何一个群。

---

# 第 5 部分：工程必做项

## 5.1 幂等去重（三个平台通用）

**所有平台在网络异常时都会重复推送事件。**

```python
class IdempotencyStore:
    def __init__(self, redis_client, ttl_s: int = 3600):
        self.redis = redis_client
        self.ttl = ttl_s

    async def check_and_mark(self, platform: str, msg_id: str) -> bool:
        """返回 True 表示首次处理，False 表示重复"""
        key = f"idem:{platform}:{msg_id}"
        ok = await self.redis.set(key, "1", nx=True, ex=self.ttl)
        return bool(ok)
```

**为什么要紧**：一条重复的"创建订单"消息，可能变成两笔订单。**去重必须在 Adapter 层做，不能等到 Agent 层**——因为 Agent 层可能已经执行了副作用操作。

## 5.2 会话并发控制

企微明确限制：**用户跟同一个智能机器人最多同时有 3 条消息交互中**。

```python
class SessionConcurrencyGuard:
    MAX_CONCURRENT = 3   # 企微限制，飞书/钉钉可放宽

    async def acquire(self, session_key: str) -> bool:
        key = f"conc:{session_key}"
        count = await self.redis.incr(key)
        await self.redis.expire(key, 3600)
        if count > self.MAX_CONCURRENT:
            await self.redis.decr(key)
            return False
        return True
```

**超限的处理策略**（三选一）：
1. 排队等待（用户感知最好，但可能超时）
2. 合并到当前任务（适合连续追问）
3. 友好提示「你还有 N 个任务在处理中」

## 5.3 群聊 @ 提及处理

| 平台 | 行为 |
|------|------|
| 钉钉 | 群聊需 @机器人；私聊直接触发 |
| 企微 | 群聊需 @智能机器人；私聊直接触发 |
| 飞书 | `requireMention=true` 时群聊需 @ |

**关键**：群里 @ 的是一个人时，要**去掉 @ 前缀**再给模型，否则模型会把 "@张三" 当成任务内容的一部分。

```python
def strip_mention(content: str, bot_names: list[str]) -> str:
    for name in bot_names:
        content = re.sub(rf"@{re.escape(name)}\s*", "", content)
    return content.strip()
```

## 5.4 多模态输入处理

三个平台都支持多模态入站。处理流程：

```
平台附件 URL / media_id
  → Adapter 下载到临时目录（或走平台媒体 API）
  → 按类型分派：
     图片 → 视觉模型 / OCR
     文件 → 文档解析（复用 RAG 管道）
     语音 → ASR 转文字
  → 转成文本注入上下文
```

**注意**：钉钉的工具以**发送者身份**调用，所以通讯录用户信息读取权限同样是必需的。

## 5.5 版本发布检查（钉钉踩坑最多的地方）

**配置变更必须走版本发布才上线**。建议在 CI 里加一个检查：

```python
def check_release_state(platform: str, app_id: str) -> bool:
    """确认应用已发布到 RELEASE 且机器人状态正常"""
    info = get_app_info(app_id)
    if info.status != "RELEASE":
        raise ConfigError(f"{platform} 应用未发布到 RELEASE，配置不会生效")
    if info.robot_status == "OFFLINE":
        raise ConfigError(f"{platform} 机器人已停用")
    if info.robot_status == "UNCONFIGURED":
        raise ConfigError(f"{platform} 机器人未配置")
    return True
```

## 5.6 密钥管理

| 平台 | 密钥 | 注意事项 |
|------|------|---------|
| 钉钉 | AppKey / AppSecret | **只在创建时显示一次**，重置后旧密钥立即失效 |
| 企微 | Token / EncodingAESKey / BotID / Secret | 妥善保管，切勿泄露 |
| 企微 | StreamSecret | **有效期 2 小时**，需自动续期 |
| 飞书 | App ID / App Secret | 不要发群里、不要截图公开 |

**通用原则**：
- 用环境变量或密钥管理服务，**不进代码仓库**
- 企微 StreamSecret 要写**自动续期逻辑**（2 小时过期）
- 定期轮换，且轮换后能自动热更新

---

# 第 6 部分：安全与权限

## 6.1 权限申请的三档模型

| 档位 | 权限范围 | 适用 |
|------|---------|------|
| **只读** | 消息读、通讯录读、知识库读 | 问答型 Agent |
| **写入** | + 发消息、推卡片 | 需要回话和推送 |
| **高危** | + 审批确认、调用写操作工具 | 能改业务数据的 Agent |

> **最小权限原则在 IM 场景同样适用**：只需要发消息的就别开通讯录读取。给 Agent 的权限越大，出事半径越大。

## 6.2 身份映射：平台 user_id → 企业身份

三个平台的 user_id 格式完全不同，必须映射到统一的员工身份：

| 平台 | 用户标识 | 说明 |
|------|---------|------|
| 钉钉 | userid | 企业内唯一 |
| 企微 | userid | 企业内唯一 |
| 飞书 | open_id / union_id | open_id 按应用隔离；union_id 按开发者隔离 |

```python
class IdentityResolver:
    """把平台 user_id 映射到企业统一身份"""

    async def resolve(self, platform: str, platform_user_id: str) -> EmployeeIdentity:
        # 优先查映射表
        mapping = await self.mapping_store.get(platform, platform_user_id)
        if mapping:
            return mapping
        # 回退：调平台通讯录 API 拿 userid + 部门
        profile = await self.directory_client.fetch(platform, platform_user_id)
        identity = EmployeeIdentity(
            employee_id=profile.employee_no,
            name=profile.name,
            department=profile.dept_path,
            roles=profile.roles,
            platform_ids={platform: platform_user_id},
        )
        await self.mapping_store.save(platform, platform_user_id, identity)
        return identity
```

**这一步的价值**：Agent 内部的权限判断（能不能看这个工单、能不能批这笔退款）必须基于**企业身份**，而不是平台的 user_id。否则每个平台都要重写一遍权限逻辑。

## 6.3 群级访问控制

```python
class ChatAccessPolicy:
    """群白名单 + 群内角色限制"""

    ALLOWED_CHATS: set[str] = set()      # 生产环境必须配置
    PRIVILEGED_CHATS: set[str] = set()   # 敏感操作仅在这些群允许

    def can_respond(self, ctx: MessageContext) -> bool:
        if ctx.chat_type == ChatType.SINGLE:
            return True
        return ctx.chat_id in self.ALLOWED_CHATS

    def can_execute_sensitive(self, ctx: MessageContext) -> bool:
        return ctx.chat_id in self.PRIVILEGED_CHATS
```

**默认拒绝**：`ALLOWED_CHATS` 为空时，群消息全部忽略。这比"默认允许 + 黑名单"安全得多。

## 6.4 敏感信息在 IM 中的暴露

IM 是**全员可见**的通道，比内部系统更容易泄密。

| 防护 | 做法 |
|------|------|
| 卡片分级 | 不同敏感级的数据用不同权限的卡片 |
| 字段脱敏 | 在 Adapter 层做，不要让模型决定脱敏 |
| 私聊优先 | 敏感结果默认私发本人，不发群 |
| 禁止转发 | 卡片带不可转发标记（平台支持时） |
| 内容外发检测 | 出站消息扫描敏感关键词 |

> **原则：脱敏在 Adapter 层做，不在 Agent 层做。** Agent 可能被提示注入影响，Adapter 是确定性的代码路径。

---

# 第 7 部分：会话与上下文映射

## 7.1 会话映射表

```python
class SessionMapper:
    """
    平台会话 → Agent 会话
    群聊：每个群独立会话，互不干扰
    私聊：同一用户跨消息共享会话
    """

    def key_for(self, msg: InboundMessage) -> str:
        if msg.chat_type == ChatType.SINGLE:
            return f"{msg.platform}:user:{msg.user_id}"
        return f"{msg.platform}:chat:{msg.chat_id}"

    async def load_context(self, key: str) -> list[dict]:
        # 群聊保留窗口更短（人群杂、话题散），私聊可长
        window = 20 if ":chat:" in key else 50
        return await self.store.tail(key, window)
```

**群聊窗口更短是刻意的**：群里话题跳跃快，长历史反而是噪声。私聊对话连贯，可以留更多。

## 7.2 引用消息溯源

三个平台都支持引用消息。引用能提供关键上下文——用户 @机器人 引用一条报错日志问"这是什么问题"。

```python
if msg.reply_to_msg_id:
    original = await self.message_store.get(msg.platform, msg.reply_to_msg_id)
    context_snippets.append(f"用户引用的原消息：{original.text}")
```

## 7.3 记忆与会话的边界

| 类型 | 作用域 | 存储 |
|------|-------|------|
| 工作记忆 | 单次会话 | 上下文窗口 |
| 情景记忆 | 平台+会话 | 轨迹库 |
| 语义记忆 | 企业级 | 向量库（跨平台共享） |
| 程序记忆 | Agent 级 | 技能注册表 |

**语义记忆跨平台共享是「统一 Agent 底座」的价值所在**——在飞书学到的东西，在钉钉也能用。

---

# 第 8 部分：代码骨架

## 8.1 项目结构

```
im_gateway/
├── adapters/
│   ├── base.py              # PlatformAdapter ABC + 数据结构
│   ├── dingtalk.py          # Stream 模式
│   ├── wecom.py             # WS 长连接 + Webhook 两种
│   ├── wecom_webhook.py     # Webhook 模式（含加解密）
│   └── feishu.py            # WS 长连接
├── core/
│   ├── router.py            # 会话路由 + 并发控制
│   ├── identity.py          # 平台 user_id → 企业身份
│   ├── policy.py            # 群白名单 + 权限
│   ├── idempotency.py       # 幂等去重
│   └── stream.py            # 统一流式会话
├── cards/
│   ├── spec.py              # CardSpec 数据结构
│   └── renderer.py          # CardSpec → 各平台格式
├── agent_bridge/
│   ├── bridge.py            # 调 Agent harness
│   ├── hitl.py              # 卡片审批挂起/恢复
│   └── trace.py             # 链路追踪（跨平台统一 trace_id）
└── push/
    ├── queue.py             # 主动推送队列
    ├── throttle.py          # 频控
    └── schedule.py          # 定时任务
```

## 8.2 核心：统一流式会话

```python
class StreamSession:
    """把三个平台流式语义差异封装的统一会话"""

    def __init__(self, adapter: PlatformAdapter, ctx: MessageContext, stream_key: str):
        self.adapter = adapter
        self.ctx = ctx
        self.stream_key = stream_key
        self.buffer = ""
        self.deadline = time.time() + adapter.capabilities().stream_timeout_s
        self.sent_any = False

    async def write(self, delta: str) -> None:
        self.buffer += delta
        # 企微 content 必须传全量；钉钉/飞书由 Adapter 内部决定传法
        await self.adapter.update_stream(self.stream_key, self.buffer, finished=False)
        self.sent_any = True

    async def finish(self) -> None:
        remaining = self.deadline - time.time()
        if remaining < 15:
            # 临近红线，强制收尾
            await self.adapter.update_stream(self.stream_key, self.buffer, finished=True)
            return
        await self.adapter.update_stream(self.stream_key, self.buffer, finished=True)


class UnifiedStreamManager:
    """按平台能力降级：支持流式则流式，否则一次性返回"""

    async def run(self, adapter: PlatformAdapter, ctx: MessageContext,
                  generator: AsyncIterator[str]) -> str:
        caps = adapter.capabilities()
        if not caps.streaming:
            chunks = []
            async for c in generator:
                chunks.append(c)
            text = "".join(chunks)
            await adapter.send(OutboundMessage(text=text, markdown=text), ctx)
            return text

        # 预建流式卡片
        stream_key = await adapter.open_stream(ctx)
        session = StreamSession(adapter, ctx, stream_key)
        try:
            async for chunk in generator:
                await session.write(chunk)
        finally:
            await session.finish()
        return session.buffer
```

## 8.3 企微 Adapter 骨架

```python
class WeComAdapter(PlatformAdapter):
    platform = "wecom"

    def __init__(self, bot_id: str, secret: str, client: WeComClient):
        self.bot_id = bot_id
        self.secret = secret
        self.client = client
        self._streams: dict[str, str] = {}   # stream_id → chat_id

    async def connect(self) -> None:
        await self.client.start_ws(
            bot_id=self.bot_id,
            secret=self.secret,
            on_message=self._handle_raw,
            heartbeat_interval=30,          # 官方建议 30 秒
        )

    async def _handle_raw(self, frame: dict) -> None:
        # 幂等去重在 Adapter 层
        msg_id = frame.get("msgid")
        if not await self.idem.check_and_mark(self.platform, msg_id):
            return
        # 归一化
        msg = InboundMessage(
            platform=self.platform,
            msg_id=msg_id,
            chat_id=frame.get("chatid", ""),
            chat_type=ChatType(frame.get("chattype", "single")),
            user_id=frame.get("from", {}).get("userid", ""),
            msg_type=self._map_type(frame.get("msgtype")),
            content=strip_mention(self._extract_text(frame), self.bot_names),
            raw=frame,
        )
        await self.inbound_queue.put(msg)

    async def update_stream(self, stream_key: str, text: str, finished: bool) -> None:
        """注意：企微 content 是全量，不是增量"""
        await self.client.send({
            "cmd": "aibot_respond_msg",
            "headers": {"req_id": new_req_id()},
            "body": {
                "msgtype": "stream",
                "stream": {
                    "id": stream_key,
                    "finish": finished,
                    "content": text,     # 全量！
                },
            },
        })

    async def push_card(self, card: CardSpec, ctx: MessageContext) -> str:
        payload = render_wecom_template_card(card)
        resp = await self.client.send(payload)
        return resp.get("card_id", "")

    def capabilities(self) -> Capabilities:
        return Capabilities(
            streaming=True,
            interactive_card=True,
            proactive_push=True,
            multimodal_input=True,
            max_content_bytes=20480,   # 企微硬限制
            stream_timeout_s=600,       # 10 分钟红线
        )
```

## 8.4 飞书 Adapter 骨架

```python
class FeishuAdapter(PlatformAdapter):
    platform = "feishu"

    async def _handle_event(self, event: dict) -> None:
        # 飞书事件去重：event_id
        event_id = event.get("event_id")
        if not await self.idem.check_and_mark(self.platform, event_id):
            return
        message = event["event"]["message"]
        # 确定性路由：回复始终返回飞书
        msg = InboundMessage(
            platform=self.platform,
            msg_id=message["message_id"],
            chat_id=message["chat_id"],
            chat_type=ChatType("group" if message["chat_type"] == "group" else "single"),
            user_id=event["event"]["sender"]["sender_id"]["open_id"],
            msg_type=self._map_type(message["message_type"]),
            content=self._extract_text(message),
            raw=event,
        )
        await self.inbound_queue.put(msg)

    async def update_stream(self, stream_key: str, text: str, finished: bool) -> None:
        # CardKit：更新流式卡片的元素序列
        await self.client.card.update_elements(stream_key, [{"tag": "markdown", "content": text}])

    async def push_card(self, card: CardSpec, ctx: MessageContext) -> str:
        return await self.client.card.create(render_feishu_card(card))
```

## 8.5 HITL 挂起与恢复

```python
class HITLBroker:
    """Agent 执行到需要审批的节点时挂起，等待卡片回调"""

    def __init__(self, redis_client):
        self.redis = redis_client

    async def request(self, agent_ctx: AgentContext, card: CardSpec,
                      meta: dict) -> str:
        """返回 action_id"""
        action_id = new_uuid()
        await self.redis.setex(
            f"hitl:{action_id}", 3600,
            json.dumps({"meta": meta, "session_key": agent_ctx.session_key,
                        "trace_id": agent_ctx.trace_id}),
        )
        card.stream_key = action_id
        await agent_ctx.adapter.push_card(card, agent_ctx.msg_ctx)
        return action_id

    async def resolve(self, action_id: str, user_id: str, approved: bool) -> dict:
        raw = await self.redis.getdel(f"hitl:{action_id}")
        if raw is None:
            return {"status": "expired"}
        data = json.loads(raw)
        # 权限与职责分离校验（见 4.3）
        if not can_approve(data["meta"], user_id):
            return {"status": "forbidden"}
        return {"status": "resolved", "approved": approved, **data}

    async def wait(self, action_id: str, timeout_s: int = 600) -> dict:
        """Agent 侧阻塞等待，超时则走降级路径"""
        deadline = time.time() + timeout_s
        while time.time() < deadline:
            result = await self.resolve_pending(action_id)
            if result:
                return result
            await asyncio.sleep(1)
        return {"status": "timeout", "approved": False}
```

**注意**：HITL 挂起会占住 Agent 的执行槽位。生产上要么异步化（挂起后释放 worker，回调时恢复），要么给 HITL 单独的 worker 池。

## 8.6 主动推送队列

```python
class PushQueue:
    """统一推送队列，带频控、免打扰、失败重试"""

    async def enqueue(self, adapter: PlatformAdapter, target_chat_id: str,
                      card: CardSpec, priority: int = 5,
                      not_before: Optional[datetime] = None):
        job = PushJob(
            adapter=adapter, target_chat_id=target_chat_id, card=card,
            priority=priority, not_before=not_before,
            throttle_key=f"{adapter.platform}:{target_chat_id}:{card.title}",
        )
        await self.queue.push(job)

    async def _worker(self):
        while True:
            job = await self.queue.pop()
            # 频控：同 key 在窗口期内只发一次
            if await self.throttle.is_throttled(job.throttle_key, window_s=300):
                continue
            # 免打扰：夜间静默
            if is_quiet_hours():
                await self.queue.requeue(job, delay=until_morning())
                continue
            try:
                await job.adapter.push_card(job.card,
                                            MessageContext(target_chat_id=job.target_chat_id))
                await self.throttle.mark(job.throttle_key, window_s=300)
            except Exception as e:
                await self.queue.retry(job, backoff=exponential_backoff(job.retries))
                if job.retries > 5:
                    await self.dead_letter.put(job)
```

---

# 第 9 部分：排障手册

## 9.1 通用排查顺序

```
1. 消息根本没到服务端？
   → 检查长连接是否在线 / Webhook URL 是否可达
   → 看平台侧应用状态
2. 到了但被过滤掉？
   → 检查群白名单、requireMention、dmPolicy
   → 检查幂等去重是否误判（同一 msgid 已处理）
3. Agent 有响应但用户看不到？
   → 检查出站发送权限、限流、卡片渲染失败
4. 响应慢？
   → 看 Trace：LLM 推理耗时 vs 平台 API 耗时
5. 流式卡住不动？
   → 检查 stream.id 生命周期、是否已 finish、是否超时
```

## 9.2 平台专属问题

| 平台 | 症状 | 原因 | 解法 |
|------|------|------|------|
| 钉钉 | 配了权限还报错 | 版本未发布到 RELEASE | version create → publish |
| 钉钉 | 机器人搜不到 | 同上 | 同上 |
| 钉钉 | robotStatus=OFFLINE | 已停用 | robot enable |
| 钉钉 | AppSecret 失效 | 重置过 | 重新获取并热更新配置 |
| 企微 | 长连接连上又被踢 | 单连接限制，新连接踢旧连接 | 主备选举，不能多副本直连 |
| 企微 | 流式显示错乱 | 误把 content 当增量传 | content 必须传全量 |
| 企微 | 流式 10 分钟后断 | 未 finish | 主动 finish 或分段发 |
| 企微 | StreamSecret 过期 | 2 小时有效期 | 写自动续期逻辑 |
| 企微 | 消息重复执行 | 未做幂等去重 | 按 msgid 去重 |
| 飞书 | 收不到消息 | 用了群机器人 Webhook | 改用自建应用 + 事件订阅 |
| 飞书 | 群里 Agent 一直插话 | groupPolicy=open | 改 allowlist + requireMention=true |
| 飞书 | 事件重复处理 | 网络原因重复推送 | 按 event_id 去重 |

## 9.3 关键调试动作

| 动作 | 目的 |
|------|------|
| 打印归一化后的 `InboundMessage` | 确认 Adapter 解析正确 |
| 打印 Trace 树 | 区分是平台耗时还是模型耗时 |
| 单独测出站发送 | 排除权限/限流问题 |
| 打印卡片渲染结果 | 确认 JSON 结构符合平台 schema |
| 检查幂等存储 | 怀疑丢消息时看是不是被去重误杀 |

---

# 第 10 部分：落地路线

## 10.1 三阶段

| 阶段 | 目标 | 范围 | 周期 |
|------|------|------|------|
| **P0 单平台跑通** | 一个平台（选内部用得最多的）完成收发闭环 | 文本消息 + 流式回复 + 幂等去重 | 1–2 周 |
| **P1 交互与安全补齐** | 卡片审批、主动推送、权限映射、群白名单 | HITL + 推送队列 + 身份解析 | 2–4 周 |
| **P2 多平台统一** | Adapter 抽象层落地，接入第二、三个平台 | 统一接口 + 跨渠道会话 + 一致性验证 | 4–6 周 |

## 10.2 选第一个平台的判断依据

| 条件 | 选谁 |
|------|------|
| 公司内部用得最多 | 那个 |
| 已有 API 网关要统一审计 | 企微（Webhook）或飞书（回调模式） |
| 内网部署无公网 IP | 钉钉 Stream 或企微长连接 |
| 需要成熟的流式打字机效果 | 企微智能机器人 |
| 需要富卡片 + open_id 隔离 | 飞书 |
| 已经在用某个平台的生态 | 那个（迁移成本最低） |

## 10.3 上线检查清单

```
□ 幂等去重已实现（按平台 msgid / event_id）
□ 群白名单已配置（生产环境 groupPolicy=allowlist）
□ requireMention 已开启
□ 密钥全部走环境变量，无一进代码仓库
□ 企微 StreamSecret 自动续期已实现
□ 卡片审批有权限校验 + 职责分离 + 时效校验
□ 主动推送有频控 + 免打扰 + 死信队列
□ 平台 user_id → 企业身份映射已完成
□ 敏感数据脱敏在 Adapter 层
□ Trace 跨平台统一 trace_id，能串起「IM 消息 → Agent → 工具调用」
□ 钉钉类平台已确认应用发布到 RELEASE
□ 限流策略已按平台配置（企微 30 条/分钟、1000 条/小时）
```

---

# 附录

## A.1 数据来源与可信度

| 来源 | 关键信息 | 可信度 |
|------|---------|--------|
| 钉钉开放平台官方文档 | Stream 模式、三项必备权限、机器人状态排查、CLI 指南 | ★★★★★ |
| 企业微信开发者中心 (2026-10-10 更新) | 智能机器人接收消息、流式消息 10 分钟红线、content 全量、msgid 排重 | ★★★★★ |
| 企业微信开发者中心 | 长连接模式回包格式、aibot_respond_msg 模板卡片 | ★★★★★ |
| 飞书开放平台 / 官方内容 | 飞书智能体应用创建流程、WS 长连接配置 | ★★★★★ |
| 飞书渠道接入实践文章 | 三层模型（群机器人/自建应用/事件订阅）、事件去重 | ★★★★ |
| 阿里云 AgentRun 文档 | 钉钉接入完整流程、三项权限缺一不可 | ★★★★ |
| AgentScope 钉钉渠道文档 | 交互式卡片确认、流式回复、多模态、主动发送 | ★★★★ |
| 企业微信 × AI 对接实战 | 两种 API 模式对照、长连接限制、10 分钟硬限制 | ★★★★ |
| openJiuwen Hyper-Agent 架构 | 跨渠道接力、Persistent Agent 身份与会话解耦、跨群分享审批 | ★★★★ |
| WorkBuddy 企业版发布 | 企业微信融合、跨渠道协同、可观测中心四维度 | ★★★★ |
| 智谱 / 腾讯云社区文章 | 三平台接入流程的第三方整理 | ★★★ |

## A.2 需要标注的保留意见

| 项 | 说明 |
|---|------|
| **企微流式超时** | 官方文档两处分别写 6 分钟和 10 分钟（Webhook 刷新 6min / 长连接 10min），实现时按两者分别处理，长连接按 10 分钟、Webhook 按 6 分钟 |
| **企微长连接是否 GA** | 长连接能力在官方文档已公开，但企业大规模生产采用的公开案例有限 |
| **A2A / 跨 Agent 协议** | 截至 2026-11 企业采用度仍有限 |
| **流式卡片字段名** | 三平台卡片 JSON 结构随版本变化，本文以「结构示意」呈现，具体字段以各平台最新文档为准 |
| **限流数值** | 企微 30 条/分钟、1000 条/小时为官方文档口径；飞书/钉钉限流按应用维度配置，具体值以控制台为准 |
| **示例代码** | 为架构示意，非可直接投产代码；生产实现需补完整鉴权、重试、监控 |

## A.3 相关文档

| 文档 | 位置 |
|------|------|
| AI_Agent研发技术架构 | `outputs/ai-enterprise/AI_Agent研发技术架构.md` |
| Agent工程速查表 | `outputs/ai-enterprise/Agent工程速查表.md` |
| AI企业赋能落地手册 | `outputs/ai-enterprise/AI企业赋能落地手册.md` |
| 落地速查卡 | `outputs/ai-enterprise/速查卡.md` |
