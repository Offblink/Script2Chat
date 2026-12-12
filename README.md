# Script2Chat — 把剧本演成微信聊天记录

读一份 JSON 剧本，用 pygame 全屏渲染成一段「微信聊天」：头像、气泡、时间戳、旁白居中显示。
原本是自己写剧本时用的一个小道具 —— 把对话写进 JSON，就能看到它在聊天界面里长什么样。

**依赖 `pygame` + `tkinter`（后者只用来选文件）。**

## 运行

```bash
pip install pygame
python 墨语绘境.pyw
```

启动后全屏打开；界面上有加载剧本的入口，选一个 `.json` 即可开始按时间顺序滚出对话。

## 剧本格式

仓库里的 `Les First!.json` 是一份完整示例：

```json
{
  "chat_name": "Weekend Date",
  "my_name": "Alex",
  "other_name": "Chris",
  "messages": [
    { "sender": "Alex", "content": "Hey! Weekend's finally here!",
      "timestamp": "Fri 18:30" },
    { "sender": "*", "content": "Chris's cheeks flush slightly...",
      "timestamp": "Fri 18:33" }
  ]
}
```

- `sender` 等于 `my_name` → 右侧绿色气泡；等于 `other_name` → 左侧白色气泡
- `sender` 为 `*` → 旁白，居中灰底
- `timestamp` 原样显示在气泡上方

## 结构

单文件（`墨语绘境.pyw`，730 行）：

- `ChatMessage` —— 一条消息的数据
- `WeChatSimulator` —— pygame 全屏界面、滚动与绘制

窗口尺寸取自 `pygame.display.Info()`，所以是全屏而不是固定 800×600。

## 已知限制

- 没有做尺寸适配：4K 屏上字号偏小，改了要动 `WeChatSimulator` 里的常量
- 剧本没有 schema 校验，字段缺了会直接抛异常

## License

MIT
