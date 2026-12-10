# Proteus MCP 中文界面适配版（实验版）

本项目基于 [Xedygen/proteus-mcp](https://github.com/Xedygen/proteus-mcp)，尝试让支持 MCP 的客户端在 Windows 上操作 Proteus 8.6 的部分中文界面。仅供个人学习与参考，感谢并致敬原作者 Xedygen 和上游贡献者。

> 这是 MCP 工具的适配版，**不是 Proteus 软件或汉化包**。中文界面支持并不完整，也不能保证自动生成或修改的电路一定正确。使用前请备份工程并在副本上操作。

## 本项目相对原版改进了什么？

| 改进 | 具体内容 | 范围 |
| --- | --- | --- |
| 部分中文界面识别 | 增加部分中文菜单、按钮、原理图标签、选取元件对话框及仿真操作名称的匹配。 | 只覆盖代码中列出的文字；不同汉化版本、其他菜单或对话框仍可能无法识别。 |
| 列表文字处理 | 对 Proteus 8 中部分 ANSI 列表内容按 Windows 本地编码解码，减少读取乱码。 | 依赖本机系统编码和窗口控件，不能保证所有语言环境有效。 |
| 窗口操作稳定性 | 处理部分窗口句柄在枚举期间失效的情况；窗口已正常显示时避免重复恢复。 | 改善特定异常，不代表 GUI 自动化不会失败。 |
| 保存操作 | 对保存时原文件短暂被重命名或替换的情况增加处理；调整部分对话框按钮触发方式。 | 仍需检查保存结果并保留备份。 |
| 元件属性解析 | 增加对特定元件记录中属性文本省略情况的处理。 | 只覆盖已识别的记录形式，其他工程格式未保证兼容。 |

上游已有原理图读取与编辑、仿真控制等功能；本项目是在此基础上做兼容性调整，并非从零实现这些功能。详细的上游介绍见 [原作者英文说明](README.upstream.md)。

## 安装前准备

- Windows 电脑，安装 Python **3.10 或以上**和可运行的 **Proteus 8.6**；当前仅对 8.6 做过有限检查，其他版本未验证。
- 自行安装 Git；也可以从本仓库的 **Code → Download ZIP** 下载并解压，然后跳过 `git clone`。
- 需要一个支持 MCP 标准输入输出（stdio）的客户端。本工具是后台服务，需要客户端启动并调用。
- 原版的 **8086 汇编构建**功能另外需要 DOSBox 和 MASM 5.10；不使用该功能可以先不安装。Proteus、汉化补丁和 MASM 均不随本仓库提供。

## 安装步骤

在 PowerShell 中执行：

```powershell
git clone https://github.com/scrien0/proteus-mcp-zh.git
cd proteus-mcp-zh
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e .
.\.venv\Scripts\python.exe -m proteus_mcp doctor
```

`doctor` 会显示 Proteus、DOSBox、MASM 等检测结果。请先检查 `pds_exe_found` 是否为 `True`、版本是否为预期的 8.6；不做 8086 汇编时，DOSBox、MASM 未找到不代表所有功能都不可用。

默认 Proteus 路径是 `C:\Program Files (x86)\Labcenter Electronics\Proteus 8 Professional`。若安装在其他目录，先在当前 PowerShell 设置并再次运行检测（按自己的路径修改）：

```powershell
$env:PROTEUS_DIR = 'D:\你的Proteus安装目录'
.\.venv\Scripts\python.exe -m proteus_mcp doctor
```

路径应指向含 `BIN\PDS.EXE` 的 Proteus 安装目录。此环境变量只影响当前终端；从 MCP 客户端启动时，也应在客户端配置中设置。

## 连接 MCP 客户端

在支持 `mcpServers` 格式的客户端配置中添加下面的条目。**请将路径改成自己电脑的绝对路径**；JSON 中使用正斜杠，避免 Windows 反斜杠转义问题。设置文件的位置因客户端而异，请查阅所用客户端的 MCP 设置说明。

```json
{
  "mcpServers": {
    "proteus": {
      "command": "C:/你的目录/proteus-mcp-zh/.venv/Scripts/python.exe",
      "args": ["-X", "utf8", "-m", "proteus_mcp", "serve"],
      "env": {
        "PROTEUS_DIR": "C:/Program Files (x86)/Labcenter Electronics/Proteus 8 Professional",
        "PROTEUS_MCP_BACKGROUND": "0"
      }
    }
  }
}
```

保存配置后重启客户端，在其 MCP 工具列表中检查是否出现 `proteus`，然后让客户端调用 `proteus_doctor` 查看检测结果。客户端如果使用其他配置格式，请根据该客户端文档填写相同的 `command`、`args` 和环境变量。不要把此 JSON 直接当 PowerShell 命令运行。

如需从终端检查服务能否启动，可在项目目录执行 `.\.venv\Scripts\python.exe -m proteus_mcp serve`；此时它会等待客户端通过标准输入输出通信，终端不显示交互菜单属于正常情况，按 `Ctrl+C` 可退出。

## 使用示例

先在客户端说明工程文件的位置，并要求它调用 `project_open` 打开工作副本，例如：

> 请使用 proteus 工具打开 `D:\Projects\demo.pdsprj` 的副本，列出元件和引脚，检查悬空连接；先不要修改原工程。

需要修改时，可以继续要求客户端先分析连接，再按步骤调整，最后截图、导出和复核。常用工具：

| 工具 | 用途 |
| --- | --- |
| `proteus_doctor` | 检测 Proteus 与相关依赖。 |
| `project_open`、`project_info`、`project_export` | 打开工程副本、查看信息、导出成果。 |
| `schematic_components`、`schematic_check` | 列出器件及引脚、检查部分悬空和标签问题。 |
| `library_search`、`schematic_place_devices`、`schematic_connect` | 搜索元件、通过界面放置元件、连接引脚。 |
| `proteus_launch`、`sim_start`、`sim_stop`、`sim_log` | 启动 Proteus、控制仿真、查看日志。 |
| `screenshot`、`sheet_image` | 获取窗口或原理图图像，供人工复核。 |

部分操作需要 Proteus 图形界面和真实鼠标；运行期间不要移动鼠标。中文对话框、网络表导出等功能可能仍存在兼容问题。对连接、供电、仿真日志和实际行为应在 Proteus 中逐项复核。

## 测试结果和已知限制

2026-12-10 在 Windows、Proteus 8.6.23525.0 环境运行上游测试：**11 项通过、2 项失败、30 项跳过**。两项失败与器件库描述及搜索结果不符合上游预期有关；跳过项缺少上游 labs 测试材料。Python 源码编译检查通过。测试环境未发现 DOSBox 和 MASM，8086 汇编构建未验证。

51 单片机固件编译、完整智能家居工程以及所有汉化版本均未完成验证。不同 Proteus 版本的工程文件格式可能不兼容，请勿直接修改唯一原件。

## 许可与致谢

衷心感谢 [Xedygen](https://github.com/Xedygen) 创建并分享 [proteus-mcp](https://github.com/Xedygen/proteus-mcp)。原作者版权声明与 MIT 许可证保留在 [LICENSE](LICENSE)。本仓库以个人学习和参考为目的整理；许可证授予的权利以 MIT 许可证原文为准。

