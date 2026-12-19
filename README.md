# PhotoCull AI

**Windows 11 · x64 · 中文桌面选片助手**

[下载安装程序 · v1.1.1](https://github.com/J-Gezelligheid/PhotoCull-AI-Windows/releases/download/v1.1.1/PhotoCullAI-1.1.1-Windows-x64.exe)　·　[发行说明与 SHA-256](https://github.com/J-Gezelligheid/PhotoCull-AI-Windows/releases/latest)　·　[使用手册](USER_GUIDE.md)

从一组连拍中挑出值得优先复核的照片。支持 Sony ARW 与 JPG 配对、相似照片分组、并排对比和 CSV / HTML 报告。照片分析默认在本机完成。

## 第一次使用

1. 下载上方的 EXE，双击启动，选择一个尚不存在的本地目录。无需另装 Python。首次安装需要联网，建议预留 15 GB。默认使用 CPU，可选 NVIDIA CUDA 12.8 版。
2. 等待安装程序下载、校验并完成启动检查。安装完毕后运行安装目录中的 `PhotoCullAI.exe`。
3. 先用照片副本试用。选择照片文件夹和独立的空输出目录，保留“预演”勾选。会议照片可指定“会议活动”场景。
4. 在结果页复核同组照片，再决定是否移动原片。移动前请独立备份，并保留输出目录中的 `_PhotoCull` 操作日志。

## 会议选片

- 优先自然闭口，允许微笑露齿。一般情况下，张口越大扣分越多。
- 优先抬头、面向讲者的画面。可按画面设置讲者方位，也可只评估抬头情况。
- 检测到低头且附近有与人物位置匹配的手机时进一步扣分。记笔记、看投影和遮挡都可能影响判断。请核对原片，评分不能证明某人在玩手机。

## 安装与隐私

- 本仓库用于发布 Windows 应用与文档。请下载 EXE，GitHub 自动生成的 Source code 压缩包只包含发布资料。
- 安装程序未做代码签名。请在发行页核对 SHA-256，可用 PowerShell 的 `Get-FileHash .\PhotoCullAI-1.1.1-Windows-x64.exe` 查看下载文件摘要。
- 安装时从上游下载 [依赖与模型](DOWNLOADS.md)。中断后可重试，已通过校验的下载会复用。安装日志在 `%LOCALAPPDATA%\PhotoCullAI-Downloads\1.1.1\setup.log`。安装时请保持网络可用。
- 默认不上传照片。只有手动配置并确认云端复核后，才会将候选图发送到所选服务。报告和缓存可能包含缩略图、拍摄信息和文件路径，请妥善保管。
- 如需[反馈问题](https://github.com/J-Gezelligheid/PhotoCull-AI-Windows/issues)，请提供系统版本、安装类型及脱敏错误信息。请勿公开原片、完整日志、密钥或含人脸的截图。
