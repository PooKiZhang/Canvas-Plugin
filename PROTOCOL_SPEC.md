# InUX Canvas 声明式协议插件编写规范（`yingce.plugin/v2`）

> 本文档面向开发者与 AI 编程助手，用于编写随服务商插件一起分发的专属模型协议（放在 `providers/<plugin-id>/protocols/*.json`，并在 `provider-plugin.json` 的 `bundledProtocols` 中声明）。严格遵循本规范编写的协议包，无需修改客户端代码即可被 InUX Canvas 自动安装、热重载与精准渲染参数面板。

---

## 一、什么时候需要编写专属协议？

- 如果服务商接口与 InUX 客户端已内置的通用协议完全一致（见 [PLUGIN_SPEC.md](PLUGIN_SPEC.md) 第 2.3 节，如 `chat-completion`、`claude-api`、`openai-response`、`reference:gemini-generate-content`），**直接复用内置 ID**，不需要写新协议。
- 如果服务商有**专属请求结构或异步任务轮询机制**（例如 APImart 的 `POST /v1/images/generations` → `GET /v1/tasks/{task_id}`），则在 `providers/<plugin-id>/protocols/` 下编写纯 JSON 声明式协议文件，并在 `provider-plugin.json` 中通过 `bundledProtocols` 引用：

```json
"bundledProtocols": [
  "protocols/apimart-image-v2.json",
  "protocols/apimart-video-v2.json"
]
```

> [!IMPORTANT]
> **ID 命名避坑**：协议 `id` 与 `contributes.providers[].id` 必须**避开客户端内置协议和历史旧配置 ID**（例如 `apimart-images`、`apimart-video`、`openai-images`、`anthropic-messages` 等）。推荐采用 `<服务商>-<能力>-v2` 格式（如 `apimart-image-v2`、`apimart-video-v2`）。

---

## 二、协议清单顶层结构（`*.json`）

```json
{
  "apiVersion": "yingce.plugin/v2",
  "id": "apimart-image-v2",
  "name": "APImart 异步图像生成协议 (v2)",
  "version": "2.0.0",
  "author": "InUx 官方",
  "description": "一句话说明该协议覆盖的接口与模型系列。",
  "documentation": "# 接口说明\n\n支持 Markdown，展示在客户端协议详情页。",
  "permissions": ["generation.run", "media.read"],
  "configuration": {
    "fields": [
      {
        "name": "apiKey",
        "type": "secret",
        "label": "API Key",
        "required": true
      }
    ]
  },
  "contributes": {
    "providers": [
      {
        "id": "apimart-image-v2",
        "label": "APImart 异步图像生成 (v2)",
        "capabilities": ["image"],
        "scopes": ["admin.system-channel", "user.custom-channel", "canvas", "creation", "agent"],
        "baseUrl": "https://api.apimart.ai",
        "requiresPublicMediaUrls": false,
        "auth": { "type": "bearer", "field": "apiKey" },
        "parameters": [],
        "editorDefaults": {},
        "modelPresets": [],
        "create": {},
        "poll": {},
        "response": {}
      }
    ]
  }
}
```

关键字段说明：
- `capabilities`：数组，单协议通常填一项：`["text"]`、`["image"]`、`["video"]` 或 `["audio"]`。
- `requiresPublicMediaUrls`：
  - `false`：上游支持直接传 `data:image/...;base64,...` Data URI（画布本地图可直接提交，推荐能支持时设为 `false`）；
  - `true`：上游仅支持公网可访问 URL（多数视频接口如此）。
- `auth`：常见为 `{ "type": "bearer", "field": "apiKey" }`。

---

## 三、请求、轮询与响应提取（DSL 表达式）

### 3.1 `create` / `poll` / `cancel`

- **同步接口**（如文生图直接返回结果）：只写 `create` 与 `response`，不写 `poll`。
- **异步任务接口**：同时写 `create`、`poll`（可选 `cancel`），`poll.path` 中用 `{{taskId}}` 占位：

```json
"create": {
  "method": "POST",
  "path": "/v1/images/generations",
  "contentType": "application/json",
  "body": {
    "model": { "$ref": "request.model" },
    "prompt": { "$omitEmpty": { "$ref": "request.prompt" } },
    "n": { "$omitEmpty": { "$toInt": { "$ref": "request.imageCount" } } },
    "size": { "$omitEmpty": { "$coalesce": [{ "$ref": "request.aspectRatio" }, { "$ref": "request.size" }] } },
    "resolution": { "$omitEmpty": { "$lower": { "$ref": "request.resolution" } } },
    "image_urls": {
      "$omitEmpty": {
        "$map": {
          "from": { "$ref": "request.images" },
          "as": "media",
          "in": { "$ref": "media.value" }
        }
      }
    }
  }
},
"poll": {
  "method": "GET",
  "path": "/v1/tasks/{{taskId}}?language=zh",
  "contentType": "application/json"
}
```

### 3.2 `response` 提取规则

