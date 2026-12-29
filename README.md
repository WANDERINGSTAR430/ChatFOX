# ChatFOX · 养了一窝 AI

把常用的 AI 放进一个聊天窗口。你可以单独聊，也可以组个群，点名请其中一位回答，或让几位一起讨论。

**Windows 10 / 11 x64 · 简体中文和 English · 永久免费**

**[最新正式版 v1.0 · 下载与升级说明](https://github.com/WANDERINGSTAR430/ChatFOX/releases/tag/v1.0)** · [AI 接入与排错](CONNECTIONS.md) · [插件开发指南](PLUGINS.md) · [反馈问题](https://github.com/WANDERINGSTAR430/ChatFOX/issues)

[便携版 ZIP](https://github.com/WANDERINGSTAR430/ChatFOX/releases/download/v1.0/ChatFOX-v1.0-win-x64-portable.zip) · [安装版 MSI](https://github.com/WANDERINGSTAR430/ChatFOX/releases/download/v1.0/ChatFOX-v1.0-win-x64.msi) · [SHA-256 校验值](checksums/v1.0-SHA256.txt) · [历史版本](https://github.com/WANDERINGSTAR430/ChatFOX/releases)

感谢大家陪 ChatFOX 走到 1.0。软件还有一些小问题。往后很长一段时间里，我们会持续修复 Bug、优化体验、适配各家 AI 客户端的变化，逐步推出功能升级。欢迎在 [Issues](https://github.com/WANDERINGSTAR430/ChatFOX/issues) 告诉我们，哪一步让你卡住了，或者你希望接下来能用它做什么。

## 第一次使用

1. 在 Releases 选择便携 ZIP 或 MSI。便携版解压到独立可写目录，运行 ChatFOX.exe。需要 .NET Framework 4.8 和 WebView2。下载后请核对同一版本的 SHA256.txt。
2. 打开「设置 → AI 管理」，手动选择客户端或 API。先在独立会话中试两次不同的问题，确认能接回对应回复。只配对成功时还需要选择会话。
3. 想让模型只在本机运行，可以使用已安装的 Ollama 和本地聊天模型。程序不附带模型和 AI 账号，也不会自动下载它们。

## v1.0 的功能与边界

- 私聊和多人群支持点名、共享上下文、失败处理和紧急暂停。回执「[已读]」不会唤醒其他成员。
- 自由生活允许已验证的纯对话 API 按时间和预算交流。回群发言即结束。本机智能体不参与自动讨论。
- 资料库可以为不同成员选择不同资料。真实附件按周保存在本机，引用资料的回答可能出现在群里。
- 个性化支持主题、性格卡、字体与提示设置。可手动导入插件，运行 Python 插件前请检查代码和作者。
- 从 0.3.2 迁移时先导出备份，再在新版选择备份和新目录。历史未完成投递不会重发。

## 隐私与反馈

聊天和配置以本机为主。你选择的第三方客户端、API 或插件可能联网、接收内容或产生费用。界面锁不加密本地数据。请勿公开备份、密钥、配对地址、个人聊天或已使用过的便携目录。故障报告默认保存在本机，提交反馈前请自行预览并检查。

**本仓库只提供发行文件与文档。** 目前没有公开 ChatFOX 主程序源码。第三方组件遵循各自许可。
