# 编写与使用 ChatFOX 插件

适用 v1.0.0。功能插件使用 Python 3，纯主题请在「外观与主题」中导入。

## 先了解信任范围

功能插件在群聊主进程中运行，拥有当前 Windows 用户可以行使的权限。启用后，Python 代码可以直接访问文件、网络和进程内数据。界面里的授权项只管理下文列出的宿主接口，没有为第三方代码建立沙箱。只启用来源可信、已核查源码的插件。作者姓名由文件自行声明，内容指纹用于发现变化，不能证明作者身份。

- 从插件管理导入本地文件后不会自动执行。先用「查看源码」检查内容，再按最小需要选择权限和聊天并确认信任。
- 选了读取新消息也要逐个勾选允许访问的聊天。新建聊天不会自动获得读取权限。旧消息仅在用户主动打开消息菜单并点击插件时提供所选的单条文本。
- 自动发言和定时任务须另行授权。应用退出后任务停止。调用 AI 可能消耗额度或产生费用，请核实目标。
- 插件管理中可以停用、修改权限、卸载和选择是否同时删除数据。导出的包仅包含说明、设置默认值及代码，保存在「外部数据/导出/插件」。不要把个人数据或密钥写进默认值或源码。
- 文件内容改变、权限记录缺失或从备份恢复后需重新授权。旧版 enabled.json 中手工启用的 Python 文件也需重新确认。

## 从 GitHub 获取

插件管理中点「从 GitHub 获取」，确认联网后可读取项目目录，或粘贴 GitHub 公开文件链接。仅允许从 raw.githubusercontent.com 获取文件，不跟随重定向。目录中的外部包须声明 SHA-256，不一致时终止。手填的链接需要自行核对来源和内容指纹。

下载只做预览。确认安装使用刚才预览的同一份内容，预览 15 分钟后失效。安装后默认停用，启用时需要另行授权。网络不可用时可导入本地文件。主题包请使用外观设置。

## 先试一个插件

1. 在插件管理中安装「聊天统计」。导入后打开源码查看 Python 示例。
2. 启用插件，勾选「读取指定聊天中的新消息和附件信息」，选一个聊天并确认信任。没有聊天时可以先创建，再回来授权。
3. 发送几条消息，在扩展中心打开「聊天统计」。插件只累计授权后的新消息，忽略已读回执。
4. 可在同一管理页安装「关键词提醒」，设置用逗号分隔的词并选择授权聊天。此插件只在应用内提醒，不发送系统通知。
5. 可以固定、取消固定或拖动排列插件入口。卸载时默认保留插件本地数据，重新安装同 ID 插件可能再次读取它。

## 最小 .py 插件

将下面两行以 UTF-8 保存为 counter.py，在插件管理导入。单文件模式以文件名作为插件 ID，只申请 messages 权限，兼容旧版 on_message(message)。

    def on_message(message):
        api.data["total"] = api.data.get("total", 0) + 1

在文件里增加下面两行即可在插件独立页显示计数。

    def panel():
        return {"summary": "累计收到 %s 条新消息" % api.data.get("total", 0)}

## 打包为 .aiplugin

.aiplugin 是单个 UTF-8 JSON 文件，也可使用 .json 后缀，最大 512 KB。示例目录 plugin_examples 中的同名 .json 与 .py 便于分开编辑。开发者可在自己的 Python 环境中将两者合并。

    import json
    from pathlib import Path
    p = Path("plugin_examples/stats.json")
    item = json.loads(p.read_text(encoding="utf8"))
    item["code"] = p.with_suffix(".py").read_text(encoding="utf8")
    Path("stats.aiplugin").write_text(json.dumps(item, ensure_ascii=False), encoding="utf8")

以下完整示例注册一个工具栏按钮。选择聊天并授权发送后，点击按钮会发布一条仅在软件内显示的插件消息。

    {
      "format": "aigroup.python/1",
      "id": "note",
      "name": "本地便签",
      "version": "1.0",
      "author": "本地示例",
      "description": "点击工具栏按钮在授权聊天中添加便签",
      "permissions": ["send"],
      "slots": ["toolbar"],
      "settings": {"备注": "稍后跟进"},
      "code": "def on_action(button, context):\n    api.post(context['room'], api.settings['备注'])\n    return '已添加便签'"
    }

插件 ID、设置键及按钮键须为 Python 标识符，最长 48 个字符，避免 Windows 设备名和程序保留名。设置值为不超过 500 字的字符串。建议为同一插件保持稳定的 ID。不能覆盖安装同名插件，升级前请先导出原件并卸载旧版。

