# Daymind · 桌面个人助手

把日程、待办、知识和智能体协作放在一起。可以从一句“明天下午三点半读书会”开始，确认安排、提前提醒，再请已连接的智能体核对报名人数。

**桌面测试版** · [下载两个平台的客户端和离线手册](https://github.com/LJY22722/Daymind/releases/tag/desktop-preview-01)

| 平台 | 客户端 | 指南 |
| --- | --- | --- |
| Apple Silicon · macOS 14+ | [9.1.0 · 350.6 界面修订版](https://github.com/LJY22722/Daymind/releases/download/desktop-preview-01/Daymind-macOS-arm64-9.1.0-350.6-UI.zip) | [Mac 使用指南](Mac.md) |
| Windows 11 x64 · WebView2 | [9.5.0.418 · R3.4 便携版](https://github.com/LJY22722/Daymind/releases/download/desktop-preview-01/Daymind-Windows-x64-9.5.0.418-R3.4.zip) | [Windows 完整说明书](Windows.md) |

下载上表的 ZIP。GitHub 自动生成的 Source code 归档只包含仓库文件。Mac 包为临时签名，未公证。Windows 包未做发布者签名。请在受信任的环境测试，遵循设备的应用运行策略。

## 第一次使用

1. 已有用户先在「我的」备份，退出旧版。完整解压到固定目录。Mac 打开应用，模型连接需另备 Node.js。Windows 双击外层 Daymind.exe，保留旁边的 DaymindFiles。
2. 添加一条带时间的待办，确认后到日历查看。两个平台各自保存工作区，安装两端不会自动同步资料。
3. 使用本机已登录的 Codex、Claude Code，或在模型设置里配置自己的 API Key。订阅和 API 费用分开核算，安装包不含账号或额度。
4. 先用合成资料试一次。点名委派和从外部客户端反向查询是两个方向，后者需要配置 MCP 并逐项核对授权。

## 下载核验和问题反馈

下载 [SHA256SUMS](SHA256SUMS) 与对应安装包，在下载目录计算摘要，逐字比对同名条目。校验值用于发现文件变化，不能代替发布者签名。

macOS 终端

```sh
shasum -a 256 Daymind-macOS-arm64-9.1.0-350.6-UI.zip
```

Windows PowerShell

```powershell
Get-FileHash .\Daymind-Windows-x64-9.5.0.418-R3.4.zip -Algorithm SHA256
```

[更新和已知限制](CHANGELOG.md) · [数据与权限](PRIVACY.md) · [反馈问题](https://github.com/LJY22722/Daymind/issues/new)

反馈时写明平台、版本、复现步骤和预期结果。请勿提交密钥、个人日历、聊天记录、工作区、未经脱敏的日志或本机路径。
