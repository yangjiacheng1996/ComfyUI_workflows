# WanFirstLastFrameToVideo

> 一句话：给开头和结尾两张图，让模型把中间补出来——首尾帧生视频（FLF2V）的条件节点。

| 项 | 值 |
|---|---|
| 节点 ID | `WanFirstLastFrameToVideo` |
| 分类 | `model/conditioning/wan` |
| 源码 | `ComfyUI\comfy_extras\nodes_wan.py` 第 189-258 行 |
| 核对版本 | ComfyUI 0.46.0 |

---

## 1. 用途

转场、动作起止明确的分镜，用它最省事：给第一帧和最后一帧，中间交给模型。

与 `WanImageToVideo` 的区别：**多了一个尾帧入口，遮罩覆盖首尾两端**。

---

## 2. 输入端口

| 端口 | 类型 | 必填 | 默认 | 范围/步长 | 说明 |
|---|---|---|---|---|---|
| `positive` | CONDITIONING | 是 | — | — | 正向条件 |
| `negative` | CONDITIONING | 是 | — | — | 负向条件 |
| `vae` | VAE | 是 | — | — | 编码首尾帧；必须与主模型同族 |
| `width` | INT | 是 | 832 | 16 ~ MAX，步长 16 | 输出宽度 |
| `height` | INT | 是 | 480 | 16 ~ MAX，步长 16 | 输出高度 |
| `length` | INT | 是 | 81 | 1 ~ MAX，步长 4 | 目标帧数 |
| `batch_size` | INT | 是 | 1 | 1 ~ 4096 | 批量 |
| `clip_vision_start_image` | CLIP_VISION_OUTPUT | 否 | — | — | 首帧的视觉特征 |
| `clip_vision_end_image` | CLIP_VISION_OUTPUT | 否 | — | — | 尾帧的视觉特征 |
| `start_image` | IMAGE | 否 | — | — | 首帧图 |
| `end_image` | IMAGE | 否 | — | — | 尾帧图 |

> 两个 `clip_vision_*` 与两个 `*_image` 是**各自独立**的：图像走 VAE，CLIP Vision 走视觉编码器，两条路互不替代。

---

## 3. 输出端口

| 端口 | 类型 | 说明 |
|---|---|---|
| `positive` | CONDITIONING | 已写入 `concat_latent_image` + `concat_mask`（+ 可选 clip vision） |
| `negative` | CONDITIONING | 同上 |
| `latent` | LATENT | 全零 latent，形状 `[batch, vae.latent_channels, ((length-1)//4)+1, height//s, width//s]` |

---

## 4. 内部行为（源码核对）

### 4.1 尺寸自适应（与 `WanImageToVideo` 不同）

```python
spacial_scale = vae.spacial_compression_encode()
latent = torch.zeros([batch_size, vae.latent_channels, ..., height // spacial_scale, width // spacial_scale], ...)
```

通道数和空间压缩比**从 VAE 读**，不再写死 16 和 8。这意味着换 VAE 时不会静默出错——但也意味着**用错 VAE 依然会出怪图**，不报错不等于没问题。

### 4.2 首尾帧怎么进去

1. 首帧取前 `length` 帧、尾帧取后 `length` 帧，各自 `common_upscale` 到 `width × height`；
2. 造一张 `length` 帧、全 **0.5 灰**的图；
3. 首帧覆盖到最前，尾帧覆盖到最后；
4. 遮罩按**像素级**（`length` 帧）初始化，首段与尾段置 0；
5. 遮罩被 `view(..., //4, 4, ...).transpose(1, 2)` 折叠成 latent 时间步；
6. 整张图（含灰色补位）一次性 `vae.encode` → `concat_latent_image`。

> 源码里首帧遮罩写的是 `:start_image.shape[0] + 3`——首帧会**多覆盖 3 帧**（对齐到 latent 时间块）。

### 4.3 两个 CLIP Vision 同时给会怎样

会分别取各自的 `penultimate_hidden_states`，沿倒数第二维 `torch.cat` 拼接，再写进条件。只给一个就用那一个。

---

## 5. 典型接线（官方模板 `video_wan2_2_14B_flf2v`）

```
CLIPTextEncode ─┬→ WanFirstLastFrameToVideo.positive / negative
VAELoader ──────┴→ .vae
LoadImage(首) ────→ .start_image
LoadImage(尾) ────→ .end_image
WanFirstLastFrameToVideo.latent → KSampler.latent_image
（可选）CLIPVisionLoader → CLIPVisionEncode → .clip_vision_start_image / .clip_vision_end_image
```

---

## 6. 常见坑

| 现象 | 原因 | 处理 |
|---|---|---|
| 尾帧没生效 | 只接了 `start_image`，`end_image` 空着 | 两个都要接 |
| 中间"跳"一下 | 首尾差异过大，模型补不出合理过渡 | 缩短 `length`，或换更接近的两张图 |
| 首尾帧形变 | 图像比例与 `width:height` 不一致被拉伸 | 先裁成同比例 |
| 结果像"定格" | 首尾两图几乎相同 | 正常，模型没有运动空间 |
| 显存比 I2V 高一点 | 要编码两张图 + 更长的遮罩 | 适当降分辨率或帧数 |

---

## 7. 相关节点

| 节点 | 关系 |
|---|---|
| `WanImageToVideo` | 只有首帧的版本 |
| `WanVaceToVideo` | 需要"视频级控制"（参考图、控制视频、局部遮罩）时用 |
| `TrimVideoLatent` | 一般不需要；VACE 流程才用 |
