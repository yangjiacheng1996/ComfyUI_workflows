# WanCameraImageToVideo

> 一句话：图生视频 + 相机控制——同一张图，加上推拉摇移就是另一个镜头。

| 项 | 值 |
|---|---|
| 节点 ID | `WanCameraImageToVideo` |
| 分类 | `model/conditioning/wan/camera` |
| 源码 | `ComfyUI\comfy_extras\nodes_wan.py` 第 404-456 行 |
| 核对版本 | ComfyUI 0.46.0 |

---

## 1. 用途

把首帧图和相机 embedding 一起打包成条件 + 空 latent。**不接 `camera_conditions` 时，它的行为和普通图生视频几乎一样**——所以这是一个"可选升级"的节点。

---

## 2. 输入

| 端口 | 类型 | 必填 | 默认 | 范围/步长 | 说明 |
|---|---|---|---|---|---|
| `positive` | CONDITIONING | 是 | — | — | 正向条件 |
| `negative` | CONDITIONING | 是 | — | — | 负向条件 |
| `vae` | VAE | 是 | — | — | 编码首帧；Wan 系必须用 Wan VAE |
| `width` | INT | 是 | 832 | 16 ~ MAX，步长 16 | 输出宽度 |
| `height` | INT | 是 | 480 | 16 ~ MAX，步长 16 | 输出高度 |
| `length` | INT | 是 | 81 | 1 ~ MAX，步长 4 | 帧数 |
| `batch_size` | INT | 是 | 1 | 1 ~ 4096 | 批量 |
| `clip_vision_output` | CLIP_VISION_OUTPUT | 否 | — | — | 视觉特征（可选） |
| `start_image` | IMAGE | 否 | — | — | 首帧图 |
| `camera_conditions` | WanCameraEmbedding | 否 | — | — | 运镜参数，来自 `WanCameraEmbedding` |

---

## 3. 输出

| 端口 | 类型 | 说明 |
|---|---|---|
| `positive` | CONDITIONING | 已写入 `concat_latent_image` / `concat_mask` / `camera_conditions` |
| `negative` | CONDITIONING | 同上 |
| `latent` | LATENT | `[batch, 16, ((length-1)//4)+1, height//8, width//8]`，全零 |

---

## 4. 内部行为（源码核对）

1. 建两块 16 通道 latent：一块给采样（全零），一块做条件（先按 `Wan21` latent format 归一化）；
2. 接首帧时：
   - `common_upscale(..., "bilinear", "center")` 拉到 `width × height`；
   - `vae.encode` 后填到条件 latent 的前段；
   - 造遮罩：像素级长度为 `latent时间步 × 4`，把前 `start_image.shape[0] + 3` 帧置 0，再折叠成 latent 时间步；
3. `camera_conditions` 直接写进条件的 `camera_conditions` 键（positive / negative 都写）；
4. `clip_vision_output` 同样写进条件。

**注意**：遮罩与条件 latent 只在**接了首帧**时才写入。只接相机、不接首帧，等于"从噪声开始 + 指定运镜"，效果与设计意图未必一致。

---

## 5. 典型接线

```
CLIPLoader → CLIPTextEncode ─┬→ WanCameraImageToVideo.positive / negative
VAELoader ───────────────────┴→ .vae
LoadImage ─────────────────────→ .start_image
WanCameraEmbedding ────────────→ .camera_conditions
WanCameraImageToVideo.latent ──→ KSampler.latent_image
```

---

## 6. 常见坑

| 现象 | 原因 | 处理 |
|---|---|---|
| 运镜无效 | `camera_conditions` 没接 | 接上 `WanCameraEmbedding.camera_embedding` |
| 画面抖动 | 两节点宽高/帧数不一致 | 用 `WanCameraEmbedding` 透传的 width/height/length |
| 首帧被拉伸 | 比例与 `width:height` 不符 | 先裁成同比例 |
| 显存吃紧 | 14B 的 fun_camera 是 high+low 两套权重（各 14.25GB） | 3090 上先用 1.3B 版本验证运镜 |

---

## 7. 相关节点

| 节点 | 关系 |
|---|---|
| `WanCameraEmbedding` | 运镜参数来源 |
| `WanImageToVideo` | 不带相机控制的普通图生视频 |
| `Wan22ImageToVideoLatent` | 5B TI2V 的 latent 构造方式（机制不同） |
