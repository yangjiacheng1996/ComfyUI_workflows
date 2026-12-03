# Wan22ImageToVideoLatent

> 一句话：Wan 2.2 **5B TI2V** 专用的 latent 构造节点，把首帧直接写进 `noise_mask`——机制与 14B 系列完全不同。

| 项 | 值 |
|---|---|
| 节点 ID | `Wan22ImageToVideoLatent` |
| 分类 | `model/conditioning/wan` |
| 源码 | `ComfyUI\comfy_extras\nodes_wan.py` 第 1419-1460 行 |
| 核对版本 | ComfyUI 0.46.0 |

---

## 1. 用途

5B（TI2V）模型的图生视频入口。名字里的 **TI2V = Text + Image to Video**：同一套权重既做文生也做图生，靠这个节点决定"给不给首帧"。

与 14B 系列的关键区别：

| | 5B（本节点） | 14B（`WanImageToVideo`） |
|---|---|---|
| latent 通道 | **48** | 16 |
| 空间压缩 | **÷16** | ÷8 |
| 标记"已知帧" | 写进 latent 的 `noise_mask` | 写进 conditioning 的 `concat_mask` |
| 是否要 positive/negative | **不要** | 要 |
| 宽高步长 | **32** | 16 |

**所以它只输出一个 LATENT，直接接 `KSampler`**，不参与条件链。

---

## 2. 输入端口

| 端口 | 类型 | 必填 | 默认 | 范围/步长 | 说明 |
|---|---|---|---|---|---|
| `vae` | VAE | 是 | — | — | 编码首帧 |
| `width` | INT | 是 | 1280 | 32 ~ MAX，步长 32 | 输出宽度 |
| `height` | INT | 是 | 704 | 32 ~ MAX，步长 32 | 输出高度 |
| `length` | INT | 是 | 49 | 1 ~ MAX，步长 4 | 帧数 |
| `batch_size` | INT | 是 | 1 | 1 ~ 4096 | 批量 |
| `start_image` | IMAGE | 否 | — | — | 首帧；不接就是纯文生视频 |

---

## 3. 输出端口

| 端口 | 类型 | 说明 |
|---|---|---|
| `LATENT` | LATENT | `samples` + `noise_mask` |

---

## 4. 内部行为（源码核对）

1. 建 latent：`[1, 48, ((length-1)//4)+1, height//16, width//16]`，全零；
2. 若没接 `start_image`：直接返回全零 latent（等价于文生视频）；
3. 若接了首帧：
   - 取前 `length` 帧，`common_upscale` 到 `width × height`；
   - `vae.encode(...)` 得到首帧 latent；
   - 把首帧 latent 写进前若干个时间步；
   - 对应位置的 `mask` 置 0（其余为 1）；
4. 用 `Wan22` latent format 归一化"已给定"的部分：
   `latent = process_out(latent) * mask + latent * (1 - mask)`；
5. `batch_size > 1` 时对同一份 latent 做 `repeat`（**不是**生成不同样本，差异来自噪声与 seed）。

---

## 5. 典型接线（官方模板 `video_wan2_2_5B_ti2v`）

```
UNETLoader(5B) ───────────────┐
CLIPLoader → CLIPTextEncode ──┤
                              ├→ KSampler
VAELoader ─┬→ Wan22ImageToVideoLatent.vae
           │                  │
LoadImage ─┴→ .start_image    │
Wan22ImageToVideoLatent.LATENT → KSampler.latent_image
KSampler ─→ VAEDecode ─→ SaveVideo
```

注意：`CLIPTextEncode` 直接接 `KSampler` 的 positive/negative，**不经过**本节点。

---

## 6. 常见坑

| 现象 | 原因 | 处理 |
|---|---|---|
| 接不上条件 | 本节点没有 conditioning 输出 | positive/negative 从 `CLIPTextEncode` 直接接 `KSampler` |
| 报 latent 尺寸错 | `width/height` 不是 32 的倍数 | 用 32 的倍数（内核还要 ÷16） |
| 首帧变形 | 比例与 `width:height` 不符被拉伸 | 先裁成同比例 |
| 生成多段但内容雷同 | `batch_size` 只是复制同一 latent | 用不同 seed 分别跑 |

---

## 7. 相关节点

| 节点 | 关系 |
|---|---|
| `WanImageToVideo` | 14B 系列的条件节点（16 通道 + conditioning 拼接） |
| `WanFirstLastFrameToVideo` | 首尾帧版本 |
| `WanVaceToVideo` | 需要视频级控制时用 |
| `VAEEncode` | 通用编码；本节点内部已完成，不需要额外接 |
