# ComfyUI Manager 安装说明

> 适用对象：本项目人类管理者
> 目标环境：`D:\ComfyUI_windows_portable`（ComfyUI Windows 便携版，NVIDIA GPU）
> 本文档状态：安装已完成并验证，可复用为“重装/迁移/故障恢复”手册
> 编写日期：2026-12-03

---

## 1. 结论摘要

ComfyUI Manager 已安装完成。**采用 pip 包方式安装，不是传统的 `git clone` 到 `custom_nodes`**。这符合 Manager V4 之后的新架构。

| 项目 | 实际值 |
|---|---|
| Manager 包名 | `comfyui_manager` |
| 已安装版本 | `4.2.2`（由 ComfyUI 官方 `manager_requirements.txt` 锁定） |
| 安装位置 | `D:\ComfyUI_windows_portable\python_embeded\Lib\site-packages\comfyui_manager\` |
| 启用方式 | 启动参数 `--enable-manager` |
| 启动器 | 已修改 `D:\ComfyUI_windows_portable\run_nvidia_gpu.bat` |
| 配置文件 | `D:\ComfyUI_windows_portable\ComfyUI\user\__manager\config.ini`（首次启动后生成） |
| 运行日志 | `D:\ComfyUI_windows_portable\ComfyUI\user\comfyui.log` |
| 命令行工具 | `D:\ComfyUI_windows_portable\python_embeded\Scripts\cm-cli.exe` |

**下一步动作（由人类执行）**：双击 `run_nvidia_gpu.bat`，确认界面出现 Manager 入口。详见第 6 节验证清单。

---

## 2. 安装前环境（实测）

| 项目 | 实测值 | 说明 |
|---|---|---|
| ComfyUI 版本 | `0.46.0` | 见 `ComfyUI\comfyui_version.py` |
| ComfyUI 安装方式 | git 仓库（存在 `ComfyUI\.git`） | 便于后续用 `update\update_comfyui.bat` 更新 |
| 嵌入式 Python | `3.13.14` | `python_embeded\python.exe` |
| pip | `26.3` | 已随便携版附带，无需额外安装 |
| PyTorch | `2.14.1+cu130` | CUDA 13.0 构建 |
| 前端包 | `comfyui_frontend_package 1.59.6` | Manager 新版界面由前端提供 |
| Manager 安装前状态 | **未安装** | `site-packages` 中无 `comfyui_manager`，`custom_nodes` 下也无 Manager 目录 |

关键事实：ComfyUI 0.46.0 的内核**已经内置了 Manager 的接入代码**，但**不含 Manager 本体的 Python 包**。因此“安装”这件事在本机等价于“往嵌入式 Python 里装一个 pip 包”，而不是“往 `custom_nodes` 里拷一份源码”。

---

## 3. 为什么不用 `git clone` 到 `custom_nodes`

网上大量教程仍在教：

```bat
cd ComfyUI\custom_nodes
git clone https://github.com/ltdrdata/ComfyUI-Manager
```

**这在当前版本上是错误做法**，原因有两条，均可从本机代码中直接验证：

1. **Manager V4.0 起改为 pip 安装**。官方 PyPI 描述原文：`V4.0: Modify the structure to be installable via pip instead of using git clone.`，且注明「安装最新版 ComfyUI 时会作为依赖自动安装，无需手动安装」。
2. **旧目录会被内核主动跳过**。`ComfyUI\main.py` 第 208-210 行在 `--enable-manager` 生效时调用 `comfyui_manager.should_be_disabled(module_path)`；该函数（`comfyui_manager\__init__.py` 第 68-80 行）的规则是：只要 `custom_nodes` 下的目录名包含 `comfyui-manager`，就**直接跳过不加载**，用来避免新旧两份 Manager 冲突。

同时，ComfyUI 在缺少该包时会打印明确的安装提示（`main.py` 第 119-129 行），提示内容就是使用官方锁定文件安装：

```
To use the `--enable-manager` feature, the `comfyui-manager` package must be installed first.
command:
    <python.exe> -m pip install -r <ComfyUI>\manager_requirements.txt
