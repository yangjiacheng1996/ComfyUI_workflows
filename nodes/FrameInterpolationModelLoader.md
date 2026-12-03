# FrameInterpolationModelLoader

> 一句话：从 `models\frame_interpolation\` 里挑一个补帧模型（RIFE 或 FILM）加载进来。

| 项 | 值 |
|---|---|
| 节点 ID | `FrameInterpolationModelLoader` |
| 显示名 | Load Frame Interpolation Model |
| 分类 | `model/loaders` |
| 源码 | `ComfyUI\comfy_extras\nodes_frame_interpolation.py` 第 17-74 行 |
| 核对版本 | ComfyUI 0.46.0 |

---

## 1. 用途

补帧模型的"文件选择器"。选中后交给 `FrameInterpolate` 使用。

---

## 2. 输入

| 端口 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `model_name` | COMBO | 是 | 下拉列表来自 `models\frame_interpolation\` 目录，**文件放错目录这里就看不到** |

---

## 3. 输出

| 端口 | 类型 | 说明 |
|---|---|---|
| `INTERP_MODEL` | INTERP_MODEL | 传给 `FrameInterpolate.interp_model` |

---

## 4. 内部行为（源码核对）

1. 从 `frame_interpolation` 目录读 safetensors；
2. **按权重键名自动判断模型类型**：
   - 含 `extract.extract_sublevels.convs.0.0.conv.weight` → 当作 **FILM**；
   - 否则尝试 **RIFE**（会做 `module.` / `flownet.` 前缀替换、`block{i}` → `blocks.{i}` 改名，并识别 head/channels 配置）；
3. 显卡支持 fp16 就用 fp16；
4. 识别失败会直接抛 `Unrecognized frame interpolation model format`。

---

## 5. 可用模型（官方仓库 `Comfy-Org/frame_interpolation`）

| 文件 | 大小 | 说明 |
|---|---|---|
| `rife_v4.25.safetensors` | 0.02GB | 标准版，先用它 |
| `rife_v4.25_lite.safetensors` | 0.02GB | 更轻，质量略低 |
| `rife_v4.25_heavy.safetensors` | 0.08GB | 更重，运动复杂时更稳 |
| `rife_v4.26*.safetensors` | 0.02~0.08GB | 新版本 |
| `film_net_fp16.safetensors` | 0.06GB | FILM，大位移场景更擅长 |

---

## 6. 常见坑

| 现象 | 原因 | 处理 |
|---|---|---|
| 下拉列表是空的 | 文件没放到 `models\frame_interpolation\` | 放对目录后重启 ComfyUI |
| 报"无法识别的格式" | 下载的不是 Comfy 打包版，或文件损坏 | 换官方仓库的文件 |
| 加载后显存不释放 | 模型会常驻（很小，可忽略） | 无需处理 |

---

## 7. 相关节点

| 节点 | 关系 |
|---|---|
| `FrameInterpolate` | 实际执行补帧 |
| `VideoDeflicker` | 补帧后如仍有明暗跳变，可再补一步去闪 |
