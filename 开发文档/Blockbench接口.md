# Blockbench

> 非官方简体中文翻译｜[原文](https://blockbench.net/wiki/docs/blockbench/) · [返回目录](../README.md)

Blockbench 对象（object）提供了有用的变量和方法，用于与 Blockbench 的通用功能进行交互。

> [!WARNING]
> 
>     本页面的信息可能有部分已过时。你可以在 [Blockbench Reference Docs](https://web.blockbench.net/docs/variables/generated_api.Blockbench.html) 上找到最新的参考文档。
> 

<a name="information"></a>

## 信息（Information）

- Blockbench.isWeb 若 Blockbench 在网页浏览器中使用则为 true
- Blockbench.isMobile 若 Blockbench 在移动版中使用则为 true
- Blockbench.version Blockbench 已安装的版本
- Blockbench.openTime Blockbench 被打开时间的 Date 对象

<a name="flags"></a>

## 标志（Flags）

标志（Flags）可用于在一个 Blockbench 实例内保存一个二进制状态。

<a name="blockbenchaddflag-flag-string"></a>

#### Blockbench.addFlag( flag: String )

<a name="blockbenchremoveflag-flag-string"></a>

#### Blockbench.removeFlag( flag: String )

<a name="blockbenchhasflag-flag-string"></a>

#### Blockbench.hasFlag( flag: String )

<a name="import"></a>

## 导入（Import）

<a name="blockbenchimport-options-object-callback-function"></a>

#### Blockbench.import( options: Object, callback: function )

打开文件导入对话框并读取文件。

- options
  - startpath 文件对话框从哪个路径开始。仅在桌面端（desktop）可用
  - type 文件类型的名称。若未设置，将使用第一个扩展名
  - extensions 可导入的扩展名数组
  - multiple 若为 true，则可选择并加载多个文件
  - readtype 如何读取导入的文件。可以是 image、buffer 或 text（默认）。
  - title 用于导入对话框的标题。仅在桌面端可用。
  - errorbox 当 Blockbench 无法加载文件时是否显示错误对话框
- callback 在所有文件被读取后调用。
  - files: Array 已导入并读取的文件
    - path 文件的路径。在 Web 应用中只会返回名称
    - name 文件名
    - content 文件的内容。纯文本文件为 String，图片为 base64 字符串（仅 .tga 图片或 Web 应用中的图片）

<a name="blockbenchread-paths-options-callback"></a>

#### Blockbench.read( paths, options, callback )

在一个固定路径读取一个或多个文件。仅在桌面端应用（desktop app）可用。

- paths: Array 文件路径的列表。
- options: Object 导入选项。
  - readtype: String 如何读取导入的文件。可以是 image、buffer 或 text（默认）。
  - errorbox: Boolean 当 Blockbench 无法加载文件时是否显示错误对话框
- callback: Function。在所有文件被读取后调用。
  - files: Array 已导入并读取的文件
    - path: String 文件的路径。在 Web 应用中只会返回名称
    - name: String 文件名
    - content: String 文件的内容。纯文本文件为 String，图片为 base64 字符串（仅 .tga 图片或 Web 应用中的图片）

<a name="export"></a>

## 导出（Export）

<a name="blockbenchexport-options-callback"></a>

#### Blockbench.export( options, callback )

打开一个文件保存对话框，询问将文件保存到何处。在大多数浏览器中，文件只会以默认名称被下载。

- options: Object
  - startpath 文件对话框从哪个路径开始。仅在桌面端可用
  - type 文件类型的名称
  - extensions 可能扩展名的数组
  - name 建议的文件名。会被 startpath 覆盖。
  - content 文件的内容。纯文本文件可以是字符串，图片可以是 base64 字符串或路径。
  - savetype 如何保存文件。可以是 text（默认）、image 或 zip。
  - custom_writer 在桌面端应用中，你可以用它来创建一个保存文件的自定义函数。例如，可以用它来与旧文件合并。它有两个参数：content 和 path。
- callback: Function。在文件被导出后调用。
  - path 文件被导出到的路径。仅在桌面端应用上。

<a name="blockbenchwritefile-path-options-callback"></a>

#### Blockbench.writeFile( path, options, callback )

在指定路径写入一个文件。

- path: 文件路径
- options: Object
  - content 文件的内容。纯文本文件可以是字符串，图片可以是 base64 字符串或路径。
  - savetype 如何保存文件。可以是 text（默认）、image 或 zip。
  - custom_writer 在桌面端应用中，你可以用它来创建一个保存文件的自定义函数。例如，可以用它来与旧文件合并。它有两个参数：content 和 path。
- callback: Function。在文件被导出后调用。
  - path 文件被导出到的路径。

<a name="events"></a>

## 事件（Events）

监听并派发（dispatch）Blockbench 专属的事件

<a name="blockbenchon-event_id-callback"></a>

#### Blockbench.on( event_id, callback )

当 Blockbench 发出某个特定事件时运行一个函数

- event_id 要监听的事件
- callback 要执行的函数。有一个参数 data。

<a name="blockbenchdispatchevent-event_id-data"></a>

#### Blockbench.dispatchEvent( event_id, data )

触发一个事件。

- event_id 事件的名称，
- data 要提交给监听器的数据

<a name="blockbenchremovelistener-event_id-callback"></a>

#### Blockbench.removeListener( event_id, callback)

使用 `event_id` 和 `callback` 移除一个事件监听器。应在插件的 `onunload` 中使用，以清除事件监听器。

<a name="list-of-blockbench-events"></a>

### Blockbench 事件列表

| 事件 ID | 描述 |
| --- | --- |
| `remove_animation` | 在用户移除一个动画之后发出 |
| `display_animation_frame` | 当 Blockbench 渲染动画的一帧时发出 |
| `before_closing` |  |
| `create_session` | 用户创建一个编辑会话（edit session） |
| `join_session` | 用户加入一个编辑会话 |
| `quit_session` | 用户退出一个编辑会话 |
| `send_session_data` | 会话数据被传输，例如用于聊天通信或模型编辑 |
| `receive_session_data` | 会话数据被接收 |
| `user_joins_session` | 用户加入一个会话 |
| `user_leaves_session` | 用户离开一个会话 |
| `process_chat_message` |  |
| `update_settings` | 设置被更新 |
| `update_project_settings` | 项目设置被更新 |
| `save_project` | 一个项目被保存为 bbmodel |
| `load_project` | 一个项目从 bbmodel 被加载 |
| `new_project` | 一个新项目被创建 |
| `close_project` | 一个项目被关闭 |
| `saved_state_changed` | 一个项目被标记为已保存或未保存 |
| `add_cube` | 通过 Add Cube 添加了一个新的立方体 |
| `add_mesh` | 通过 Add Mesh 添加了一个新的网格 |
| `add_group` | 通过 Add Group 添加了一个新的组 |
| `add_texture_mesh` | 通过 Add Texture Mesh 添加了一个新的纹理网格 |
| `group_elements` | 通过 Group Elements 将被选中的内容包裹进一个新的组 |
| `update_selection` | 选择被更改，界面随之更新 |
| `update_keyframe_selection` | 关键帧选择被更改，界面随之更新 |
| `select_all` | 全选操作被用于根据上下文选中某类的全部内容 |
| `added_to_selection` | 一个元素被选中或添加到选择中 |
| `invert_selection` | 选择被反转 |
| `canvas_select` | 通过在 3D 视口（viewport）中点击来选中一个元素 |
| `canvas_click` |  |
| `change_texture_path` | 一个纹理的源文件被更改 |
| `add_texture` | 一个纹理被导入 |
| `finish_edit` | 一次编辑刚刚完成 |
| `finished_edit` | 一次编辑刚刚完成并被添加到撤销（undo）历史中 |
| `undo` | 用户使用了撤销（Undo） |
| `redo` | 用户使用了重做（Redo） |
| `load_undo_save` | 一次撤销保存的状态被加载 |
| `change_color` | 主颜色被更改 |
| `select_mode` | 一个模式被选中 |
| `unselect_mode` | 一个模式被取消选中 |
| `change_active_panel` | 用户当前所处的面板被更改，例如通过在某个新面板内点击 |
| `resize_window` | 窗口尺寸被更新，通过调整窗口大小或更新侧边栏等 |
| `press_key` | 一个按键被按下 |
| `select_format` | 一个格式被选中 |
| `convert_format` | 一个模型被转换为另一种格式 |
| `construct_format` | 一个插件创建了一个新格式 |
| `delete_format` | 一个插件删除了一个格式，例如通过卸载 |
| `select_project` | 用户选中了一个项目 |
| `unselect_project` | 用户取消选中了一个项目 |
| `setup_project` | 设置一个新项目以从文件或会话加载模型 |
| `update_project_resolution` | 项目纹理分辨率被更改 |
| `merge_project` | 一个项目被合并到另一个项目中 |
| `update_view` | 通过使用 Canvas.updateView API 更新视图 |
| `update_camera_position` | 相机位置被更新 |
| `render_frame` | 一帧被渲染 |
| `construct_model_loader` | 一个插件创建了一个新的模型加载器（model loader） |
| `delete_model_loader` | 一个插件删除了一个模型加载器，例如通过卸载 |
| `update_recent_project_data` | 最近项目的列表及其数据正在被更新 |
| `update_recent_project_thumbnail` | 某个项目的最近项目缩略图正在被更新 |
| `load_from_recent_project_data` | 诸如纹理和动画之类的缓存数据从某个最近项目条目被加载 |
| `edit_animation_properties` | 一个动画的属性被用户编辑 |
| `select_preview_scene` | 一个预览场景（preview scene）被选中 |
| `unselect_preview_scene` | 一个预览场景被取消选中 |

<a name="drag-and-drop-files"></a>

## 拖放文件（Drag and Drop Files）

<a name="blockbenchadddraghandler-id-options-callback"></a>

#### Blockbench.addDragHandler( id, options, callback )

处理指定文件类型的文件放置（drop）事件

- id 处理器的 ID
- options: Objecct
  - extensions 会触发此处理器的扩展名数组
  - element
  - addClass
  - propagate
  - readtype 如何读取放置的文件。参见 Blockbench.read
  - errorbox 当 Blockbench 无法加载文件时是否显示错误消息。
- callback: Function。在所有文件被读取后调用。
  - files: Array 已导入并读取的文件
    - path 文件的路径。在 Web 应用中只会返回名称
    - name 文件名
    - content 文件的内容。纯文本文件为 String，图片为 base64 字符串（仅 .tga 图片或 Web 应用中的图片）

<a name="blockbenchremovedraghandler-id"></a>

#### Blockbench.removeDragHandler( id )

使用其 ID 移除并禁用一个拖放处理器。

<a name="icons"></a>

## 图标（Icons）

图标在 Blockbench 中广泛用于操作（actions）、菜单和插件。Google Material 图标、Font Awesome 的 Regular、Solid 和 Brands 系列，以及一组自定义的 Blockbench 图标均可用。

<a name="blockbenchgeticonnode-string-color"></a>

#### Blockbench.getIconNode( string, color)

为指定图标返回一个 HTML 节点（node）。

- string 指定图标的包（pack）和名称。
  - 以 fa 开头的字符串返回 Font Awesome 图标。示例：'fa-bone'
  - 前置 far. 或 fas. 可在 regular 与 solid 图标之间选择。示例：'fas.fa-circle'
  - 普通字符串将返回一个 Google Materials 图标
  - 以 icon- 开头的字符串将返回自定义的 Blockbench 图标（参见下方列表）
  - Base64 图片字符串将以图标格式返回一个图片/纹理
  - 传入一个函数将运行该函数并使用其返回值来确定图标
  - 若为 undefined，将返回一个问号图标
- color 可选。用特定颜色为图标着色。可以是 x、y 或 z，以表示通用坐标轴颜色，也可以是用于自定义颜色的 CSS 颜色字符串。

<a name="available-icons"></a>

### 可用图标（Available Icons）

- Google Material 图标
- Font Awesome Free 图标
- 自定义 Blockbench 图标：
  - icon-mirror_x
  - icon-mirror_y
  - icon-mirror_z
  - icon-saved
  - icon-player
  - icon-player_head
  - icon-zombie
  - icon-baby_zombie
  - icon-armor_stand
  - icon-armor_stand_small
  - icon-ground
  - icon-hud
  - icon-inventory_full
  - icon-inventory_nine
  - icon-inventory_single
  - icon-bow
  - icon-crossbow
  - icon-x11
  - icon-blockbench
  - icon-blockbench_inverted
  - icon-vertexsnap
  - icon-create_bitmap
  - icon-objects
  - icon-bb_interface
  - icon-sketchfab
  - icon-optifine_file
  - icon-format_bedrock
  - icon-format_block
  - icon-format_free
  - icon-format_java
  - icon-format_optifine
  - icon-format_bedrock_legacy