`response` 会在**提交响应**和**每次轮询响应**上分别求值，建议用 `$coalesce` 兼容两种返回结构：

```json
"response": {
  "taskId": {
    "$coalesce": [
      { "$ref": "response.data.0.task_id" },
      { "$ref": "response.data.id" },
      { "$ref": "response.task_id" },
      { "$ref": "response.id" },
      { "$ref": "taskId" }
    ]
  },
  "status": {
    "$coalesce": [
      { "$ref": "response.data.status" },
      { "$ref": "response.data.0.status" },
      { "$ref": "response.status" },
      "pending"
    ]
  },
  "message": {
    "$coalesce": [
      { "$ref": "response.data.error.message" },
      { "$ref": "response.error.message" },
      { "$ref": "response.message" }
    ]
  },
  "images": {
    "$map": {
      "from": { "$ref": "response.data.result.images" },
      "as": "item",
      "in": {
        "url": { "$coalesce": [{ "$first": { "$ref": "item.url" } }, { "$ref": "item.url" }] }
      }
    }
  },
  "errorPaths": ["error.code", "data.error.code"],
  "messagePaths": ["error.message", "data.error.message"],
  "resultEphemeral": true
}
```

- **状态自动归一化**：客户端内置状态映射，上游返回 `submitted` / `queued` / `pending` / `created` 自动视为排队中；`processing` / `running` 视为处理中；`completed` / `succeeded` / `success` / `done` 视为成功；`failed` / `cancelled` 视为失败。
- **视频提取**：将 `images` 换为 `videos`，每项输出 `{"url": "..."}`。
- **`resultEphemeral: true`**：当上游返回的媒体链接有有效期（如 24~72 小时）时设为 `true`，客户端会自动下载持久化。

### 3.3 常用 DSL 操作符速查

| 操作符 | 作用 | 示例 |
| --- | --- | --- |
| `$ref` | 按点路径取值（支持数组下标如 `data.0.task_id`） | `{ "$ref": "request.model" }` |
| `$coalesce` | 取数组中第一个非空值 | `{ "$coalesce": [{ "$ref": "a" }, "default"] }` |
| `$omitEmpty` | 值为 `null`/空串/空数组时省略整个键 | `{ "$omitEmpty": { "$ref": "request.prompt" } }` |
| `$map` | 遍历数组映射 | `{ "$map": { "from": { "$ref": "request.images" }, "as": "m", "in": { "$ref": "m.value" } } }` |
| `$first` / `$last` / `$at` | 取数组首项 / 末项 / 指定下标 | `{ "$first": { "$ref": "item.url" } }` |
| `$sortByOrder` | 按前端参考图顺序排序 | `{ "$sortByOrder": { "$ref": "request.images" } }` |
| `$if` / `$switch` | 条件分支 | `{ "$if": { "condition": ..., "then": ..., "else": ... } }` |
| `$concat` / `$concatArrays` | 拼接字符串 / 拼接数组 | `{ "$concat": ["data:image/png;base64,", { "$ref": "item.b64_json" }] }` |
| `$toInt` / `$toFloat` / `$toString` / `$toBool` | 类型转换 | `{ "$toInt": { "$ref": "request.duration" } }` |
| `$lower` / `$upper` / `$trim` | 字符串规范化 | `{ "$lower": { "$ref": "request.resolution" } }` |

---

## 四、模型能力合同规范（`editorDefaults` 与 `modelPresets`）

> [!CAUTION]
> **铁律（超集约束）**：`editorDefaults` 声明的是**整份协议的参数上限（超集）**，每个 `modelPresets[]` 只能是 `editorDefaults` 的**子集**！
> - 若某个 preset 的 `size.values`、`resolution.values` 或 `maxOutputs` 出现了 `editorDefaults` 中未包含的值，后端 `normalize_parameters` 会直接报 `422: 参数超出协议范围`。
> - 务必把所有 preset 用到的比例、分辨率档位、最大 `maxOutputs` 都并集写进 `editorDefaults` 和 `parameters`。

### 4.1 图像能力合同（`capability: "image"`）

**不要在图像合同里写视频用的 `ratios` / `resolutions` 顶层字段**，图像必须使用 `size` + `resolution` + `maxOutputs` + `references` 结构：

```json
"image": {
  "references": {
    "promptMaxChars": 16000,
    "maxImages": 15,
    "maxImageBytes": 20971520,
    "maskSupported": false
  },
  "size": {
    "parameter": "aspect_ratio",
    "values": ["auto", "1:1", "3:2", "2:3", "4:3", "3:4", "16:9", "9:16", "21:9"],
    "default": "1:1",
    "allowCustom": true,
    "presets": [
      { "tier": "1k", "ratio": "1:1",  "width": 1024, "height": 1024, "size": "1024x1024" },
      { "tier": "1k", "ratio": "16:9", "width": 1536, "height": 864,  "size": "1536x864" },
      { "tier": "2k", "ratio": "16:9", "width": 2048, "height": 1152, "size": "2048x1152" },
      { "tier": "4k", "ratio": "16:9", "width": 3840, "height": 2160, "size": "3840x2160" }
    ],
    "defaultTier": ""
  },
  "resolution": {
    "supported": true,
    "values": ["1k", "2k", "4k"],
    "default": "2k"
  },
  "quality": { "supported": false, "values": [], "default": "" },
  "transparentBackground": { "supported": false, "default": false },
  "responseFormat": { "supported": false, "default": "" },
  "outputFormat": { "supported": false, "default": "" },
  "maxOutputs": 1
}
```

