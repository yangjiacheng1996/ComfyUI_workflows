> 本文件是面向编程智能体（AI Agent）与人类协作者的最高层操作指南。
> 面向对象：OpenCode / Cline / Claude Code / Cursor 等智能体，以及参与贡献的人类开发者。
> 适用范围：仓库全部分支的全部文件。
> 与 README.md 的关系：README.md 面向读者（项目是什么、为什么）；AGENTS.md 面向编程智能体。
> 冲突优先级：AGENTS.md > 各个子目录下的规范文件 > README.md。若两者矛盾，以本文件为准，并顺手修正 README。

# 为什么创建本项目？
通过本机大显卡（显存>=24GB）+ ComfyUI 生成视频，投送短视频、漫剧平台获取人民币收益。视频是载体，赚钱是目标。

# 组织架构
我（人类）负责提出需求、管理一切（IT硬件、美术资产、图文、检查短视频质量、成本、收益）、重大决策、提出建设性意见、执行ComfyUI工作流。
OpenCode+VLM视觉大模型（MiniMax-M3.1-Flash、Deepseek-v4.1-Flash-1017）负责下载模型、维护本机软件、读写本项目所有文件、读写`D:\ComfyUI_windows_portable\`文件夹中的所有文件、但是不允许执行任何文件。
ComfyUI负责生图和生视频，下载地址是https://github.com/Comfy-Org/ComfyUI/releases/download/v0.47.0/ComfyUI_windows_portable_nvidia.7z  。
人机交互：所有程序执行交给我（人类）来触发，不允许OpenCode擅自执行任何程序和工作流。因为在生图和生视频时，人机交互的唯一方式是通过ComfyUI Manager可视化。如果OpenCode自己后台运行程序，我将无法继续管理项目。

# 本项目文件导航
- experience/  ：记录所有在生成图片、视频时“多快好省”的优秀方法和经验，并记录“吃大亏、走弯路”的错误经验，引以为鉴。
- workflows/  ：ComfyUI中的所有工作流都必须导出被备份到这个文件夹中。每个工作流附带一个同名markdown文件，用于讲解工作流的功能和设计原理。
- nodes/   ：ComfyUI上面有众多节点，每个节点有若干参数，两个节点中的参数可以“连线”。所以本文件夹用于记录每个ComfyUI节点的功能和参数讲解，按照“一个节点一个markdown文件”的形式记录，供人类学习和查看。markdown内容撰写必须严谨，不允许未经证实的言论。
- reports/  ：各种联网调研报告，比如红果短视频平台月度排行榜调研、法律合规性报告、本机环境配置报告。报告具备权威性和复用性。
- scripts/  ：有利于生图、生视频、其他业务的python脚本。
- artifacts/  ：美术制品，包括提示词、图片、视频。此目录已经加入到.gitignore中。此目录将由我备份到NAS存储中。


# 本项目约束
- OpenCode+VLM视觉大模型的智能体组合，没有执行权限，包括执行所有脚本、ComfyUI工作流。执行工作由人类代劳，人类在执行过程中可以快速学习，参与管理。
- 模型一律直接下载到`D:\ComfyUI_windows_portable\ComfyUI\models`，按模型类型放进对应子目录（如 diffusion_models、text_encoders、vae、loras）。不要尝试使用extra_model_paths.yaml，也不要试图建立模型的软连接，直接放到目标目录最稳妥。
- 生成图片、视频赚钱是我的副业，为了不妨碍我的主业（部分企业不允许员工有第二职业），所以在发布短视频的时候必须是个人身份，绝对不允许办理营业执照，以公司身份发布短视频。
- 未经我（人类）的同意，不得擅自git commit并push代码。
- 遇到文件名和文件内容出现错别字，应该及时提醒我（人类）。