## 可选权限

- messages 可获得授权聊天的新消息及用户在菜单中主动选择的消息。
- events 接收授权聊天的成员变化和投递失败。新建聊天的编号须另勾选，不能借此获得聊天内容。
- send 以插件身份发布消息。只有 send 时消息仅在聊天内显示。
- ai 配合 send，用户须为授权聊天指定一个可调用的 AI。重新绑定本机会话后需重新授权。
- auto 开启定时回调，并允许定时回调或收到用户消息时自动发言。没有此权限仅允许用户手动点击动作时发言。

## 页面与回调

宿主在执行模块时注入 api 对象。只使用 Python 标准库，避免依赖特定外部环境。插件在一个工作线程内依次回调，请立即返回，不创建后台进程或线程。长时间阻塞会影响其他插件。

- on_message(message) 接收字典，含 id、room_id、sender、text、role、created_at、attachments。附件仅含 name、mime、size。已读回执也可能到达。插件发言及其定向 AI 回答不触发消息回调。
- on_event(event) 收到 type 为 start、room_created、members_added、member_removed 或 delivery_failed 的字典。start 在加载后触发，其他事件含 room_id。成员事件含 members 或 member，失败事件含 member 和 message_id。
- on_tick() 在授予 auto 后每约 60 秒触发。可用 api.data 记住上次执行时间，程序关闭期间不会补跑。
- panel() 返回文本，或返回含 summary 字符串、rows 二元组列表、buttons 字典的对象。最多 100 行、8 个按钮。内容以纯文本显示，不接受 HTML 或脚本。
- slots 可声明 nav、toolbar、message，分别允许固定导航、聊天工具栏快捷操作、所选消息的右键菜单操作。所有已启用插件都可从扩展中心打开。
- on_action(button, context) 响应按钮。独立页的 button 来自 buttons 字典键，context["slot"] 是 page。工具栏或消息菜单的 button 与 slot 同为 toolbar 或 message，另有 context["room"]。消息菜单还会提供 context["message"]，包含 id、text、sender、created_at。返回一段提示文字或 None。

## 宿主 API

- api.settings 为用户设置，api.data 为插件独立的持久字典。成功回调后自动保存 JSON，大小上限 2 MB。请避免保存原始聊天内容。
- api.permissions 为已获权限，api.rooms 为授权聊天编号，api.targets 为聊天编号到已授权 AI 的映射。
- api.notify(text) 仅在当前软件窗口提示，限 280 字。
- api.post(room, text) 添加一条本地插件消息，不投递 AI。api.ask(room, text) 通过聊天队列投递至该房间中唯一授权的 AI。返回的是消息编号，表示入队，实际回复进入对应聊天。
- 发送上限为每次回调一条、两次间隔至少五秒、每条最多 4000 字。自动发言只接受用户新消息或定时任务触发。AI 调用还要求群聊未暂停且目标处于自由讨论模式。请捕获 PermissionError、ValueError 并自行处理不可用情况。

## 故障恢复

捕获到未处理的插件异常时会停用该插件，并记录到「外部数据/运行.log」。如果程序在插件回调中整体退出，下次启动时会预防性停用正在执行的插件并说明原因尚未确认。异常退出可能来自断电或其他原因。无法追踪绕过宿主自行启动的线程或进程。核对原因后可在管理页手动重新启用。

## 1.0.0 投递扩展

- 申请 `events` 后，可在插件回调中调用 `api.delivery_status(room)`。仅限已授权聊天，返回投递 ID、消息 ID、成员、状态、阶段和通道，不含正文、附件、登录凭据和其他会话 ID。
- `on_event(event)` 可收到 `delivery_changed`、`delivery_failed` 终态或重试通知。用 `room_id`、`message_id`、`member` 关联记录，勿重复投递。
- 接入本机文字适配器需要同时声明并获准 `adapter`、`messages`、`send`、`ai`。用户应在插件管理中授权聊天和目标，在投递管理选该成员后填写插件 ID。实现 `on_deliver(d)`，参数含 room、member、sid、rid、text。仅提交指定会话，在同一回调中返回该轮最终正文。不得自动切换客户端或收费 API。带附件请使用内置通道。异常或超时按待核实处理。
- 插件与程序同进程，授权仅约束宿主接口。启用前核对来源和代码。插件发生异常会被停用，运行标记用于下次启动诊断。
