# 新鲜 ComfyUI 应该安装哪些软件

> 适用对象：本项目人类管理者
> 目标环境：`D:\ComfyUI_windows_portable`（ComfyUI 便携版 0.46.0，RTX 3090 24GB，Windows）
> 编写日期：2026-12-03
> 数据说明：GitHub 星数 / 最近提交时间为 **2026-12-03 实测**；「内置能力」一栏均来自本机 `ComfyUI\comfy_extras\` 源码核对，不引用二手教程。

---

## 0. 结论速览

| 类别 | 必装 | 按需 | 不建议新装 |
|---|---|---|---|
| 系统软件 | NVIDIA 驱动、Chrome 143+、Git、7-Zip、FFmpeg | aria2、VS Code | CUDA Toolkit、独立 Python、Visual Studio |
| 插件 | 已在用：ComfyUI-Manager | Impact Pack（+Subpack）、KJNodes、rgthree-comfy、cg-use-everywhere、Custom-Scripts、controlnet_aux、VideoHelperSuite、GGUF | ComfyUI_essentials、IPAdapter_plus、AnimateDiff-Evolved、（WAS Node Suite） |
| 模型 | 先跑通**官方内置模板**对应的那一套 | 再按需扩 | 一次性囤几十个模型 |

**一句话**：2026 年的 ComfyUI 内核已经内置了视频输入输出、帧插值、抠图、SAM3 跟踪、深度估计、放大、音频、文字叠加等能力，**"装几十个节点包"的旧习惯已经不适用**。新鲜环境真正缺的是：驱动、浏览器、解压工具、FFmpeg，以及 4~8 个高频插件。

---

## 1. 为什么这份清单和两年前的教程不一样

本机 `ComfyUI\comfy_extras\` 目录下（0.46.0）已经直接提供：

| 能力 | 内置节点类（源码核对） | 以往需要装的插件 |
|---|---|---|
| 视频读写与剪辑 | `LoadVideo`、`SaveVideo`、`SaveWEBM`、`CreateVideo`、`ConcatenateVideo`、`GetVideoComponents`、`VideoSlice`、`VideoTrim`、`VideoCrop` | VideoHelperSuite |
| 帧插值 | `FrameInterpolationModelLoader`、`FrameInterpolate` | ComfyUI-Frame-Interpolation |
| 抠图 | `LoadBackgroundRemovalModel`、`RemoveBackground` | rembg 类插件 |
| 视频跟踪 / 分割 | `SAM3_Detect`、`SAM3_VideoTrack`、`SAM3_TrackToMask` | SAM / Impact 分割链 |
| 深度与几何 | `LoadDA3Model`、`DA3Inference`、`DA3GeometryToMesh` | Depth-Anything 系列插件 |
| 放大 | `UpscaleModelLoader`、`ImageUpscaleWithModel` | 一直内置，无需插件 |
| 音频 | `LoadAudio`、`SaveAudio*`、`AudioConcat`、`AudioMerge`、`TrimAudioDuration` 等 20+ 个 | 音频类插件 |
| 文字叠加 | `TextOverlay` | 各类文字节点 |
| 视频模型 | Wan 2.2 全家桶（`Wan22ImageToVideoLatent`、`WanVaceToVideo`、`WanAnimateToVideo` 等）、LTX、Hunyuan、Kandinsky5、MiniMax H3、Humo | 各家 Wrapper 插件 |

另外，本机 `comfyui_workflow_templates_json` 里有 **707 个官方工作流模板**，其中 `video_*` 前缀（本地可跑，非 `api_*` 云端节点）就覆盖了 Wan 2.1/2.2、LTX 2.3/2.5、Hunyuan Video 1.5、Kandinsky5、MiniMax H3 等。

所以正确的思路是：**先看官方模板能跑什么 → 缺什么补什么**，而不是先装一堆插件再找活干。

---

## 2. 系统级软件（装完再碰 ComfyUI）

### 2.1 NVIDIA 驱动 —— 必装，且必须够新

| 项目 | 本机实测 |
|---|---|
| GPU | NVIDIA GeForce RTX 3090，24576 MiB |
| 驱动版本 | `621.40` |

官方要求：便携版自带 PyTorch 2.14.1 + CUDA 13.0（cu130）；**若 ComfyUI 起不来，第一件事是更新显卡驱动**（`run_nvidia_gpu.bat` 的报错提示原话就是这条）。驱动过旧会直接导致 `c10.dll` / CUDA 初始化失败。

> 不需要单独安装 CUDA Toolkit。PyTorch 的 wheel 已经自带 CUDA 运行时，额外装 Toolkit 不会更快，反而可能造成版本冲突。

### 2.2 浏览器 —— 必装，Chrome 143 以上

官方系统需求写明：**推荐 Google Chrome 143 或更高版本**，并明确「Chrome 142 及更早版本存在已知问题，会导致 ComfyUI 界面显示异常和性能问题」。

这条容易被忽略，但它直接决定 Manager 面板能否正常点开。Edge 基于同内核通常也能用，但官方只对 Chrome 做了版本承诺。

### 2.3 Git for Windows —— 必装（本机已装）

| 项目 | 实测 |
|---|---|
| 版本 | `git 2.56.1.windows.1` |
| 路径 | `C:\Program Files\Git\cmd\git.exe` |

Manager 装自定义节点、检查节点更新，底层都用 GitPython 调 `git.exe`。Manager 的 `config.ini` 里 `git_exe` 留空即用系统 PATH 中的 git —— **本机已满足，无需配置**。

### 2.4 7-Zip —— 必装（本机未装）

| 检查结果 |
|---|
| `7z` 不在 PATH，未安装 |

用途：解压 `.7z` 模型包、`.7z` 节点包、以及 ComfyUI 便携版本身（官方发行包就是 7z）。用 Windows 自带解压去处理 7z 会失败或损坏大文件。

### 2.5 FFmpeg —— 强烈建议装（本机未装，但核心不依赖它）

这是最容易被误解的一条，分清楚两件事：

1. **ComfyUI 内核不需要外部 ffmpeg。** 内核的 `SaveVideo` / `LoadVideo` 用的是 PyAV（`requirements.txt` 中 `av>=17.0.0`，本机已装 **PyAV 19.0.2**），视频编解码在 Python 里完成。
2. **VideoHelperSuite 需要外部 ffmpeg。** 它的源码里是 `subprocess.Popen` 直接调用 ffmpeg（`videohelpersuite\utils.py` 的 `ffmpeg_path`），`Video Combine` 节点合视频、浏览器内预览转码都依赖它。

**但本项目的实际需求不止于插件**：你要往短视频平台投稿，必然要做合并、裁切竖屏 1080×1920、压缩到平台体积上限、抽音轨、改码率。这些用命令行 ffmpeg 最快最稳，而且在 ComfyUI 之外就能做，不占用显存。

建议：装 **gyan.dev 的 "release essentials" 构建**（体积小、够用），安装时勾选「Add to PATH」。

### 2.6 aria2 —— 可选

> 国内网络的镜像配置（`HF_ENDPOINT` 等）集中在 `reports\最适合RTX3090的各模型量化版本一览.md` 第 5.1 节，本文不重复写，避免两处配置漂移。

Manager 支持用 aria2 做下载器，但**不是装了就能用**：官方文档 `docs/en/use_aria2.md` 要求额外启动 aria2 的 RPC 服务，并设置两个环境变量：

```
COMFYUI_MANAGER_ARIA2_SERVER=http://127.0.0.1:6800
COMFYUI_MANAGER_ARIA2_SECRET=***
```

结论：**第一周别装**。等确实被大模型下载速度卡住，再单独花时间配 RPC。日常小文件用浏览器下载已经够。

### 2.7 文本编辑器 —— 必装

要频繁改 `ComfyUI\user\__manager\config.ini`、`run_nvidia_gpu.bat`、工作流 JSON。**不要用记事本**（编码/换行容易出问题），VS Code 或 Notepad++ 任选。

### 2.8 明确不需要的

| 软件 | 为什么不需要 |
|---|---|
| 独立 Python 3.x | 便携版自带 `python_embeded`（3.13.14）；另装一套只会让"依赖装错环境" |
| CUDA Toolkit / cuDNN | torch 的 cu130 wheel 已自带运行时 |
| Visual Studio / Build Tools | 只有从源码编译 Triton、SageAttention 这类包时才需要，属于后期优化 |
| 各类"整合包" | 与本项目便携版重复，且会污染 PATH 和 Python 环境 |

---

## 3. 插件（自定义节点）：只补内核缺的那一块

### 3.1 已经在用

| 插件 | 状态 |
|---|---|
| ComfyUI-Manager | 已安装 `comfyui_manager==4.2.2`，`--enable-manager` 已写入 `run_nvidia_gpu.bat`（详见 `reports/ComfyUI_Manager安装说明.md`） |

Manager 是唯一的安装入口：装插件、装模型、更新节点、看"缺少节点"，都在它的面板里点。

### 3.2 建议装（4 个，覆盖日常 80% 的缺口）

| 插件 | 星数 | 最近提交 | 补什么缺 | 注意 |
|---|---|---|---|---|
| `ltdrdata/ComfyUI-Impact-Pack` | 3,394 | 2026-12-03 | 检测器 + Detailer（局部重绘）+ SEGS 分割链 | 装完建议同时装 Subpack；SAM2 需另装 `requirements-sam2.txt` |
| `ltdrdata/ComfyUI-Impact-Subpack` | 406 | 2026-11-30 | `UltralyticsDetectorProvider`（人脸/手部等检测） | UltraLytics 检测器在 Subpack 里，不在主包；V8.0 起不再随主包自动安装 |
| `kijai/ComfyUI-KJNodes` | 3,519 | 2026-12-01 | 通用工具集：掩码、调度、条件、视频辅助 | 高频依赖，很多工作流模板引用了它的节点 |
| `rgthree/rgthree-comfy` | 3,728 | 2026-10-30 | 工作流易用性：Power Lora Loader、Context、种子控制 | 纯前端 + 轻量后端，风险低 |

再加两个"几乎必装"的（合计 6 个）：

| 插件 | 星数 | 最近提交 | 补什么缺 |
|---|---|---|---|
| `chrisgoringe/cg-use-everywhere` | 1,046 | 2026-12-01 | 跨节点连线复用（免去重复拉线） |
| `pythongosssss/ComfyUI-Custom-Scripts` | 3,246 | 2026-02-12 | 界面增强：节点自动补全、收藏、右键菜单改进 |

> 关于 Custom-Scripts：最近提交是 2026-02，距离现在约 10 个月，但它是纯前端脚本类插件，不碰 torch/CUDA，**版本漂移风险低**，可以放心用。这也是判断"老插件还能不能用"的正确标准——看它是否触及底层依赖，而不是只看日期。

### 3.3 按需装（用到才装）

| 插件 | 星数 | 最近提交 | 什么时候才需要 |
|---|---|---|---|
| `Fannovel16/comfyui_controlnet_aux` | 4,307 | 2026-11-17 | 要做 ControlNet 预处理（Canny、深度、OpenPose 骨架）时。内核有 ControlNet 加载，但不含这些预处理器 |
| `Kosinkadink/ComfyUI-VideoHelperSuite` | 1,949 | 2026-11-24 | 需要 `Video Combine` 的成片导出、带音频合成、浏览器内视频预览时。**必须先装 FFmpeg** |
| `city96/ComfyUI-GGUF` | 4,309 | 2026-01-12 | 显存吃紧、想跑 GGUF 量化模型时。3090 有 24GB，先不装也行 |
| `kijai/ComfyUI-WanVideoWrapper` | 6,849 | 2026-11-13 | 内核 Wan 节点不够用（需要更细的采样控制、多段拼接、特定加速）时。**内核已内置 Wan 2.2 的主要节点（I2V、VACE、Animate 等），先别装** |
| `WASasquatch/was-node-suite-comfyui` | 1,907 | 2026-12-03 | 需要大量图像/文本/逻辑小工具时。注意这是 **v3 Reborn 重写版**，与老教程里的 WAS 不是一套 |

### 3.4 暂不建议新装（不是"不能用"，是"新环境别先装"）

| 插件 | 星数 | 最近提交 | 判断 |
|---|---|---|---|
| `cubiq/ComfyUI_essentials` | 1,221 | 2025-04-14 | 约 20 个月未更新。功能与内核重叠度高，新环境先不装 |
| `cubiq/ComfyUI_IPAdapter_plus` | 6,201 | 2025-04-14 | 同上。且它服务于 SD1.5/SDXL 时代的 IPAdapter 生态；Flux/Qwen 时代的人物一致性主要靠参考图 + 编辑模型，不是它的主场 |
| `Kosinkadink/ComfyUI-AnimateDiff-Evolved` | 3,577 | 2026-07-28 | SD1.5 时代的动画方案，已被 Wan 2.2 这类视频模型取代。**只在复刻老工作流时装** |
| `Fannovel16/ComfyUI-Frame-Interpolation` | 1,100 | 2026-03-29 | 内核已有 `FrameInterpolate`，功能重叠 |

> 星数高 ≠ 该装。IPAdapter_plus 有 6.2k 星，但它的高星来自 2023-2024 年，最近提交停在 2025-04。**看"最近提交"比看星数更能判断当下该不该装。**

---

## 4. 模型：比插件更决定成败

插件决定"能不能做"，模型决定"做得好不好"。但模型不是"装软件"，本项目有硬规则（见第 6 节）。

### 4.1 先用官方模板跑通，再谈扩展

本机内置 707 个官方模板。打开 ComfyUI 后的 **Workflow → Browse Templates**（工作流模板）即可看到；模板里每个模型都带下载入口。

本地可跑的模板（节选，`video_*` 前缀，非 `api_*` 云端）：

| 方向 | 模板示例 | 说明 |
|---|---|---|
| 文生视频 | `video_wan2_2_14B_t2v`、`video_wan2_2_5B_ti2v`、`video_ltx2_5_t2v`、`video_hunyuan_video_1.5_720p_t2v` | Wan 2.2 的 5B 版对显存更友好 |
| 图生视频 | `video_wan2_2_14B_i2v`、`video_ltx2_3_i2v`、`video_kandinsky5_i2v` | 漫剧/短视频主力 |
| 首尾帧 | `video_wan2_2_14B_flf2v`、`video_ltx2_5_flf2v` | 做转场、衔接 |
| 视频编辑 | `video_wan_vace_14B_v2v`、`video_wan_vace_inpainting`、`video_wan_animate2` | 换装、抠人、动作驱动 |
| 带声视频 | `video_wan2_2_14B_s2v`、`video_humo` | 口播类 |
| 图像 | `image_qwen_image`、`image_qwen_Image_2512`、`image_z_image`、`image_chroma_text_to_image` | 2026 年本地图像主力 |
| 3D | `3d_hunyuan3d_image_to_model`、`3d_hunyuan3d_multiview_to_model` | 需要 3D 资产时 |

### 4.2 24GB（RTX 3090）的现实约束

- Wan 2.2 **14B** 系列属于大模型，靠 ComfyUI 的动态显存 + 异步 offload 才能跑；**5B（TI2V）** 更轻松，适合先跑通流程。
- 3090 是 Ampere 架构，**`--fast` 里的 fp8 相关加速（`fp8_matrix_mult`）对它是无效的**——fp8 硬件加速要 Ada（40 系）及以上。别被教程里的"开 fp8 提速一倍"误导。
- 具体显存占用随分辨率、帧数、帧率变化很大，**不做没有实测的推荐**。先按模板默认参数跑通，再逐项加码（分辨率 → 帧数 → 步数）。

### 4.3 模型落地流程（遵循 `AGENTS.md`）

**下载即就位**（浏览器 / aria2 / hf / Manager 任选）：

```
D:\ComfyUI_windows_portable\ComfyUI\models\<对应子目录>
（如 diffusion_models、text_encoders、vae、loras）
```

模型一律直接下到这个目录，不再经过任何中转盘。Manager 面板的 `Install Models` 落点也是这里，两者一致。

> 国内网络怎么下、镜像怎么配（`HF_ENDPOINT` / ModelScope 直链 / aria2 命令），见 `reports\最适合RTX3090的各模型量化版本一览.md` 第 5.1 节。

现状核对：

- `ComfyUI\models\` 目前只有约 14.7MB 文件（配置/预览类），**没有任何可用模型**。所以新鲜环境真正的"第一步"是下模型，不是装插件。

> 规则已明确（`AGENTS.md`）：模型直接下到 `ComfyUI\models` 对应子目录；**不使用 `extra_model_paths.yaml`，不建软链接**。这样"ComfyUI 里看到什么就是什么"，不会出现"改了别处没同步、ComfyUI 读到旧文件"这类隐蔽故障。

---

## 5. 安装顺序（人类执行）

按这个顺序做，每步都能验证，出问题容易定位：

| 步骤 | 动作 | 验证方式 |
|---|---|---|
| 1 | 更新 NVIDIA 驱动 | `nvidia-smi` 能看到驱动版本与 24576 MiB 显存 |
| 2 | 装 Chrome（≥143）、7-Zip、FFmpeg（勾选加入 PATH） | 新开命令行分别执行 `chrome --version`、`7z`、`ffmpeg -version` |
| 3 | 双击 `run_nvidia_gpu.bat`，确认 ComfyUI 与 Manager 正常 | 出现 `[START] ComfyUI-Manager`，界面有 Manager 入口 |
| 4 | 浏览器打开模板，选一个**小模型**的图像模板跑通 | 能出图即环境正常 |
| 5 | 在 Manager 里装第 3.2 节的 4~6 个插件，重启 | 启动日志无 `IMPORT FAILED` |
| 6 | 跑一个官方视频模板（先从 5B/轻量模板开始） | 能出视频，`ComfyUI\output\` 有文件 |
| 7 | 再按需装 3.3 节的插件 | 装一个、验一个，别批量 |

**批量安装是幻觉来源**：一次装十个包，报错时你无法判断是谁的问题，回滚也无从下手。

---

## 6. 与 `AGENTS.md` 的衔接

1. **执行权归人类**：本文只列清单和理由，所有安装动作（驱动、软件、模型复制、节点安装）由你亲手触发。Manager 的安装按钮也由你点。
2. **模型路径规则**：一律直接下到 `D:\ComfyUI_windows_portable\ComfyUI\models` 对应子目录（手工下载与 Manager `Install Models` 落点一致）。禁止 `extra_model_paths.yaml` 与软链接。
3. **不做未经验证的承诺**：本文所有版本号、星数、提交时间均可复核；涉及"性能提升多少"这类结论，本文一律不给数字，等你实测后再写进 `experience/`。

---

## 7. 验收清单

- [ ] `nvidia-smi` 正常，驱动为最新稳定版
- [ ] Chrome ≥ 143
- [ ] `git --version`、`7z`、`ffmpeg -version` 三条命令均可用
- [ ] `run_nvidia_gpu.bat` 启动后出现 `[START] ComfyUI-Manager`
- [ ] Manager 面板能打开 `Custom Nodes Manager` 与 `Install Missing Custom Nodes`
- [ ] 官方图像模板能出图
- [ ] 官方视频模板能出视频
- [ ] `ComfyUI\output\` 有产物，`ComfyUI\user\comfyui.log` 无 `IMPORT FAILED`

---

## 8. 避坑清单

| 坑 | 正确做法 |
|---|---|
| 按老教程 `git clone` Manager 到 `custom_nodes` | Manager v4 是 pip 包；旧目录会被内核主动跳过 |
| 装一堆"万能节点包" | 先查内核是否已内置（本文第 1 节） |
| 用 Windows 自带解压处理 7z / 大模型包 | 装 7-Zip |
| 为了"更快"装 CUDA Toolkit | 不需要，torch wheel 自带 |
| 在 3090 上追 fp8 加速 | fp8 需 Ada 架构 |
| 用记事本改 `config.ini` | 用 VS Code / Notepad++，注意保持 UTF-8 |
| 一次装十个插件 | 一次一个，装完重启验证 |
| 把模型下到别处再想办法 | 直接下到 `ComfyUI\models` 对应子目录，不要绕中转盘 |

---

## 9. 参考来源

| 来源 | 用于核实 |
|---|---|
| https://docs.comfy.org/installation/system_requirements | Chrome 143+、Python 3.12-3.14、cu130、驱动更新建议 |
| `ComfyUI\comfy_extras\`（本机 0.46.0 源码） | 内置节点能力（视频/插值/抠图/SAM3/深度/音频/文字） |
| `ComfyUI\requirements.txt`、`site-packages\av` | 内核视频编解码依赖 PyAV 19.0.2，非外部 ffmpeg |
| `python_embeded\Lib\site-packages\comfyui_workflow_templates_json\templates\` | 707 个官方模板及本地可跑视频模板清单 |
| `ComfyUI\comfy\cli_args.py` | `--enable-manager`、`--reserve-vram`、`--fast`（`fp16_accumulation`/`fp8_matrix_mult`/`cublas_ops`/`autotune`）、`--use-sage-attention` |
| GitHub API（2026-12-03 查询） | 各插件星数与最近提交时间 |
| https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite | `subprocess` 调用 ffmpeg、`Video Combine` 行为 |
| https://github.com/ltdrdata/ComfyUI-Impact-Pack | V9.1 SAM3 支持、SAM2 需单独安装、Ultralytics 在 Subpack |
| https://github.com/Comfy-Org/ComfyUI-Manager/blob/main/docs/en/use_aria2.md | aria2 需 RPC 服务与两个环境变量 |
| https://pypi.org/project/comfyui-manager/ | Manager v4 改为 pip 安装 |
