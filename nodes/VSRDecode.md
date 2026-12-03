# VSRDecode

> 一句话：RelayVSR 的后半个节点——拿采样结果 + 原始低清帧，还原出全部高清帧。

| 项 | 值 |
|---|---|
| 节点 ID | `VSRDecode` |
| 分类 | `latent` |
| 源码 | `ComfyUI\comfy_extras\nodes_wan.py` 第 1490-1512 行 |
| 核对版本 | ComfyUI 0.46.0 |

---

## 1. 用途

普通 `VAEDecode` 只把 latent 变成图；`VSRDecode` 用的是 RelayVSR 的 **Flash 解码器**，它会**同时读取低清原帧**，对每一帧做双三次上采样，再叠加模型输出的细节。

这也是为什么 RelayVSR 只需每 15 帧跑一次模型：没跑模型的帧，靠低清帧 + 解码器补细节。

---

## 2. 输入

| 端口 | 类型 | 必填 | 默认 | 范围 | 说明 |
|---|---|---|---|---|---|
| `vae` | VAE | 是 | — | — | 必须是 RelayVSR 的 Flash VAE（`relayvsr_flash_vae_x2_fp32` 或 `x4`） |
| `samples` | LATENT | 是 | — | — | `KSampler` 的输出（1 步采样后） |
| `images` | IMAGE | 是 | — | — | **和 `RelayVSRConditioning` 喂的同一批低清帧** |
| `detail` | FLOAT | 是 | 1.0 | 0 ~ 1，步长 0.01 | 模型细节的保留程度，1 = 完整使用模型输出 |

---

## 3. 输出

| 端口 | 类型 | 说明 |
|---|---|---|
| `IMAGE` | IMAGE | 高清帧序列（已 reshape 成 `[N, H, W, C]`） |

---

## 4. 内部行为（源码核对）

```python
decoded = vae.decode(samples["samples"], vae_options={"lq_images": images, "detail": detail})
return decoded.reshape(-1, *decoded.shape[-3:])
```

- `lq_images`：低清原帧，解码时逐帧参与；
- `detail`：越低越接近"普通放大"，越高越依赖模型补的细节。

---

## 5. `detail` 怎么选

| 场景 | 建议 |
|---|---|
| 低清但干净（模型生成的 480p） | 1.0（吃满模型细节） |
| 低清且有噪点/压缩伪影（网络视频） | 调低一点（如 0.6~0.8），避免把伪影也放大 |
| 只想轻微柔化 | 更低 |

> 具体数值需你自己对比出片，这里只给方向，不给未经实测的推荐值。

---

## 6. 常见坑

| 现象 | 原因 | 处理 |
|---|---|---|
| 输出帧数与输入不一致 | `images` 传了不同批次 | 两处接同一帧源 |
| 画面过锐、塑料感 | `detail` 调得过高且素材本身有压缩伪影 | 降 `detail` |
| 报错说 vae 不匹配 | 用了普通 Wan VAE | 换成 `relayvsr_flash_vae_*` |
| 颜色发灰 | 帧值域不对（0~255 而非 0~1） | 检查上游 `LoadImage` / 视频解码的归一化 |

---

## 7. 相关节点

| 节点 | 关系 |
|---|---|
| `RelayVSRConditioning` | **必须配套**，提供 positive 与 latent |
| `VAEDecode` | 普通解码，不读低清帧，不能替代本节点 |
| `FrameInterpolate` | 超分后常用它补帧 |
