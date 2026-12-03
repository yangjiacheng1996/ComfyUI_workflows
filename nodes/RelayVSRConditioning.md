# RelayVSRConditioning

> 一句话：RelayVSR 视频超分的前半个节点——喂低清帧，吐出一个空 latent 和一份条件。**不需要文本编码器。**

| 项 | 值 |
|---|---|
| 节点 ID | `RelayVSRConditioning` |
| 分类 | `model/conditioning/wan` |
| 源码 | `ComfyUI\comfy_extras\nodes_wan.py` 第 1463-1487 行 |
| 核对版本 | ComfyUI 0.46.0 |

---

## 1. 用途

RelayVSR 是 Wan 生态里的**视频超分/修复**模型。它的设计很省：**只让每 15 帧中的 1 帧真正过模型**，其余帧由 `VSRDecode` 结合低清原帧补回来。

节点自带的官方描述（源码 `description` 字段原文）：

> Conditioning and empty latent for RelayVSR video upscaling, **sample with 1 step at cfg 1**. Only **every 15th frame** goes through the model, VSR Decode restores all of them.

---

## 2. 输入

| 端口 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `model` | MODEL | 是 | RelayVSR 模型（`relayvsr_x2_lightx2v_int8_convrot` 或 `x4`） |
| `images` | IMAGE | 是 | **原生分辨率的低清视频帧**；放大倍率由模型决定（x2 模型就放 2 倍） |

---

## 3. 输出

| 端口 | 类型 | 说明 |
|---|---|---|
| `positive` | CONDITIONING | 直接用模型内置的条件（`diffusion_model.positive_conditioning`），**不是**来自文本编码器 |
| `latent` | LATENT | 通道数取自模型的 `latent_format`，时间长度为关键帧数量 |

---

## 4. 内部行为（源码核对）

```python
keyframes = relay_keyframes(images.shape[0])          # 每 15 帧取一帧
positive = [[diffusion_model.positive_conditioning, {"lq_images": images[keyframes]}]]
latent = zeros([1, latent_channels, len(keyframes), *latent_size])
```

- 关键帧由 `comfy.ldm.wan.model_vsr.relay_keyframes` 决定（帧数越多，选出的关键帧越多）；
- 低清帧以 `lq_images` 的形式挂在条件上，供后续解码使用；
- **没有用 CLIP**，所以整条超分链**不需要下文本编码器**，也不需要 `CLIPTextEncode`。

---

## 5. 采样怎么设

| 参数 | 值 | 原因 |
|---|---|---|
| steps | **1** | 官方描述明确写 1 step |
| cfg | **1** | 同上；cfg=1 时负向条件不参与计算 |
| sampler / scheduler | 按官方模板 | 单步采样，选择影响很小 |

---

## 6. 常见坑

| 现象 | 原因 | 处理 |
|---|---|---|
| 画面全灰 / 没变化 | 采样步数按普通生成设成 20 步，或 cfg 设成 3.5 | 改成 **1 step / cfg 1** |
| 输出尺寸不对 | 用了 x4 模型却按 x2 预期 | 倍率由模型文件决定，别混用 |
| 解码报错 | `VSRDecode.images` 与这里喂的不是同一批帧 | 两处接同一个帧源 |
| 显存不足 | 一次喂了太多帧 | 分段处理，或降分辨率 |

---

## 7. 相关节点

| 节点 | 关系 |
|---|---|
| `VSRDecode` | **必须配套**，负责还原全部帧 |
| `RelayVSR` 权重 | `relayvsr_x2_lightx2v_int8_convrot`（4.81GB）/ `relayvsr_x4_int8_convrot`（4.81GB）+ `relayvsr_flash_vae_*`（0.12GB） |
