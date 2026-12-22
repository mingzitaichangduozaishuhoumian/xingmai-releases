# 星脉获客 v0.592.0

Windows x64 免安装版 · 约 170 MiB

[下载完整免安装包](https://github.com/mingzitaichangduozaishuhoumian/xingmai-releases/releases/download/v0.592.0/XingMai-v0.592.0-win32-x64.zip)　[下载签名清单](https://github.com/mingzitaichangduozaishuhoumian/xingmai-releases/releases/download/v0.592.0/release.json)

## 本次更新

- 在客户端激活授权，查看套餐、绑定设备、有效期和剩余额度。
- 在帮助中心查看公告和常见问答，提交问题后通过“我的反馈”查看处理进度和回复。
- 崩溃报告默认仅保存在本机。开启自动上报后，只发送之后产生的脱敏记录。
- 新增 GitHub 免安装包更新通道。发现新版本后由用户确认下载，校验签名和文件完整性后打开下载目录。

## 首次运行与升级

1. 下载上方的 `XingMai-v0.592.0-win32-x64.zip`。GitHub 自动生成的 Source code 压缩包只含本仓库的更新说明，不能运行。
2. 保存工作，退出旧版，包括托盘中的实例。建议先备份工作区。
3. 将整个 ZIP 解压到新的可写目录，保留所有相邻文件和 `resources` 文件夹。不要在压缩包内直接运行，也不要覆盖旧目录。
4. 启动 `XingMai-win32-x64/XingMai.exe`，在“关于软件”核对版本。首次激活需要联网和单独取得的授权码。

v0.591.0 及更早版本请手动下载此次升级包。自 v0.592.0 起，可在客户端检查后续更新。下载后仍需退出旧版、完整解压并启动新版。

## 文件校验

- 包大小为 178,205,098 字节。
- SHA-256 为 `2ce6254572cb60fea2573e9b7660e2fce8793b13d0dddd5f299c703ecab40f32`。
- `release.json` 使用 Ed25519 签名，供客户端校验更新。这一版本没有 Windows Authenticode 代码签名。
