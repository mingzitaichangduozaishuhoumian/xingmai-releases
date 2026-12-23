# 星脉获客 v0.592.13

Windows x64 免安装版 · 约 170 MiB · 试用发布

[下载免安装 ZIP](https://github.com/mingzitaichangduozaishuhoumian/xingmai-releases/releases/download/v0.592.13/XingMai-v0.592.13-win32-x64.zip)　[下载签名清单](https://github.com/mingzitaichangduozaishuhoumian/xingmai-releases/releases/download/v0.592.13/release.json)　[查看 v0.592.1](https://github.com/mingzitaichangduozaishuhoumian/xingmai-releases/releases/tag/v0.592.1)

## 自 v0.592.1 以来的主要变化

- 调整多平台任务看板、新建和编辑窗口，补充批量操作的确认、跳过和失败提示。
- 修复快速切换平台时旧结果覆盖新草稿的问题。等待 AI 改写或保存时输入的新内容会保留，保存期间的修改需要再次保存。
- 改进监控任务排队、冲突重试和列表状态更新，减少重复执行及误停新一轮任务的风险。
- 修复历史视频迁移偶发失败。导入或回滚时，受影响的数据会暂时停止写入。发布草稿遇到提示时请保持编辑窗口打开，迁移结束后再点一次保存。

## 下载和升级

1. 先备份工作区，保留原程序目录。建议先用少量任务试用。
2. v0.592.1 用户可打开「关于软件」检查更新，确认下载并选择非系统盘上的保存目录。也可以直接使用上面的 ZIP 链接。GitHub 自动生成的 Source code 压缩包只含更新说明。
3. 保存工作并退出旧版，包括托盘中的实例。完整解压 ZIP 到新的可写目录，保留所有相邻文件和 resources 文件夹。
4. 运行 `XingMai-win32-x64/XingMai.exe`，打开「关于软件」核对版本。首次激活需要联网和单独取得的授权码。

## 回退到 v0.592.1

先停止任务，保存并备份新版中新增的数据，退出新版及托盘实例。启动之前保留的 v0.592.1 目录中的 XingMai.exe，核对账号、草稿和历史。若出现兼容性问题，请停止写入并保留两份备份。不要用旧数据直接覆盖新工作区。旧版仍会提示可更新，暂不下载即可。

## 试用范围与校验

小红书和视频号采用官网手动发布。试用中遇到问题，可通过帮助中心反馈，并附上版本号、平台和复现步骤。请勿提交登录凭据。

- ZIP 大小为 178,303,211 字节。
- SHA-256 为 `35b4bbd5b82e7d9efad3d287d22db93963a8f382538d85229caccb7d653871af`。
- 客户端通过 Ed25519 验证更新清单，并校验文件大小和 SHA-256。此版本没有 Windows Authenticode 代码签名。
