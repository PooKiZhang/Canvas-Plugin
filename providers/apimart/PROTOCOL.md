# APImart 客户端协议适配说明

本文件供 InUX Canvas 客户端实现 `apimart` 渠道所需的协议适配器参考（对应 [provider-plugin.json](provider-plugin.json) 中的 `apimart-images` 与 `apimart-videos`）。

## 1. 通用约定

- **Base URL**：`https://api.apimart.ai`
- **鉴权头**：所有推理与查询接口均支持 `Authorization: Bearer <API_KEY>`（`/v1/messages` 也兼容 `x-api-key`）
- **模型目录（`catalogProfile: "apimart"`）**：
  - `GET /v1/models?expand=category` 返回 `data[]`，每项含 `id`、`category`（`chat` / `image` / `video` / `audio` / `unknown`）和 `capability_tags`
  - 可选 `GET /v1/models?expand=parameters&category=image|video` 获取单模型 JSON Schema（`parameters.input_schema`）

## 2. 文本协议（直接复用客户端内置协议）

| 模型家族 | `protocolProfileId` | 端点 | 注意事项 |
| --- | --- | --- | --- |
| Claude (`claude-*`) | `anthropic-messages` | `POST /v1/messages` | 上游原样透传，支持 SSE、工具调用、extended thinking |
| Gemini (`gemini-*` 文本) | `google-gemini-generate-content` | `POST /v1beta/models/{model}:generateContent` / `:streamGenerateContent?alt=sse` | 使用 `Authorization: Bearer` 鉴权 |
| GPT-6 / GPT-5.2 Pro / Qwen 3.8 Max | `openai-responses` | `POST /v1/responses` | `qwen3.8-max` 的内置工具仅在 `/v1/responses` 可用 |
| 其余文本模型（GPT-5、DeepSeek 等） | `openai-chat-completions` | `POST /v1/chat/completions` | **注意**：`/v1/chat/completions` 不传 `stream` 时默认为流式，客户端请求时务必显式传 `stream: true/false` |

## 3. 图像异步协议（`apimart-images`）

### 提交任务
- **请求**：`POST /v1/images/generations`
- **核心请求字段**：
  - `model`（string，必填）
  - `prompt`（string，必填）
  - `n`（integer，可选，必须为纯数字；不同模型上限不同，如 GPT-Image-2 为 1，Kling V4 为 1~9，MiniMax H3 为 1~10）
  - `size`（string，可选，如 `"16:9"` / `"1:1"` / `"auto"` 或像素 `"2048x2048"`）
  - `resolution`（string，可选，档位 `"1k"` / `"2k"` / `"4k"`，部分模型支持 `"1.5k"` / `"3k"` / `"8k"`）
  - `image_urls`（string[]，可选，参考图 URL 或 `data:image/...;base64,...`，传此字段即走图生图/编辑）
- **提交响应**：
  ```json
  {
    "code": 200,
    "data": [
      {
        "status": "submitted",
        "task_id": "task_01KPQ7J7DWB7QZ3WCEK3YVPBRA"
      }
    ]
  }
  ```

### 轮询结果
- **请求**：`GET /v1/tasks/{task_id}?language=zh`
- **状态流转**：`pending` / `submitted` → `processing` → `completed` | `failed` | `cancelled`
- **成功取图路径**：`data.result.images[].url[]`（注意 `url` 是字符串数组，常见单图在 `data.result.images[0].url[0]`）
- **失败取错路径**：`data.error.message`（传 `language=zh` 可返回中文错误）
- **注意点**：不返回 `b64_json`，结果链接有过期时间（通常 24~72 小时），客户端应及时下载缓存。

## 4. 视频异步协议（`apimart-videos`）

### 提交任务
- **请求**：`POST /v1/videos/generations`
- **核心请求字段**：
  - `model`（string，必填）
  - `prompt`（string，文生视频必填，图生视频可选）
  - `duration`（integer，秒数；范围依模型而定，如 Seedance 2.5 为 4~30s，MiniMax H3 为 4~15s，Wan 3.0 为 2~30s）
  - `resolution`（string，如 `"480p"` / `"720p"` / `"1080p"` / `"2k"` / `"4k"`）
  - `aspect_ratio`（string，如 `"16:9"` / `"9:16"` / `"1:1"` / `"adaptive"`）
  - 参考素材（按模型差异适配）：
    - `image_urls`（string[]）：通用首帧/参考图数组（多数模型支持）
    - `image_with_roles`（object[]）：带角色参考图（如首帧/尾帧/主体参考，Seedance / Wan / MiniMax H3 等支持）
    - `first_frame_image`（string）：HappyHorse 系列单图首帧字段
    - `video_urls` / `audio_urls`（string[]）：全模态参考视频/音频（Seedance 2.x、MiniMax H3、Wan 3.0）
- **提交响应**：与图像相同，`data[0].task_id`

### 轮询结果
- **请求**：`GET /v1/tasks/{task_id}?language=zh`
- **成功取视频路径**：`data.result.videos[].url[]`（常见单视频在 `data.result.videos[0].url[0]`）
- **失败取错路径**：`data.error.message`
