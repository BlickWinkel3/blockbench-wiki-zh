# Interface（界面）

> 非官方简体中文翻译｜[原文](https://blockbench.net/wiki/docs/ui/) · [返回目录](../README.md)

<a name="messages"></a>

## 消息

<a name="blockbenchshowmessagebox-options-cb"></a>

### Blockbench.showMessageBox( options, cb )

显示一个简单的消息框，包含标题、消息、图标和按钮

- options Object
  - buttons 用于生成按钮的数组或字符串
  - confirm 用于确认对话框的按钮索引
  - cancel 用于取消对话框的按钮索引
  - translateKey 用于从翻译中自动填充标题和消息的翻译键
  - title 对话框标题
  - message 对话框内容
  - icon 图标字符串，见 #Icons
  - width 对话框宽度（像素）
- callback 当用户通过按钮退出对话框时调用。
  - result 参数，被点击按钮在 buttons 数组中的索引。

<a name="blockbenchtextprompt-title-value-callback"></a>

### Blockbench.textPrompt( title, value, callback )

提示用户输入或编辑文本。

- title 对话框标题
- value 文本的初始值
- callback 当用户确认提示时运行
  - text 唯一参数，用户输入的文本

<a name="blockbenchshowtoastnotification-options-object"></a>

### Blockbench.showToastNotification( options: Object )

在 3D 视口顶部显示一条通知。

- options
  - text: String 文本消息
  - icon: Icon String Toast 图标
  - color: CSS Color String Toast 的背景颜色
  - expire: Integer 通知消失前的时间（毫秒）
  - click: Function 点击时运行的方法

<a name="blockbenchshowquickmessage-message-time"></a>

### Blockbench.showQuickMessage( message, time )

在 Blockbench 界面中央显示一条快速消息

- message 要显示的消息。可以是翻译字符串
- time 消息显示的时长（毫秒）。默认为 1000 毫秒。

<a name="blockbenchshowstatusmessage-message-time"></a>

### Blockbench.showStatusMessage( message, time )

在 Blockbench 的状态栏中显示一条消息。

- message 要显示的消息。可以是翻译字符串
- time 消息显示的时长（毫秒）。默认为 1000 毫秒。

<a name="blockbenchsetstatusbartext-text"></a>

### Blockbench.setStatusBarText( text )

设置状态栏的文本

- text 要显示的文本。如果为 undefined，则恢复为旧值。

<a name="blockbenchnotification-title-text-icon"></a>

### Blockbench.notification( title, text, icon)

显示一条推送通知。在浏览器中，用户必须先接受通知。

- title 通知标题
- text 通知内容
- icon 通知图标，默认为 Blockbench 图标

<a name="miscellaneous"></a>

## 其他

<a name="blockbenchsetprogress-progress"></a>

### Blockbench.setProgress( progress )

设置状态栏下方以及任务栏/dock 中的进度条。

- progress 进度（0 为空，1 为满）

<a name="blockbenchopenlink-link"></a>

### Blockbench.openLink( link )

在外部浏览器窗口或新标签页中打开链接。
