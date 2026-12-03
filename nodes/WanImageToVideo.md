# WanImageToVideo

> 一句话：把"首帧图 + 提示词"打包成 Wan 14B 模型能吃的**条件 + 空 latent**，是图生视频（I2V）的核心条件节点。

| 项 | 值 |
|---|---|
| 节点 ID | `WanImageToVideo` |
| 分类 | `model/conditioning/wan` |
| 源码 | `ComfyUI\comfy_extras\nodes_wan.py` 第 19-68 行 |
| 核对版本 | ComfyUI 0.46.0 |

---

## 1. 用途

Wan 2.1 / 2.2 的 **14B 系列图生视频**都靠它组装条件。它做三件事：

1. 按分辨率和帧数生成一块**全零 latent**（交给采样器当"画布"）；
2. 把首帧图用 VAE **编码**成 latent，并连同遮罩写进条件；
3. 可选地把 CLIP Vision 特征也写进条件（用于参考图/风格绑定）。

> 注意：它**不生成画面**，只准备输入。真正的去噪是后面的 `KSampler` 干的。

---

## 2. 输入端口

| 端口 | 类型 | 必填 | 默认 | 范围/步长 | 说明 |
|---|---|---|---|---|---|
| `positive` | CONDITIONING | 是 | — | — | 正向条件，来自 `CLIPTextEncode` |
| `negative` | CONDITIONING | 是 | — | — | 负向条件 |
| `vae` | VAE | 是 | — | — | 用于编码首帧。**必须与主模型同族**（Wan 用 Wan 的 VAE） |
| `width` | INT | 是 | 832 | 16 ~ MAX，步长 16 | 输出宽度 |
| `height` | INT | 是 | 480 | 16 ~ MAX，步长 16 | 输出高度 |
| `length` | INT | 是 | 81 | 1 ~ MAX，步长 4 | 目标帧数 |
| `batch_size` | INT | 是 | 1 | 1 ~ 4096 | 一次生成几段视频 |
| `clip_vision_output` | CLIP_VISION_OUTPUT | 否 | — | — | 视觉特征，来自 `CLIPVisionLoader` + `CLIPVisionEncode` |
| `start_image` | IMAGE | 否 | — | — | 首帧图。**不接就退化成文生视频**（但用的仍是 I2V 权重） |
| `ref_pad_image` | IMAGE | 否 | — | — | 官方提示：用它填充"补位帧"而非灰色，用于锚定身份、防止画面漂移（SVI 式填充，ID-V2V 类模型使用） |

---

## 3. 输出端口

| 端口 | 类型 | 说明 |
|---|---|---|
| `positive` | CONDITIONING | 已写入 `concat_latent_image` / `concat_mask` / 可选 `clip_vision_output` |
| `negative` | CONDITIONING | 同上 |
| `latent` | LATENT | 全零 latent，形状 `[batch, 16, ((length-1)//4)+1, height//8, width//8]` |

---

## 4. 内部行为（源码核对）

### 4.1 画布

```python
latent = torch.zeros([batch_size, 16, ((length - 1) // 4) + 1, height // 8, width // 8], ...)
```

- **16 通道**、空间 ÷8、时间 ÷4（每 4 帧压成 1 个 latent 时间步）。
- `length=81` → latent 时间步 = `(81-1)//4 + 1 = 21`。

### 4.2 首帧怎么进去

1. 首帧用 `common_upscale(..., "bilinear", "center")` **拉伸/裁切**到 `width × height`；
2. 造一张 `length` 帧、全 **0.5 灰**的图；
3. 若接了 `ref_pad_image`，把它的第一帧铺满整个画面（替代灰色）；
4. 把首帧覆盖到最前面若干帧；
5. `vae.encode(...)` → `concat_latent_image`；
6. 造 `concat_mask`：全部为 1，把**已给定帧**对应的时间步置 0。

然后把 `concat_latent_image` 与 `concat_mask` 写进 positive / negative 条件。

### 4.3 CLIP Vision

接了 `clip_vision_output` 就直接写进两个条件里，不影响 latent。

---

## 5. 典型接线（官方模板 `video_wan2_2_14B_i2v`）

```
UNETLoader(high noise) ─┐
UNETLoader(low noise)  ─┴→ KSampler(第一段)
CLIPLoader → CLIPTextEncode ─┬→ WanImageToVideo.positive/negative
VAELoader ───────────────────┴→ WanImageToVideo.vae
LoadImage ─────────────────────→ WanImageToVideo.start_image
WanImageToVideo.latent ────────→ KSampler.latent_image
VAEDecode ← 采样结果 ← VAELoader
```

---

## 6. 常见坑

| 现象 | 原因 | 处理 |
|---|---|---|
| 首帧被拉变形 | 首帧比例与 `width:height` 不一致，`common_upscale` 会拉伸 | 先把首帧裁成同比例，或让 `width/height` 匹配原图 |
| 视频"从第 2 帧才开始动" | 首帧被完整保留，但第一帧之后才是模型自由发挥 | 正常现象；想让首帧更"活"，可降低首帧保留帧数（用 `length` 与首帧帧数配合） |
| 报错提示 latent 尺寸不符 | `width/height` 不是 16 的倍数 | 用 16 的倍数（内核还要 ÷8） |
| 帧数与预期不符 | `length` 不是 4n+1 | 用 49 / 81 / 121 这类值，latent 时间步才干净 |
| 画面整体发灰 | 没接 `start_image` 却用了 I2V 权重，或 VAE 用错 | 检查接线与 VAE 同族 |
| 多人/多段结果一样 | `batch_size > 1` 时 latent 是同一块板的复制，靠不同噪声区分 | 想要不同结果请用不同 seed 分别跑 |

---

## 7. 相关节点

| 节点 | 关系 |
|---|---|
| `WanFirstLastFrameToVideo` | 首尾帧版本，逻辑相近但遮罩处理不同 |
| `WanVaceToVideo` | 参考图 / 视频控制版本，走 VACE 条件通道 |
| `Wan22ImageToVideoLatent` | 5B TI2V 用的新机制（48 通道、`noise_mask`），**不输出 conditioning** |
| `VAEEncode` | 通用编码节点；本节点内部已包含编码步骤，不需要额外接 |
