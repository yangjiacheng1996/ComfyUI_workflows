# FrameInterpolate

> 一句话：在相邻两帧之间插出中间帧，把 16fps 变成 32fps、64fps。

| 项 | 值 |
|---|---|
| 节点 ID | `FrameInterpolate` |
| 显示名 | Run Frame Interpolation Model |
| 分类 | `video` |
| 源码 | `ComfyUI\comfy_extras\nodes_frame_interpolation.py` 第 77-197 行 |
| 核对版本 | ComfyUI 0.46.0 |

---

## 1. 用途

给视频"补帧"。对短视频最直接的价值：**同样的生成帧数，观感更流畅**。

它只处理画面中间帧，不做超分、不改分辨率。

---

## 2. 输入

| 端口 | 类型 | 必填 | 默认 | 范围 | 说明 |
|---|---|---|---|---|---|
| `interp_model` | INTERP_MODEL | 是 | — | — | 来自 `FrameInterpolationModelLoader` |
| `images` | IMAGE | 是 | — | — | 输入帧序列 |
| `multiplier` | INT | 是 | 2 | 2 ~ 16 | 每两帧之间插几倍 |

---

## 3. 输出

| 端口 | 类型 | 说明 |
|---|---|---|
| `IMAGE` | IMAGE | 插值后的帧序列 |

**帧数公式（源码第 130-131 行）**：

```
输出帧数 = (输入帧数 - 1) × multiplier + 1
```

例：81 帧、倍率 2 → (81-1)×2+1 = **161 帧**。
输出帧率 = 原帧率 × multiplier（16fps × 2 = 32fps）。

---

## 4. 内部行为（源码核对）

1. 输入少于 2 帧、或 `multiplier < 2` → **原样返回**；
2. 对每一对相邻帧，按 `t = k/multiplier`（k = 1…multiplier-1）合成中间帧；
3. 优先用模型的 `forward_multi_timestep`（一次算出多个 t，更快）；OOM 时自动退回逐个 t 计算；
4. 小批量推理，**OOM 会自动把 batch 减半**重试；
5. 结果按 `[总帧数, H, W, 3]` 输出，并 clamp 到 0~1。

---

## 5. 典型用法

```
Wan 2.2 5B 生成 81 帧（16fps）
   → RelayVSR x2 超分
   → FrameInterpolate(multiplier=2)
   → 161 帧 @ 32fps → SaveVideo
```

**顺序很重要**：先超分、后补帧。
反过来（先补帧再超分）会让超分模型多处理一倍的帧，慢一倍，而且补出来的中间帧本身是插值结果，再超分收益不大。

---

## 6. 常见坑

| 现象 | 原因 | 处理 |
|---|---|---|
| 快速动作出现"糊影"/重影 | 倍率过高，两帧位移太大 | 降到 2；或用 `rife_*_heavy` |
| 输出帧数不符预期 | 忘了公式是 `(N-1)×m+1` | 按公式反算 |
| 时间明显变长 | 帧数变多，但 `SaveVideo` 的帧率没跟着改 | 保存时把 fps 也乘以 multiplier，否则视频会变慢动作 |
| 显存不足 | 一次处理帧数太多 | 节点会自动降 batch；仍失败就先拆段 |
| 字幕/文字被插糊 | 画面里有高对比小字 | 补帧对文字不友好，尽量在补帧后再叠字幕 |

---

## 7. 相关节点

| 节点 | 关系 |
|---|---|
| `FrameInterpolationModelLoader` | 提供模型 |
| `RelayVSRConditioning` / `VSRDecode` | 通常先做超分 |
| `CreateVideo` / `SaveVideo` | 指定输出帧率时用（fps 要乘上倍率） |
