![Daymind 桌面个人助手 · 把待办排进日历，把任务交给助手](images/daymind.png)

<p align="center">
  <a href="#下载桌面版"><strong>下载桌面版</strong></a>　 · 　<a href="Mac.md">Mac 指南</a>　 · 　<a href="Windows.md">Windows 说明书</a>　 · 　<a href="CHANGELOG.md">更新记录</a>　 · 　<a href="PRIVACY.md">数据与权限</a>
</p>

Daymind 把**待办、日历、个人知识和智能体协作**放在同一个桌面应用里。你可以用一句话安排读书会，引用自己的笔记准备提纲，再请 Codex 核对报名人数。

## 下载桌面版

| 系统 | 下载安装包 | 使用指南 |
| :--- | :--- | :--- |
| **macOS 14+** · Apple Silicon | [**下载 Mac 版 ↓**](https://github.com/LJY22722/Daymind/releases/download/desktop-preview-01/Daymind-macOS-arm64-9.1.0-350.6-UI.zip) · 9.1.0 / 350.6 UI | [在线阅读](Mac.md) · [离线版](https://github.com/LJY22722/Daymind/releases/download/desktop-preview-01/Daymind-Mac-Guide.html) |
| **Windows 11** · x64 | [**下载 Windows 版 ↓**](https://github.com/LJY22722/Daymind/releases/download/desktop-preview-01/Daymind-Windows-x64-9.5.0.418-R3.4.zip) · 9.5.0.418 R3.4 | [在线阅读](Windows.md) · [离线版](https://github.com/LJY22722/Daymind/releases/download/desktop-preview-01/Daymind-Windows-Guide.html) |

> **桌面测试版 01**　Mac 仅临时签名，尚未公证。Windows 尚未做发布者签名。升级前先备份并退出旧版。请遵循设备运行策略，使用上表的 ZIP 安装包。
>
> [全部发布文件](https://github.com/LJY22722/Daymind/releases/tag/desktop-preview-01) · [SHA-256 校验值](SHA256SUMS) · [已知限制](CHANGELOG.md)

## 从一场读书会开始

**01　记下安排**  
在助手里输入「明天 15:30 校园读书会」。核对日期和时长，确认后到日历查看。把提醒设为提前 10 分钟，给试投屏留出时间。

**02　交给 Codex 核对**  
接入 Codex 后，在对话里点名委派。比如有 10 条报名记录，教室里只有 6 把椅子，还得搬几把？

[![Mac 实机截图，Codex 找到两条重复报名，确认八人参加，还需两把椅子](images/assistant-preview.jpg)](images/assistant.jpg)

**03　在命令行里查日程**  
开启双向连接，在 Codex 配好 Daymind 的 MCP 服务，再试试下面这句话。

> @Daymind 明天的读书会几点开始？只查明天的日历。

回到 Daymind 核对查询日期和范围，选「仅允许这一次」，再回到终端查看结果。[Mac 连接步骤](Mac.md#4分工与反向调用) · [Windows 连接步骤](Windows.md#7-在-codex-里调用-daymind)

## 第一次使用

<details>
<summary><strong>怎么安装？需要准备哪些组件？</strong></summary>

- **Mac**　完整解压，将「Daymind 自主版.app」放在固定位置。接入模型和智能体需要本机 Node.js。
- **Windows**　需要 WebView2。全部解压后打开 Daymind 文件夹，双击外层 Daymind.exe，保留同级的 DaymindFiles。
- GitHub 自动生成的 Source code 归档只包含仓库文件。已有用户请先在「我的」备份，保留原工作区。

</details>

<details>
<summary><strong>主助手能用订阅吗？什么时候需要 API Key？</strong></summary>

可以使用本机已登录且可用的 Codex 或 Claude Code。先检测客户端，再选为日常对话来源。订阅方式不需要额外粘贴 API Key，仍受账号权限和额度限制。

使用 DeepSeek 等云端接口时，选择服务商，在密钥框填写自己的 API Key，读取可选模型后保存。订阅与 API 分开计费，安装包不含账号或额度。[Mac 配置](Mac.md#3给主助手选一个模型) · [Windows 配置](Windows.md#2-用自己的-deepseek-模型)

</details>

<details>
<summary><strong>资料存在哪里？日历会自动同步吗？</strong></summary>

两端分别保存本机工作区。模型请求和授权资料可能发送至所选服务。普通日历文件是一次性导入，改期后需要另行更新。没有云端常驻服务，休眠、断网或退出可能中断任务。[了解数据与权限](PRIVACY.md)

</details>

<details>
<summary><strong>怎样检查安装包是否完整？</strong></summary>

下载 [SHA256SUMS](SHA256SUMS) 与对应安装包，在下载目录计算摘要，逐字比对同名条目。校验值用于发现文件变化，不能代替发布者签名。

macOS 终端

```sh
shasum -a 256 Daymind-macOS-arm64-9.1.0-350.6-UI.zip
```

Windows PowerShell

```powershell
Get-FileHash .\Daymind-Windows-x64-9.5.0.418-R3.4.zip -Algorithm SHA256
```

</details>

---

[反馈问题](https://github.com/LJY22722/Daymind/issues/new)　请注明系统、版本、复现步骤和预期结果。截图请先遮住个人信息，勿上传密钥、完整对话、工作区或原始日志。