```

`ComfyUI\manager_requirements.txt` 全文只有一行：`comfyui_manager==4.2.2`。**它就是 ComfyUI 0.46.0 官方配套版本，直接照用，不要手工改版本号。**

> 补充：PyPI 上 `comfyui-manager` 最新版为 `4.5`（2026-11-30 发布）。本项目**不追新**：Manager 是唯一的人机交互入口，稳定性优先，跟随 ComfyUI 官方锁定版本。日后升级 ComfyUI 时，该文件会一并更新，届时再重跑同一条命令即可。

---

## 4. 实际执行的安装步骤

### 4.1 安装命令

在任意目录执行（路径均为绝对路径，不依赖当前工作目录）：

```bat
D:\ComfyUI_windows_portable\python_embeded\python.exe -m pip install --no-warn-script-location -r D:\ComfyUI_windows_portable\ComfyUI\manager_requirements.txt
```

### 4.2 本次安装结果

新增 11 个包，**未升级、未降级任何已有包**（pip 输出全部为 `Requirement already satisfied`）：

| 包 | 版本 | 用途 |
|---|---|---|
| `comfyui_manager` | 4.2.2 | Manager 本体 |
| `GitPython` | 3.2.1 | 通过 git 安装/更新自定义节点 |
| `gitdb` | 4.0.12 | GitPython 依赖 |
| `smmap` | 5.0.3 | gitdb 依赖 |
| `PyGithub` | 2.10.0 | 查询 GitHub 上的节点仓库信息 |
| `PyJWT` | 2.15.1 | PyGithub 依赖 |
| `PyNaCl` | 1.6.2 | PyGithub 依赖 |
| `cryptography` | 51.0.0 | PyJWT[crypto] 依赖 |
| `toml` | 0.10.2 | 解析 `pyproject.toml` |
| `uv` | 0.13.12 | 更快的依赖解析/安装（可选，默认仍用 pip） |
| `chardet` | 7.7.0 | 编码识别 |

已存在且被复用的关键依赖：`transformers 5.21.0`、`huggingface_hub 2.3.0`、`typer 0.27.3`、`rich 15.0.0`、`packaging 26.3`、`typing_extensions 4.16.0`、`numpy 2.5.4`、`safetensors 0.8.0`。

### 4.3 安装校验（已执行）

```bat
D:\ComfyUI_windows_portable\python_embeded\python.exe -c "import comfyui_manager;print(comfyui_manager.__file__)"
```

输出：

```
D:\ComfyUI_windows_portable\python_embeded\Lib\site-packages\comfyui_manager\__init__.py
```

能正常 import，说明包结构正确（`__init__.py` 存在——`main.py` 第 246 行会校验这一条，路径末尾不是 `__init__.py` 会被当作安装失败处理）。

### 4.4 启动器修改

文件：`D:\ComfyUI_windows_portable\run_nvidia_gpu.bat`

修改前（第 1 行）：

```bat
.\python_embeded\python.exe -s ComfyUI\main.py --windows-standalone-build
```

修改后（第 1-2 行）：

```bat
rem ComfyUI-Manager v4 (pip package: comfyui_manager) is enabled by --enable-manager.
.\python_embeded\python.exe -s ComfyUI\main.py --windows-standalone-build --enable-manager
```

**只加了一个启动参数，其余内容（报错提示、`pause`）保持原样。** 这样做的好处：人类仍然按原来的习惯双击同一个 bat 启动，不需要记新命令。

如需临时禁用 Manager（比如排查某个节点冲突），把 `--enable-manager` 删掉即可，pip 包留在环境里不会有副作用。

---

## 5. 启动参数说明（`ComfyUI\comfy\cli_args.py` 第 162-166 行）

| 参数 | 作用 |
|---|---|
| `--enable-manager` | 启用 Manager。**本项目使用这个** |
| `--enable-manager-legacy-ui` | 启用**旧版** Manager 界面，并隐含 `--enable-manager` |
| `--disable-manager-ui` | 只关掉 Manager 的界面与接口；后台定时安装任务仍会执行 |

**界面差异**：Manager 自带的前端已标记为“legacy”。默认（不加 `--enable-manager-legacy-ui`）使用的是 **ComfyUI 自带前端提供的 Manager 界面**，与本机的前端包 `1.59.6` 一致；旧界面需要额外设置环境变量 `ENABLE_LEGACY_COMFYUI_MANAGER_FRONT=true` 或使用 `--enable-manager-legacy-ui`。

建议：**保持默认（新界面）**。新界面与本机前端版本配套，功能条目和旧教程截图不完全一致属于正常现象。

---

## 6. 验证清单（首次启动时逐条核对）

启动命令：双击 `D:\ComfyUI_windows_portable\run_nvidia_gpu.bat`（**必须由人类执行**，见第 8 节）。

### 6.1 控制台

黑窗口开头应出现（与 `comfyui_manager\prestartup_script.py` 的输出一致）：

```
** ComfyUI-Manager config path: D:\ComfyUI_windows_portable\ComfyUI\user\__manager\config.ini
** Log path: D:\ComfyUI_windows_portable\ComfyUI\user\comfyui.log
[PRE] ComfyUI-Manager
...
[START] ComfyUI-Manager
```

- 看到 `[PRE]` / `[START]` 两行 → Manager 已加载。
- 若看到 `To use the --enable-manager feature, the comfyui-manager package must be installed first.` → 包没装进这个 Python 环境（检查是否用了别的解释器）。

### 6.2 界面

- 侧边栏/菜单中出现 **Manager** 入口，点开能看到 `Custom Nodes Manager`、`Install Missing Custom Nodes`、`Install Models`、`Update All` 等条目。
- 若浏览器里看不到入口：先按 `Ctrl+F5` 强制刷新缓存，再重启 ComfyUI。

### 6.3 文件系统

首次启动后应出现：

| 路径 | 内容 |
|---|---|
| `ComfyUI\user\__manager\config.ini` | Manager 主配置 |
| `ComfyUI\user\__manager\snapshots\` | 环境快照（点 `Save snapshot` 或 `Update All` 后生成） |
| `ComfyUI\user\__manager\startup-scripts\` | 待执行脚本队列（重启后生效的安装动作） |
| `ComfyUI\user\comfyui.log` | 完整启动日志（`file_logging` 默认开启） |

> 注意：Manager 的配置目录是 **`user\__manager\`**（`__` 前缀是 ComfyUI 的“系统用户”保护目录，不可通过 HTTP 端点访问，属于 V3.38 之后的安全加固），**不是**旧教程里的 `user\default\ComfyUI-Manager\`。

---

## 7. `config.ini` 常用配置项

位置：`ComfyUI\user\__manager\config.ini`，`[default]` 段。**改完必须重启 ComfyUI 生效。**

| 键 | 建议值 | 说明 |
|---|---|---|
| `security_level` | `normal` | `strong` / `normal` / `normal-` / `weak`。`normal` 禁止高危操作（回滚快照、切换旧版 ComfyUI、非 safetensors 模型下载），日常够用 |
| `allow_git_url_install` | `false` | 是否允许从任意 Git URL 安装节点。仅在回环地址（`127.0.0.1`）下才可能生效；默认拒绝 |
| `allow_pip_install` | `false` | 同上，控制独立的 `pip install` 入口 |
| `use_uv` | `true`（可选） | 用 `uv` 代替 pip 装节点依赖，速度快很多；出问题改回 `false` |
| `network_mode` | `public` | `public` / `private` / `offline`。国内直连 GitHub/HF 不稳时，配合第 9 节的镜像环境变量使用 |
| `bypass_ssl` | 保持默认（不设置） | 仅当出现 `SSL: CERTIFICATE_VERIFY_FAILED` 时才临时设 `True`，会降低安全性 |
| `windows_selector_event_loop_policy` | `True`（仅当报错时） | 若启动报 `Overlapped Object has pending operation at deallocation` 再开启 |
| `git_exe` | 留空 | 留空即使用系统 PATH 里的 git（本机 `git 2.56.1`，已可用） |

---

## 8. 与本项目 `AGENTS.md` 约束的衔接（重要）

1. **人机交互唯一通道**：Manager 面板是人类安装节点、下载模型、更新环境的可视化入口。OpenCode + VLM 不替代它——OpenCode 只负责读写文件、记录经验、写报告。
2. **执行权归人类**：`pip install` 属于“维护本机软件”，已由智能体完成；但 **ComfyUI 本体（生图/生视频）的启动、工作流运行，必须由人类亲手触发**。本次只改了启动脚本参数，没有启动过 ComfyUI。
3. **模型落地路径**：`AGENTS.md` 规定模型**一律直接下载到 `D:\ComfyUI_windows_portable\ComfyUI\models`**，按类型放进对应子目录；不再经过任何中转盘。
   Manager 面板 `Install Models` 的落点也是这里，因此**图形化安装与手工下载最终位置一致**，不存在"两份模型"的问题。
   无论哪条路径，都**不要**用 `extra_model_paths.yaml` 或软链接去改目录映射（`AGENTS.md` 已明确禁止）。
4. **发布身份**：本项目副业以个人身份发布，不办理营业执照。此约束与工具安装无关，但涉及后续“分享工作流/联网”功能时需注意不要上传含真实身份信息的素材。

---

## 9. 常见问题与处置

| 现象 | 原因 | 处置 |
|---|---|---|
| 启动日志提示“`comfyui-manager` package must be installed first” | pip 包不在当前 Python 环境 | 用绝对路径重跑第 4.1 节命令 |
| 界面无 Manager 入口 | 浏览器缓存旧前端 | `Ctrl+F5` 强刷；确认启动参数含 `--enable-manager` |
| `custom_nodes` 下有叫 `comfyui-manager` 的目录 | 按旧教程 clone 的残留 | **删掉该目录**；内核会主动跳过它，且新版与旧版并存会冲突 |
| Manager 里更新自己失败 | 旧版 git 仓库残留 / 版本错位 | 本项目为 pip 安装，更新方式改为 `pip install -U comfyui_manager==<目标版本>`，不要用 Manager 的“Update”自更新 |
| 节点安装后依赖报错 | 依赖装进了别的 Python | 确认 Manager 使用的是 `python_embeded\python.exe`（看日志里的 `** Python executable`） |
| GitHub / HuggingFace 连接超时 | 国内网络 | 先配镜像：`setx HF_ENDPOINT "https://hf-mirror.com"`（重开终端生效）。该变量同时作用于 `hf` 命令与 Manager 的模型下载（源码见 `manager_downloader.py` 第 51-53 行）。完整配置见 `reports\最适合RTX3090的各模型量化版本一览.md` 第 5.1 节；GitHub 侧可用 `GITHUB_ENDPOINT`；也可在 `config.ini` 设 `network_mode = offline` 只用本地缓存 |
| 多客户端访问被 403 | Manager 检测到多个来源 IP | Manager 中间件会对多来源请求做拦截（`create_middleware`）；只在本机 `127.0.0.1` 单浏览器使用即可 |
| 启动报 `Overlapped Object has pending operation...` | Windows 事件循环 | `config.ini` 设 `windows_selector_event_loop_policy = True` |
| `SSL: CERTIFICATE_VERIFY_FAILED` | 证书链问题 | `config.ini` 设 `bypass_ssl = True`（临时） |

---

## 10. 升级、回滚与卸载

### 升级（推荐方式：跟随 ComfyUI 官方锁定版本）

```bat
D:\ComfyUI_windows_portable\python_embeded\python.exe -m pip install -U -r D:\ComfyUI_windows_portable\ComfyUI\manager_requirements.txt
```

（`-U` 仅在官方文件版本号被更新后才有实际效果；平时无需执行。）

### 临时停用

编辑 `run_nvidia_gpu.bat`，删除 `--enable-manager`，重启即可。包保留在环境里，不影响 ComfyUI 正常运行。

### 完整卸载

```bat
D:\ComfyUI_windows_portable\python_embeded\python.exe -m pip uninstall comfyui_manager
```

然后：
1. 删除 `run_nvidia_gpu.bat` 中的 `--enable-manager`；
2. 删除 `D:\ComfyUI_windows_portable\ComfyUI\user\__manager\`（配置/快照/待执行脚本）；
3. 确认 `custom_nodes` 下没有 `comfyui-manager` 目录。

> 卸载不会影响已安装的自定义节点与模型文件。

---

## 11. 备份建议

`user\__manager\` 里有 `config.ini`、`snapshots\`（环境快照）、`channels.list` 等“重建环境所需”的小体积文本。建议在通过 Manager 装好一套可用环境后：

1. 在 Manager 里点一次 `Save snapshot`；
2. 把 `ComfyUI\user\__manager\snapshots\` 连同 `config.ini` 复制一份到 NAS。

这样即使以后环境被破坏，也能凭快照恢复节点版本组合，而不是靠记忆逐个重装。

---

## 12. 参考来源

| 来源 | 用途 |
|---|---|
| `D:\ComfyUI_windows_portable\ComfyUI\main.py` 第 119-129、208-210、242-252 行 | Manager 加载逻辑与缺失提示（本机实测代码） |
| `D:\ComfyUI_windows_portable\ComfyUI\comfy\cli_args.py` 第 162-166、321-323 行 | 启动参数定义 |
| `D:\ComfyUI_windows_portable\ComfyUI\manager_requirements.txt` | 官方锁定版本 `comfyui_manager==4.2.2` |
| `python_embeded\Lib\site-packages\comfyui_manager\__init__.py`、`prestartup_script.py` | 启动流程、日志路径、`config.ini` 路径、禁用旧目录规则 |
| https://pypi.org/project/comfyui-manager/ | V4.0 起改为 pip 安装的官方说明、前端 legacy 说明 |
| https://github.com/ltdrdata/ComfyUI-Manager | 使用说明、`config.ini` 配置项、安全策略 |
| https://github.com/Comfy-Org/ComfyUI-Manager | V4 源码仓库（nightly 手动安装方式） |
