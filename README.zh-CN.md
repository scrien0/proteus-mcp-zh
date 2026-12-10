# Proteus MCP：Proteus 8.6 中文界面适配（实验版）

基于 [Xedygen/proteus-mcp](https://github.com/Xedygen/proteus-mcp) 的 MCP 服务，保留上游源码、许可证和原英文说明。此版本添加对部分 Proteus 8.6 中文界面文字的识别；不是 Proteus 汉化包，不包含 Proteus 软件或汉化文件。

## 用途与致谢

本项目整理发布的目的仅供个人学习与参考。衷心感谢并致敬原作者 [Xedygen](https://github.com/Xedygen) 及其 [proteus-mcp](https://github.com/Xedygen/proteus-mcp) 项目。原项目及本源码包保留的 MIT 许可证条款见 LICENSE；上述用途说明不改变许可证授予的权利。

## 修改内容

- 增加部分中文菜单、按钮、选件窗口和仿真命令的识别；改善窗口句柄失效、窗口恢复和保存时文件短暂不存在的处理。
- 改进部分元件属性记录的解析；增加 ANSI 列表文本解码处理。
- 中文支持并不完整，窗口标题、不同汉化版本及部分功能可能仍无法识别。8.6 之外版本未验证。

## 安装与运行

需要 Windows、Python 3.10 或以上，以及自行安装的 Proteus 8.6。PowerShell 中在本目录运行：

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e .
.\.venv\Scripts\python.exe -m proteus_mcp doctor
.\.venv\Scripts\python.exe -m proteus_mcp serve
```

默认安装路径为 `C:\Program Files (x86)\Labcenter Electronics\Proteus 8 Professional`；其他路径请设置 `PROTEUS_DIR` 环境变量。MCP 客户端应以标准输入输出启动 `.venv\Scripts\python.exe -m proteus_mcp serve`。路径需改为本机绝对路径，`PROTEUS_MCP_WORK` 可指定工程副本工作目录。

原项目以 8086 实验为目标；涉及 8086 汇编的功能另需自行准备 DOSBox 和 MASM，源码不包含它们。51 单片机固件编译及完整智能家居仿真不在已验证范围内。具体功能、参数和上游限制见 [原英文说明](README.md)。

## 使用前请注意

先备份原工程并在副本上操作。部分 GUI 操作依赖窗口状态或真实鼠标，期间避免操作鼠标；编辑后应在 Proteus 中检查连线、网络表和仿真结果。不能保证所有自动编辑或仿真均正确。项目文件格式未经官方公开定义，其他 Proteus 版本未验证。

## 此修改版的检查记录

2026-12-10 在 Windows 和 Proteus 8.6.23525.0 环境执行上游 pytest：11 项通过、2 项失败、30 项跳过。两项失败均为元件库描述/搜索结果与上游测试预期不一致；30 项因未提供上游 labs 文件而跳过。Python 源码编译检查通过。DOSBox 和 MASM 在检查环境中未检测到，8086 固件构建未验证。这些结果不能证明所有 GUI、连线和仿真功能可用。

## 许可和来源

原项目由 Xedygen 发布，基于 MIT 许可。参见 [LICENSE](LICENSE)；保留原版权与许可声明。本仓库不包含 Proteus 安装程序、第三方汉化补丁、商业器件库或 MASM。
