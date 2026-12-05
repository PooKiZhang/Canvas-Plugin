# InUX Canvas 插件与技能开发协议规范（V1）

> 本文档面向开发者与 AI 编程助手。严格遵循本规范编写的文件，可直接被 InUX Canvas 客户端的「官方商城」「从 GitHub 导入」和「本地上传」自动识别、安装与更新。

---

## 一、两类扩展的区分与目录约定

一个仓库可同时包含两类扩展，放在不同目录中：

| 类型 | 目录 | 识别入口文件 | 安装后生效位置 |
| --- | --- | --- | --- |
| 服务商插件（`provider`） | `providers/<plugin-id>/` | `provider-plugin.json` | 设置 → 渠道与模型 |
| AI 技能（`skill`） | `skills/<skill-id>/` | `SKILL.md` | Copilot 技能中心 |

---

## 二、服务商插件协议（`provider-plugin.json`）

### 2.1 完整字段说明

```json
{
  "schemaVersion": 1,
  "kind": "provider",
  "id": "volcengine-ark",
  "name": "火山方舟",
  "version": "1.0.0",
  "author": "InUx 官方",
  "icon": "doubao",
  "description": "一句话说明该服务商提供的模型能力。",
  "defaultBaseUrl": "https://ark.cn-beijing.volces.com",
  "regions": [
    {
      "id": "cn-beijing",
      "label": "华北 2（北京）",
      "baseUrl": "https://ark.cn-beijing.volces.com"
    }
  ],
  "catalogProfile": "volcengine",
  "protocol": "volcengine",
  "auth": {
    "type": "bearer",
    "label": "火山方舟 API Key",
    "placeholder": "粘贴服务商控制台的 API Key",
    "helpUrl": "https://console.volcengine.com/ark"
  },
  "capabilities": ["text", "image", "video"],
  "protocolProfileIds": {
    "text": "volcengine-ark-chat",
    "image": "volcengine-ark-seedream-v3",
    "video": "volcengine-ark-seedance-2"
  },
  "bundledProtocols": [
    "protocols/custom-image-v2.json"
  ],
  "routeRules": [
    {
      "match": ["embedding", "rerank", "seed3d", "seed-audio"],
      "action": "skip"
    },
    {
      "match": ["seedream"],
      "categories": ["image"],
      "capability": "image",
      "protocolProfileId": "volcengine-ark-seedream-v3",
      "icon": "doubao"
    }
  ],
  "unsupportedNotices": [
    "可在此向用户说明哪些高级能力暂未在当前画布中开放。"
  ],
  "presetModels": [
    {
      "upstreamModelId": "doubao-seed-2-1-pro-260915",
      "displayName": "Doubao Seed 2.1 Pro",
      "capability": "text",
      "protocolProfileId": "volcengine-ark-chat",
      "icon": "doubao",
      "description": "模型能力简介。",
      "recommended": true,
      "presetHint": "doubao-seed-2-1-pro",
      "textOverrides": {
        "contextWindowTokens": 1048576,
        "maxOutputTokens": 65536
      },
      "tags": [
        { "text": "推荐", "color": "purple" }
      ]
    }
  ]
}
```

### 2.2 必填与约束规则

1. **`id`**：2–64 位小写字母、数字、点或短横线（正则 `^[a-z0-9][a-z0-9._-]{1,63}$`），全局唯一，需与所在目录名一致。
2. **`version`**：采用语义化版本号（如 `1.0.0`、`1.1.0`）。客户端据此判断商城是否有新版本可更新。
3. **`defaultBaseUrl`**：必须以 `http://` 或 `https://` 开头，末尾不要带多余斜杠。
4. **`catalogProfile`**（决定如何调用服务商的模型列表接口）：
   可选值：`openai` | `gemini` | `apimart` | `volcengine` | `runninghub` | `jimeng` | `minimax` | `rightcode` | `none`。
5. **`icon`**（模型与服务商 Logo）：
   可选内置值：`auto` | `openai` | `gemini` | `claude` | `deepseek` | `grok` | `qwen` | `doubao` | `minimax` | `flux` | `kling` | `generic`。
6. **`capabilities`**：数组，元素从 `text`、`image`、`video`、`audio` 中选择。
7. **`tags[].color`**：可选值 `purple` | `blue` | `green` | `orange` | `red` | `cyan` | `pink` | `gray` | `yellow` | `geekblue` | `gold` | `lime` | `magenta` | `volcano`，单个模型最多 5 个标签，每个标签 1–12 字。
8. **`routeRules`**（拉取在线模型列表时的自动分类与协议匹配规则，按顺序命中第一条）：
   * `match`：模型 ID 子串列表（忽略大小写）；
   * `categories`：可选，上游目录返回的分类名（如 `chat`、`image`、`video`）；
   * `action: "skip"`：表示该类模型（如 embedding / 3D / 语音识别等）不自动归类，标为待配置；
   * 否则需提供 `capability`、`protocolProfileId`、`icon`。
