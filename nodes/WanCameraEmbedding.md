# WanCameraEmbedding

> 一句话：选一个预设运镜（推、拉、摇、移、环绕），生成 Wan 相机控制节点需要的 embedding。

| 项 | 值 |
|---|---|
| 节点 ID | `WanCameraEmbedding` |
| 分类 | `model/conditioning/wan/camera` |
| 源码 | `ComfyUI\comfy_extras\nodes_camera_trajectory.py` 第 155-210 行左右 |
| 核对版本 | ComfyUI 0.46.0 |

---

## 1. 用途

Wan 的运镜能力不是靠提示词实现的，而是靠**相机参数**。这个节点把"Pan Left / Zoom In"这类预设翻译成模型能消费的 embedding，再交给 `WanCameraImageToVideo`。

---

## 2. 输入

| 端口 | 类型 | 必填 | 默认 | 范围 | 说明 |
|---|---|---|---|---|---|
| `camera_pose` | COMBO | 是 | `Static` | 见下表 9 项 | 运镜类型 |
| `width` | INT | 是 | 832 | 16 ~ MAX，步长 16 | 必须与主节点一致 |
| `height` | INT | 是 | 480 | 16 ~ MAX，步长 16 | 同上 |
| `length` | INT | 是 | 81 | 1 ~ MAX，步长 4 | 必须与主节点一致 |
| `speed` | FLOAT | 否 | 1.0 | 0 ~ 10，步长 0.1 | 运镜速度 |
| `fx` / `fy` / `cx` / `cy` | FLOAT | 否 | 0.5 | 0 ~ 1 | 内参（高级项），一般不动 |

### `camera_pose` 只有这 9 个选项

| 选项 | 效果 |
|---|---|
| `Static` | 固定机位 |
| `Pan Up` / `Pan Down` | 向上 / 向下摇 |
| `Pan Left` / `Pan Right` | 向左 / 向右摇 |
| `Zoom In` / `Zoom Out` | 推近 / 拉远 |
| `Anti Clockwise (ACW)` | 逆时针环绕 |
| `ClockWise (CW)` | 顺时针环绕 |

源码里每个预设对应一组角度（`angle`）与平移（`T`），基准是 `base_angle = π/3`、`base_T_norm = 1.5`，再按 `speed` 缩放。

---

## 3. 输出

| 端口 | 类型 | 说明 |
|---|---|---|
| `camera_embedding` | WanCameraEmbedding | 给 `WanCameraImageToVideo.camera_conditions` |
| `width` / `height` / `length` | INT | **原样透传输入值**，方便直接连线保证三处一致 |

---

## 4. 常见坑

| 现象 | 原因 | 处理 |
|---|---|---|
| 运镜没效果 | 主节点没接 `camera_conditions` | 把 `camera_embedding` 接上 |
| 画面撕裂/抖动 | 本节点与 `WanCameraImageToVideo` 的 width/height/length 不一致 | 直接连本节点的三个透传输出 |
| 运镜过快 | `speed` 偏大 | 降到 0.5~1.0 试 |

---

## 5. 相关节点

| 节点 | 关系 |
|---|---|
| `WanCameraImageToVideo` | 消费本节点的输出 |
| `CreateCameraInfo` / `CreateCameraOrbit` / `CameraAngle` | 另一种"自由指定机位/环绕"的 3D 路线，与本节点的预设路线不同 |