**图像尺寸与精确像素关键说明**：
1. **`size.presets` 强烈建议按官方文档写全**：
   - 前端「尺寸与分辨率」编辑器会按 `resolution.values` 中的每个档位（`1K` / `2K` / `4K`）渲染网格卡片，并直接展示 `presets` 中对应比例的精确像素（如 `16:9` → `2048 × 1152`）。若 `presets` 留空，界面只会显示「设置精确像素」，需要用户手填。
   - **校验规则**：后端会校验每条预设的像素宽高与 `ratio` 误差必须 **≤ 2.5%**（`abs(width*b - height*a) * 1000 <= height*a * 25`），且同一 `tier` 下不能出现等价比例重复，且 `size` 必须等于 `"{width}x{height}"`。
2. **`size.parameter` 与 `parameters[].encoding` 的配合**：
   - 上游接受 **比例 + 分辨率档位**（如 APImart：`size: "16:9", resolution: "2k"`）：
     - `size.parameter` 设为 `"aspect_ratio"`，`parameters` 中 `aspectRatio` 设 `"binding": "size", "encoding": "ratio"`；
     - `size.values` 填比例数组（`["auto", "1:1", "16:9", ...]`），`size.presets` 照常填精确像素表用于界面展示。
   - 上游只接受 **精确像素字符串**（如火山方舟 Seedream：`size: "2048x1152"`）：
     - `size.parameter` 设为 `"size"`，`parameters` 中 `aspectRatio` 设 `"binding": "size", "encoding": "pixels"`；
     - `size.values` 填像素字符串数组（`["auto", "1024x1024", "2048x1152", ...]`），并完整填写 `size.presets`。

### 4.2 视频能力合同（`capability: "video"`）

```json
"video": {
  "references": {
    "promptMaxChars": 12000,
    "minImages": 0,
    "maxImages": 10,
    "maxImageBytes": 31457280,
    "maxVideos": 3,
    "maxVideoBytes": 52428800,
    "maxVideoDurationSeconds": 15,
    "maxAudios": 3,
    "maxAudioBytes": 15728640,
    "maxAudioDurationSeconds": 15
  },
  "duration": {
    "selection": "range",
    "min": 4,
    "max": 15,
    "step": 1,
    "values": [],
    "default": 5
  },
  "durationSupported": true,
  "ratios": ["16:9", "9:16", "1:1", "4:3", "3:4", "21:9"],
  "defaultRatio": "16:9",
  "resolutions": ["480p", "720p", "1080p"],
  "defaultResolution": "720p",
  "generateAudio": { "supported": false, "default": false },
  "watermark": { "supported": false, "default": false },
  "operations": ["text_to_video", "image_to_video", "first_last_frame", "omni_reference"]
}
```

> [!WARNING]
> **`duration.selection` 合法枚举只有 3 个值**：`"range"`（连续区间，配 `min`/`max`/`step`）、`"list"`（离散可选列表，配 `values: [5, 10]`）、`"fixed"`（固定时长）。**禁止写 `"enum"`**，否则后端会报 `422: 视频时长选择方式无效`。

### 4.3 `modelPresets` 自动匹配机制

当服务商插件同步模型时，客户端按以下优先级自动为模型套用对应的 `modelPresets` 规格：
1. 若 `provider-plugin.json` 的 `presetModels[]` 指定了 `presetHint`，优先按 `preset.id === presetHint` 匹配；
2. 否则按 `upstreamModelId`（忽略大小写）匹配 `preset.matches[]` 中的子串（**越具体的放越前面**，如 `gpt-image-2.6` 放在 `gpt-image-2` 之前，`nano-banana-lite` 放在 `nano-banana` 之前）；
3. 若均未命中，则回落到 `id === "*"` 或 `editorDefaults`。

---

## 五、发布前检查清单

1. 协议 `id` 和 `contributes.providers[0].id` 一致，且不与内置协议或旧配置 ID 冲突；
2. `editorDefaults` 的枚举值与 `maxOutputs` 严格是所有 `modelPresets` 的超集；
3. 图像协议的每个 `modelPreset` 都已按官方文档填好 `size.presets`（精确像素表误差 ≤ 2.5%）；
4. 视频协议的 `duration.selection` 仅使用 `"range"` / `"list"` / `"fixed"`；
5. `provider-plugin.json` 中已通过 `bundledProtocols` 列出所有协议相对路径，并在更新时递增 `provider-plugin.json` 与 `registry.json` 的版本号。