9. **`bundledProtocols`**（可选，字符串数组）：
   * 声明随本服务商插件一并分发的专属协议包相对路径（相对于 `providers/<id>/` 目录），例如 `["protocols/apimart-image-v2.json", "protocols/apimart-video-v2.json"]`；支持纯 JSON 声明式协议清单（`apiVersion: "yingce.plugin/v2"`）或 `.yingce-plugin` 压缩包；
   * 完整的声明式协议编写规范（DSL 表达式、图像精确像素预设表 `size.presets`、视频合同约束与超集规则）请务必同步阅读 **[PROTOCOL_SPEC.md](PROTOCOL_SPEC.md)**；
   * 客户端安装或更新服务商插件时会自动先安装这些附属协议并热重载进协议库，再完成模型适配；卸载时会自动清理不再被其他渠道使用的附属协议；
   * 专属协议 ID 请使用带版本或命名空间的新 ID（如 `apimart-image-v2`），避免与客户端内置或历史旧配置 ID 重名。

### 2.3 InUX 客户端常用内置 `protocolProfileId` 参考

制作新服务商插件时，可直接复用客户端已内置的新版声明式（`reference`）协议 ID：

* **文本对话（`text`）**：
  * `chat-completion`（标准 OpenAI Chat Completions）
  * `openai-response`（OpenAI Responses API）
  * `claude-api`（Anthropic Claude Messages API）
  * `reference:gemini-generate-content`（Google Gemini generateContent）
  * `volcengine-ark-chat`（火山方舟 Chat API v3）
  * `deepseek-chat`、`kimi-chat`、`zhipu-glm-chat`、`dashscope-qwen-native`、`minimax-text-native`、`xai-grok-chat`、`openrouter-chat`
* **图片生成（`image`）**：
  * `openai-image`（标准 OpenAI Images）
  * `gemini-image`（Google Gemini 图像）
  * `volcengine-ark-seedream-v3`（火山方舟 Seedream 5.5 / 5.0 / 4.x）
  * `bfl-flux`、`kling-image`、`minimax-image`、`reference:dashscope-wanx-image`、`dashscope-qwen-image`、`zhipu-cogview`
* **视频生成（`video`）**：
  * `newapi`（OpenAI Videos / Sora）
  * `reference:gemini-veo`（Google Gemini Veo）
  * `volcengine-ark-seedance-2`（火山方舟 Seedance 2.5 / 2.0）
  * `kling-video`、`reference:minimax-video`、`dashscope-wan-video`、`dashscope-wan3-video`、`vidu-video`、`runway-video`、`luma-dream-machine`

---

## 三、AI 技能协议（`SKILL.md`）

在 `skills/<skill-id>/` 下创建 `SKILL.md`，顶部使用 YAML Frontmatter 声明元数据，正文写给 Copilot 的执行指令：

```markdown
---
name: 技能名称
description: 一句话说明这个技能能做什么
category: 影视分镜
version: 1.0.0
---

# 技能名称

在这里写清楚 AI 需要遵循的步骤、输出格式和注意事项。
```

技能目录下也可以附带 `references/`、`templates/` 等参考文档，客户端导入时会自动一并打包保存。

---

## 四、商城索引协议（`registry.json`）

仓库根目录的 `registry.json` 是官方商城总目录。新增插件或升级版本后，**务必同步更新此文件**：

```json
{
  "registryVersion": 1,
  "name": "InUX Canvas 官方插件与技能商城",
  "repo": "PooKiZhang/Canvas-Plugin",
  "updatedAt": "2026-12-05T12:00:00Z",
  "items": [
    {
      "id": "volcengine-ark",
      "kind": "provider",
      "name": "火山方舟",
      "version": "1.0.0",
      "author": "InUx 官方",
      "icon": "doubao",
      "description": "一站式接入火山方舟对话、Seedream 图像与 Seedance 视频模型。",
      "capabilities": ["text", "image", "video"],
      "path": "providers/volcengine-ark",
      "manifestPath": "providers/volcengine-ark/provider-plugin.json",
      "releaseNotes": "首版上线。"
    },
    {
      "id": "storyboard-director",
      "kind": "skill",
      "name": "影视分镜导演助手",
      "version": "1.0.0",
      "author": "InUx 官方",
      "category": "影视分镜",
      "description": "将故事梗概拆解为带景别、运镜和画面提示词的专业分镜表。",
      "path": "skills/storyboard-director",
      "releaseNotes": "首版上线。"
    }
  ]
}
```

### 发布 / 更新检查清单
1. 服务商插件：`providers/<id>/provider-plugin.json` 合法且 `id` 与目录名一致；
2. AI 技能：`skills/<id>/SKILL.md` 包含有效的 `name` 与 `description`；
3. `registry.json` 中的 `version` 与插件清单一致，更新版本时递增版本号（如 `1.0.0` → `1.1.0`）并写明 `releaseNotes`；
4. 绝不在仓库任何文件中写入真实 API Key 或私密凭据。
