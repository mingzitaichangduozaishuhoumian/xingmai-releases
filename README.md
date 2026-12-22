# 星脉获客 v0.592.1

Windows x64 免安装版 · 约 170 MiB

[下载完整免安装包](https://github.com/mingzitaichangduozaishuhoumian/xingmai-releases/releases/download/v0.592.1/XingMai-v0.592.1-win32-x64.zip)　[下载签名清单](https://github.com/mingzitaichangduozaishuhoumian/xingmai-releases/releases/download/v0.592.1/release.json)

## 本次修复

- GitHub 检查更新的超时时间从 8 秒延长至 30 秒，给网络较慢时的多次跳转留出时间。
- 启动时正在自动检查更新，手动点击“检查更新”也能看到同一次检查的最终结果，仍可取消。
- 保留下载确认、签名验证、文件大小和 SHA-256 校验。

## 首次运行与升级

1. v0.592.0 用户可打开“关于软件”，选择“检查更新”，发现新版后点击“下载免安装包”。检查超时可重试，或直接点击上方的下载链接。更早版本请使用下载链接。
2. 下载 `XingMai-v0.592.1-win32-x64.zip`。GitHub 生成的 Source code 压缩包只有更新说明。
3. 保存工作，退出旧版，包括托盘中的实例。建议先备份工作区。
4. 将整个 ZIP 解压到新的可写目录，保留所有相邻文件和 `resources` 文件夹。不要在压缩包内直接运行，也不要覆盖旧目录。
5. 启动 `XingMai-win32-x64/XingMai.exe`，在“关于软件”核对版本。首次激活需要联网和单独取得的授权码。

## 文件校验

- 包大小为 178,205,351 字节。
- SHA-256 为 `3e22bf25935965bcf41d5344986da0361e4d69c8f8e39cd72f603f6897bc20d4`。
- `release.json` 使用 Ed25519 签名，供客户端校验更新。这一版本没有 Windows Authenticode 代码签名。

[查看 v0.592.0 更新说明和历史下载](https://github.com/mingzitaichangduozaishuhoumian/xingmai-releases/releases/tag/v0.592.0)
