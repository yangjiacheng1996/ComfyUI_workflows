# WanAnimateToVideo

> 一句话：让参考图里的人物，照着一段动作视频动起来——Wan Animate 2 的核心条件节点。

| 项 | 值 |
|---|---|
| 节点 ID | `WanAnimateToVideo` |
| 分类 | `model/conditioning/wan/animate` |
| 源码 | `ComfyUI\comfy_extras\nodes_wan.py` 第 1118-1256 行 |
| 核对版本 | ComfyUI 0.46.0 |
| 状态 | **实验性**（源码 `is_experimental=True`） |

---

## 1. 用途

输入"人物图 + 骨架动作"，输出"人物照做的视频"。支持分块续写，可以拼出长视频。

同一家族还有 `WanAnimate2ToVideo` / `WanAnimate2Cache`（更新一代），本节点是通用入口。

---

## 2. 输入

| 端口 | 类型 | 必填 | 默认 | 说明 |
|---|---|---|---|---|
| `positive` | CONDITIONING | 是 | — | 正向条件 |
| `negative` | CONDITIONING | 是 | — | 负向条件 |
| `vae` | VAE | 是 | — | Wan VAE（模板里用 `Wan2_1_VAE_bf16`） |
| `width` / `height` | INT | 是 | 832 / 480 | 步长 16 |
| `length` | INT | 是 | 77 | 步长 4 |
| `batch_size` | INT | 是 | 1 | 1~4096 |
| `continue_motion_max_frames` | INT | 是 | 5 | 续写时从上一段尾部取几帧做衔接 |
| `video_frame_offset` | INT | 是 | 0 | 各输入视频的起始偏移，**分块续写时接上一节点的同名输出** |
| `clip_vision_output` | CLIP_VISION_OUTPUT | 否 | — | 视觉特征 |
| `reference_image` | IMAGE | 否 | — | **人物长相来源**；不接则用全黑图 |
| `pose_video` | IMAGE | 否 | — | **动作来源（骨架序列）**，不是原始视频 |
| `face_video` | IMAGE | 否 | — | 表情来源，会缩放到 512×512 |
| `background_video` | IMAGE | 否 | — | 背景来源 |
| `character_mask` | MASK | 否 | — | 人物遮罩，用于把人物合成进背景 |
| `continue_motion` | IMAGE | 否 | — | 上一段的尾帧，用于衔接 |

---

## 3. 输出

| 端口 | 类型 | 说明 |
|---|---|---|
| `positive` / `negative` | CONDITIONING | 已写入 `pose_video_latent`、`face_video_pixels`、`concat_latent_image`、`concat_mask` 等 |
| `latent` | LATENT | `[batch, 16, latent_length + trim_latent, h//8, w//8]` |
| `trim_latent` | INT | 参考图占用的 latent 帧数 → 接 `TrimVideoLatent.trim_amount` |
| `trim_image` | INT | 需要从输出画面开头剪掉的帧数（`max(0, ref运动帧数×4 - 3)`） |
| `video_frame_offset` | INT | 下一段要用的偏移（`当前偏移 + length`） |

---

## 4. 内部行为（源码核对）

1. **参考图**：`area` 方式缩放到目标尺寸，`vae.encode` 后作为条件 latent 的前段；同时 `trim_latent` 累加这段帧数；
2. **姿势**：`pose_video` 先按 `video_frame_offset` 切片，再缩放到 `width×height` 编码成 `pose_video_latent`（写进条件）；
   帧数不足时**复制最后一帧**补齐；
3. **表情**：`face_video` 缩放到 512×512、归一化到 -1~1 存入 `face_video_pixels`；负向条件则用全 -1（相当于"没有表情"）；
4. **背景**：`background_video` 覆盖到中间画面的对应位置；
5. **遮罩**：`character_mask` 上采样到 latent 尺寸（`nearest-exact`），决定哪些区域算"人物"；
6. **续写**：`continue_motion` 取尾部 `continue_motion_max_frames` 帧，并把 `video_frame_offset` 回退相应帧数，保证时间连续。

---

## 5. 典型接线

```
CLIPLoader → CLIPTextEncode ─┬→ WanAnimateToVideo.positive / negative
VAELoader ───────────────────┴→ .vae
LoadImage(人物) ───────────────→ .reference_image
（骨架提取后）─────────────────→ .pose_video
WanAnimateToVideo.latent ──────→ KSampler.latent_image
WanAnimateToVideo.trim_latent ─→ TrimVideoLatent.trim_amount
WanAnimateToVideo.video_frame_offset ─→ 下一段的本节点输入（续写长视频）
```

**骨架怎么来**：需要 `pose_video` 是骨架序列，通常用 `comfyui_controlnet_aux`（推荐插件之一）里的 DWPose/OpenPose 预处理器从原视频提取。

---

## 6. 常见坑

| 现象 | 原因 | 处理 |
|---|---|---|
| 人物不像参考图 | 没接 `reference_image`（默认全黑） | 接上，并裁成目标比例 |
| 完全不动 | `pose_video` 没接，或帧数不够 | 检查骨架视频长度与 `length` |
| 动作错位/提前 | 输入视频与 `video_frame_offset` 不匹配 | 续写时把上一节点的 `video_frame_offset` 接回来 |
| 开头多几帧"静止" | 参考图那段 latent 没剪 | 接 `TrimVideoLatent`（用 `trim_latent`） |
| 背景混乱 | 没接 `background_video` / `character_mask` | 按需补上，或干脆让模型自由生成 |
| 显存不足 | int8 权重 15.51GB + UMT5 6.27 + CLIP Vision 1.18 + VAE 0.24 + LoRA 0.69 ≈ 23.9GB | 降分辨率/帧数；或接受 offload 变慢 |
| 接口对不上 | 节点标记为实验性，版本间可能变 | 升级 ComfyUI 后先对照源码 |

---

## 7. 模型文件（本机核对）

| 文件 | 大小 | 说明 |
|---|---|---|
| `wan_animate_2_int8_convrot.safetensors` | 15.51GB | 3090 首选 |
| `wan_animate_2_bf16.safetensors` | 30.54GB | 放不下 |
| `wan_animate_2_distill_int8_convrot.safetensors` | 15.51GB | 蒸馏版，步数更少 |
| `clip_vision_h.safetensors` | 1.18GB | 视觉编码器 |
| `umt5_xxl_fp8_e4m3fn_scaled.safetensors` | 6.27GB | 文本编码器 |
| `Wan2_1_VAE_bf16.safetensors` | 0.24GB | VAE |
| `lightx2v_I2V_14B_480p_cfg_step_distill_rank64_bf16.safetensors` | 0.69GB | 4 步蒸馏 LoRA |

---

## 8. 相关节点

| 节点 | 关系 |
|---|---|
| `WanAnimate2ToVideo` / `WanAnimate2Cache` | 新一代 animate 节点 |
| `TrimVideoLatent` | 剪掉参考帧 |
| `WanSCAILToVideo` | 换人（角色替换），思路相近但目标是"替换已有视频里的人" |
