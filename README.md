<img src="logo.png" width="84" alt="SpatialCAD">

# SpatialCAD Receiver · 电脑接收助手

从 SpatialCAD 头显端发送模型到电脑，在 Bambu Studio 中打开。支持单件 STL 和多件同盘 3MF，零件可分别移动。

**[下载 Windows x64 接收助手](https://github.com/hxmsuper/SpatialCAD-Receiver/releases/latest/download/SpatialCAD-Receiver.exe)** · [校验文件](https://github.com/hxmsuper/SpatialCAD-Receiver/releases/latest/download/SHA256SUMS.txt) · [全部版本](https://github.com/hxmsuper/SpatialCAD-Receiver/releases)

Windows 单文件程序，无需安装 Python。当前版本未进行 Windows 数字签名，请从本仓库 Releases 下载并核对 SHA-256。绿色的 Code 菜单下载的是说明文件。

## 第一次连接

1. 在 Windows 电脑安装 [Bambu Studio](https://bambulab.com/zh-cn/download/studio)，将电脑和头显接入同一个可信局域网。
2. 双击 SpatialCAD-Receiver.exe，保持窗口打开。如果防火墙询问网络权限，只允许可信的专用网络。
3. 在头显首页打开「打印连接 → 电脑助手」，输入电脑上的四位配对码。输入最后一位后自动连接。请勿对外分享配对码。
4. 回到模型，点击保存旁的打印图标，选择「发送电脑」。多零件可选择「自动放平排盘 · 预览 → 按预览发送」。
5. 在 Bambu Studio 确认导入，核对机型、喷嘴、耗材和摆放后再切片。发送成功只表示电脑已接收，打印仍需自行确认。

## 遇到问题

- **找不到电脑**　检查网络是否允许设备互访，也可以在头显填写电脑的局域网 IPv4 地址重试。
- **配对码过期**　在电脑上点「更新配对码」。已经配对的设备可以先点「检查连接」。
- **模型没有打开**　查看 Bambu Studio 是否在等待确认导入。重发同一模型可请求重新打开。
- **找不到 Bambu Studio**　可在 PowerShell 中指定实际安装路径，例如 `.\SpatialCAD-Receiver.exe --studio "D:\Apps\Bambu Studio\bambu-studio.exe"`。

在下载目录运行以下命令，将结果与同一版本的 SHA256SUMS.txt 比对。

```powershell
Get-FileHash .\SpatialCAD-Receiver.exe -Algorithm SHA256
```

## 平台计划

| 平台 | 状态 |
| --- | --- |
| Windows x64 | 已提供下载 |
| macOS | 计划评估，暂无安装包 |

本仓库用于发布接收助手和使用说明。反馈问题请到 [Issues](https://github.com/hxmsuper/SpatialCAD-Receiver/issues)，请勿上传配对码、密钥或私有模型。
