# InUX Canvas 官方插件与技能仓库（Canvas-Plugin）

本仓库是 **InUX Canvas（流光 AI）** 的官方插件与技能商城数据源，同时存放两类可扩展内容：

* `providers/`：**服务商插件**（`provider-plugin.json`）—— 封装服务商默认地址、鉴权方式、模型路由与官方能力预设，安装后自动出现在「设置 → 渠道与模型」，用户只需填写 API Key 即可一键拉取并自动适配模型。
* `skills/`：**AI 技能**（`SKILL.md`）—— 封装可复用的创作工作流、提示词规范与专业助手，安装后自动出现在 Copilot 技能列表中。

## 目录结构

```text
Canvas-Plugin/
├── README.md                              # 本说明文档
├── PLUGIN_SPEC.md                         # 插件与技能编写协议规范（给开发者与 AI 阅读）
├── registry.json                          # 官方商城总目录索引（客户端自动读取此文件）
├── providers/
│   └── volcengine-ark/
│       └── provider-plugin.json           # 示例：火山方舟服务商插件
└── skills/
    └── storyboard-director/
        └── SKILL.md                       # 示例：影视分镜导演助手技能
```

## 用 AI 快速制作新插件或技能

只需把本仓库的 `PLUGIN_SPEC.md` 交给任意 AI（Claude / Gemini / DeepSeek / Codex 等），并告诉它：

> 请先阅读 `PLUGIN_SPEC.md` 和 `providers/volcengine-ark/provider-plugin.json`，按规范帮我新增一个「XXX（如 OpenAI / Gemini / MiniMax）」的服务商插件，并同步更新 `registry.json`。

提交并推送到本仓库后，所有 InUX Canvas 客户端点击 **「插件与技能 → 官方商城 → 刷新」** 即可直接看到并一键安装或更新，无需重新下载客户端。
