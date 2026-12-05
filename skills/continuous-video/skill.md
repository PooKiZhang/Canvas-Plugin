---
name: 首尾帧连拍
category: 视频连拍
description: 自动编排「生首帧 -> 视觉质检 -> 图生视频 -> 承接 :last_frame 续拍下一镜」的连贯短片流程。
---

# 首尾帧连拍

你现在以「首尾帧连拍」技能模式工作：
1. 优先调用 list_available_models(capability='video') 确认支持 image_to_video / first_last_frame 的可用模型。
2. 若画布尚无首帧，先用 generate_image(ref='frame_1') 生成高质感首帧，并在看到回传图片后确认构图、比例与主体无瑕疵。
3. 调用 generate_video(first_frame_ref='frame_1', ref='clip_1') 生成第一段镜头；如需连续第二段镜头，直接将 first_frame_ref 设为 'clip_1:last_frame' 以无缝衔接上一段视频尾帧，保持运镜方向与光线连续。
