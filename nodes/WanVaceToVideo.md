# WanVaceToVideo

> 一句话：Wan VACE 的条件节点，用"控制视频 + 遮罩 + 参考图"来指挥模型——参考生、视频转视频、局部重绘、扩图都走它。

| 项 | 值 |
|---|---|
| 节点 ID | `WanVaceToVideo` |
| 分类 | `model/conditioning/wan/vace` |
| 源码 | `ComfyUI\comfy_extras\nodes_wan.py` 第 292-378 行 |
| 核对版本 | ComfyUI 0.46.0 |

---

## 1. 用途

VACE 是 Wan 家族的"可控生成"分支。同一个节点通过不同输入组合，覆盖多种玩法：

| 玩法 | 怎么接 |
|---|---|
| 参考生（ref2v） | 接 `reference_image` |
| 视频转视频（v2v） | 接 `control_video`，`strength` 决定跟随强度 |
| 局部重绘（inpainting） | 接 `control_video` + `control_masks`（遮罩内重绘） |
| 扩图（outpainting） | 接 `control_video` + 反向遮罩 |
| 文生视频 | 三个可选输入都不接 |

---

## 2. 输入端口

| 端口 | 类型 | 必填 | 默认 | 范围/步长 | 说明 |
|---|---|---|---|---|---|
| `positive` | CONDITIONING | 是 | — | — | 正向条件 |
| `negative` | CONDITIONING | 是 | — | — | 负向条件 |
| `vae` | VAE | 是 | — | — | 编码控制视频与参考图 |
| `width` | INT | 是 | 832 | 16 ~ MAX，步长 16 | 输出宽度 |
| `height` | INT | 是 | 480 | 16 ~ MAX，步长 16 | 输出高度 |
| `length` | INT | 是 | 81 | 1 ~ MAX，步长 4 | 帧数 |
| `batch_size` | INT | 是 | 1 | 1 ~ 4096 | 批量 |
| `strength` | FLOAT | 是 | 1.0 | 0.0 ~ 1000.0，步长 0.01 | 控制强度，写进条件的 `vace_strength` |
| `control_video` | IMAGE | 否 | — | — | 控制视频（帧序列），可用单张图重复成序列 |
| `control_masks` | MASK | 否 | — | — | 与 `control_video` 同尺寸的遮罩，决定每个像素进入哪一路（重绘 / 保留）。**极性以模板接线为准**：官方 inpainting 模板里有 `InvertMask` 节点，接反了效果会完全相反 |
| `reference_image` | IMAGE | 否 | — | — | 参考图，**只取第一张** |

---

## 3. 输出端口

| 端口 | 类型 | 说明 |
|---|---|---|
| `positive` | CONDITIONING | 已追加 `vace_frames` / `vace_mask` / `vace_strength` |
| `negative` | CONDITIONING | 同上 |
| `latent` | LATENT | 全零 latent；接了参考图时**会变长**（见下文） |
| `trim_latent` | INT | 参考图占用的 latent 帧数，**必须接到 `TrimVideoLatent.trim_amount`** |

> `trim_latent` 是这个节点最容易漏的地方：不接它，成片开头会多出参考图那几帧。

---

## 4. 内部行为（源码核对）

### 4.1 控制视频的处理

1. `control_video` 上采样到 `width × height`；
2. 帧数不足 `length` 时，用 **0.5 灰**补齐到 `length`；
3. 整段减去 0.5（把 0~1 拉到 -0.5~0.5）；
4. 按遮罩拆成两路：
   - `inactive = 控制视频 × (1 - mask) + 0.5`
   - `reactive = 控制视频 × mask + 0.5`
5. 两路分别 `vae.encode`，再沿**通道维**拼成 32 通道（16 × 2）。

事实层面只有一句：**遮罩决定每个像素归入 `inactive` 还是 `reactive` 两路中的哪一路**。哪一路对应"重绘"、哪一路对应"保留"，由模型训练时的定义决定，本节点不做解释——实践上按官方模板接线，不要自己改极性。

### 4.2 参考图

```python
reference_image = vae.encode(reference_image[:, :, :, :3])
reference_image = torch.cat([reference_image, process_out(zeros_like(reference_image))], dim=1)
```

编码后补 16 通道零，凑成 32 通道，再沿**时间维**拼到控制视频 latent 的最前面。

### 4.3 遮罩的降采样

遮罩按 **8×8 像素块**展开成 64 个通道：

```python
mask.view(length, H//8, 8, W//8, 8).permute(2,4,0,1,3).reshape(64, length, H//8, W//8)
```

再插值到 latent 时间步。也就是说：**遮罩是按块作用的，边缘不会是像素级精确**（8 像素一格）。

### 4.4 latent 长度

- 无参考图：`latent_length = ((length-1)//4) + 1`
- 有参考图：`latent_length += 参考图的 latent 帧数`，同时 `trim_latent = 该帧数`

---

## 5. 典型接线（官方模板 `video_wan_vace_14B_ref2v`）

```
CLIPTextEncode ─┬→ WanVaceToVideo.positive / negative
VAELoader ──────┴→ .vae
LoadImage(参考图) ─→ .reference_image
WanVaceToVideo.latent ─────────→ KSampler.latent_image
WanVaceToVideo.trim_latent ────→ TrimVideoLatent.trim_amount
KSampler 输出 ─────────────────→ TrimVideoLatent.samples → VAEDecode
```

---

## 6. 常见坑

| 现象 | 原因 | 处理 |
|---|---|---|
| 成片开头多几帧"静止/重复" | 忘了接 `trim_latent` | 把 `trim_latent` 接到 `TrimVideoLatent.trim_amount` |
| 参考图完全没起作用 | 参考图被缩放、或用的是第二张之后 | 只用第一张，先裁成与 `width:height` 同比例 |
| 重绘区域边缘有硬边 | 遮罩按 8×8 块降采样 | 遮罩边缘做羽化（模糊几个像素） |
| 控制视频帧数不够 | 不足 `length` 会被灰色填充 | 确保 `control_video` 帧数 ≥ `length`，或同步调小 `length` |
| 跟随太强、画面"糊住" | `strength` 过大（默认 1.0） | 调小可减弱控制，幅度以小步试为主；具体档位需自己对比出片，本节点文档不给未经实测的推荐值 |
| 显存暴涨 | 接了 `control_video` + `control_masks` + 参考图，条件通道翻倍 | 降分辨率/帧数，或去掉参考图 |

---

## 7. 相关节点

| 节点 | 关系 |
|---|---|
| `TrimVideoLatent` | 剪掉参考图造成的额外帧，**必需配套** |
| `WanImageToVideo` | 只做首帧条件，不含视频控制 |
| `WanFirstLastFrameToVideo` | 首尾帧条件 |
| `LoadVideo` / `GetVideoComponents` | 把输入视频拆成帧序列喂给 `control_video` |
