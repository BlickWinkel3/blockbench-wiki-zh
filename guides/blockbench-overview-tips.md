# Blockbench 概览与技巧

> 非官方简体中文翻译｜[原文](https://blockbench.net/wiki/guides/blockbench-overview-tips/) · [返回目录](../README.md)
> 原文作者：[MasterianoX](https://github.com/MasterianoX)

<a name="community"></a>

## 社区

<a name="discord"></a>

### Discord

加入 [Blockbench Discord 服务器](https://discord.gg/blockbench)，它是 Blockbench 社区的核心！你可以讨论进行中的项目、分享完成的模型、提问、协作、参加活动，或者只是和社区一起放松交流。

<a name="sketchfab"></a>

### Sketchfab

Sketchfab 是一个用于发布、分享、发现、购买和出售 3D、VR 与 AR 内容的平台。许多 Blockbench 创作者已经用它来展示自己的作品。

你可以直接从 Blockbench 把模型上传到 Sketchfab，方法是前往 "File" > "Export" > "Upload to Sketchfab"。上传到 Sketchfab 后，你可以调整光照和效果，创建渲染图或分享你的模型。你也可以建立自己的作品集，或将模型嵌入到你的网站中。

<a name="sharing-models"></a>

### 分享模型

你可以轻松地与他人分享 Blockbench 模型。前往 "File" > "Export" > "Share"，复制短链接并发送给某人。他们可以点击链接，在网页版应用中查看或编辑模型。

<a name="streamer-mode"></a>

### 主播模式

如果你直播 Blockbench，但不想让观众看到你制作的其他项目，可以在设置中启用主播模式（"File" > "Preferences" > "Settings..." > "General"）。它会隐藏可能敏感的信息，比如未发布的项目。

![streamer Mode](../assets/images/wiki/guides/blockbench_guide/streamer_mode.png)

<a name="interface"></a>

## 界面

Blockbench 的默认界面由 Viewport（视口，1，红色）、Left Sidebar（左侧边栏，2，蓝色）、Right Sidebar（右侧边栏，3，粉色）、Menu Bar（菜单栏，4，黄色）、Main Toolbar（主工具栏，5，橙色）、Mode Tabs（模式标签，6，白色）和 Status Bar（状态栏，7，绿色）组成。侧边栏包含不同的面板（例如 Outliner、UV Panel 等），具体取决于界面模式（Edit、Paint、Animate、Display）。

![Blockbench Interface](../assets/images/wiki/guides/blockbench_guide/blockbench_interface.png)

<a name="viewport"></a>

### Viewport（视口）

轴（axis，复数 axes）是坐标系中定义维度的参考线。在 3D 空间中有三条轴：X、Y 和 Z。在 Blockbench 中，X 代表宽度，Y 代表高度，Z 代表长度。坐标系的原点是三条轴相交的点，即其坐标为 (0, 0, 0)。每条轴沿 + 方向（从原点指向箭头所指方向）坐标增大，沿 - 方向（从原点指向箭头所指方向的反向）坐标减小。

坐标网格由等间距的相交线（从各轴开始）构成。可以在 "Settings" > "Grid" 中切换不同的网格选项。

- 小网格（Small Grid）：单个 1x1 米、像素精确的网格和轴
- 方块网格（Block Grid）：小网格周围额外的 1x1 米方格
- 精确方块网格（Precise Block Grid）：使方块网格像素精确
- 大立方体（Large Box）：3x3x3 边界
- 方块网格大小（Block Grid Size）：定义方块网格包含多少米
- 显示模式（Display Mode）：网格在 Display 模式下可见
- 绘制网格（Painting Grid）：在 Paint Mode 下覆盖模型已贴图部分的网格

默认情况下，间距等于 1 个像素单位（1 米等于 16 个单位），但可以在 "Settings" > "Snapping" > "Grid Resolution" 中调整。

在 Viewport 中导航有三种主要动作（旋转、拖动和缩放）。这些控制可以在 Keybindings（快捷键）中调整，可以手动设置，也可以加载按键映射。以下是默认按键映射列表：

- Default (Trackpad)（默认（触控板））
  - 旋转（Rotate）：鼠标左键
  - 拖动（Drag）：鼠标右键
  - 缩放（Zoom）：Shift + 鼠标左键
- Default (Mouse)（默认（鼠标））
  - 旋转（Rotate）：鼠标中键
  - 拖动（Drag）：Shift + 鼠标中键
  - 缩放（Zoom）：Ctrl + 鼠标中键
- Blender
  - 旋转（Rotate）：鼠标中键
  - 拖动（Drag）：Shift + 鼠标中键
  - 缩放（Zoom）：Ctrl + 鼠标中键
- Cinema 4D
  - 旋转（Rotate）：Alt + 鼠标左键
  - 拖动（Drag）：Alt + 鼠标中键
  - 缩放（Zoom）：Shift + 鼠标左键
- Maya
  - 旋转（Rotate）：Alt + 鼠标左键
  - 拖动（Drag）：Alt + 鼠标中键
  - 缩放（Zoom）：Alt + 鼠标右键
在 Viewport 中，滚动操作普遍用于放大和缩小。

变换 Gizmo（Transform Gizmos）是 Viewport 中用于移动、调整大小和旋转元素及组的控件。轨道 Gizmo（Orbit Gizmo）是 Viewport 右下角的一组控件，用于旋转相机并切换到侧视图。

<a name="sidebars"></a>

### 侧边栏（Sidebars）

侧边栏包含的面板取决于界面模式。Outliner 显示模型的组件和层级结构，并提供添加、删除、移动、父子绑定、锁定以及切换元素和组的操作。其余面板是特定于模式的，将在各自界面模式的章节中详细介绍。如果你只想专注于模型本身，可以按下小箭头图标（位于状态栏的右角和左角）来切换侧边栏。两个侧边栏也可以使用 Ctrl+B 快速切换（此快捷键可在 Preferences 中更改）。

<a name="toolbars"></a>

### 工具栏（Toolbars）

工具栏是一个可自定义的栏，包含若干操作，通常位于面板顶部。要自定义工具栏，请点击该栏最后一个工具右侧的三个点（使用 "Customize" 添加更多工具，使用 "Reset" 恢复默认设置）。数字滑块是工具栏中的输入控件，支持多种输入方式（滑动、按箭头和使用数学表达式）。

<a name="main-toolbar"></a>

### 主工具栏（Main Toolbar）

主工具栏是 Viewport 上方的工具栏。它自带一组依赖于界面模式的默认工具，但和其他所有工具栏一样可以自定义。要自定义它，请点击该栏最后一个工具右侧的三个点（使用 "Customize" 添加更多工具，使用 "Reset" 恢复默认设置）。

<a name="interface-modes"></a>

### 界面模式（Interface Modes）

界面模式为创作过程的不同部分提供各种工具。

- Edit Mode（编辑模式）：设计和定位模型，并设置它们的 UV 映射和骨骼结构
- Paint Mode（绘制模式）：创建和编辑纹理
- Animate Mode（动画模式）：为模型制作动画（在允许的格式中）
- Display Mode（显示模式）：特定于 Minecraft 方块格式；用于定义模型在游戏中的显示方式（在手中、在物品展示框中、在物品栏中等等）

<a name="status-bar"></a>

### 状态栏（Status Bar）

状态栏包含侧边栏切换箭头和关于模型的易于访问的信息。

- 切换侧边栏（Toggle Sidebar）：左右箭头，分别用于隐藏和显示左右侧边栏
- 格式图标（Format Icon）：告诉你模型格式的图标（悬停可阅读）
- 模型标识符（Model Identifier）：说明模型标识符名称的文本（可在 "File" > "Project..." 中编辑）
- 当前工具可用的修饰键（如果有）
- 关于当前模型的自动警告或错误
- FPS 指示器（FPS Indicator）：Blockbench 在任意时刻显示的每秒帧数

<a name="sliders"></a>

### 滑块（Sliders）

界面中各处包含数字滑块，用途各异，例如调整元素变换、控制笔刷大小等。
滑块是一种组合输入类型，支持多种输入方法：

- 滑动（Sliding）：将鼠标光标（或触摸设备上的手指）移到中央的数字上。向右滑动增大数值，向左滑动减小数值。根据输入类型，你可以按住 Shift 或 Control 来调整增量。
- 箭头（Arrows）：将鼠标悬停在输入框上。会出现两个分别指向右和左的箭头。按下这些箭头可增大和减小数值。
- 手动输入（Manual Input）：单击数字一次以激活文本编辑。输入新的数值。按 Enter 或点击其他位置以确认更改。
- 双击（Double Click）：双击数字可将数值重置回 0 或相应的默认值。
- 表达式（Expressions）：单击数字一次以激活文本编辑。手动输入支持使用 MolangJS 语法的数学表达式。
这样做的好处是，表达式会分别应用于每个实例。例如，你可以在所选立方体的旋转值中输入 math.random(-30, 30)。这将为所有立方体随机化旋转，并且每个立方体最终都会得到不同的旋转。
你可以用 +、+-、* 或 / 作为表达式的前缀，分别表示与上一个值相加、相减、相乘或相除。例如，在尺寸输入框中输入 *2 会使所有选中元素的尺寸值翻倍。
你也可以在表达式中使用 val 或 n 作为上一个值的占位符。

<a name="general"></a>

## 通用

<a name="terminology"></a>

### 术语

以下是一些有用的词汇及其定义，方便你清楚地沟通正在制作或遇到困难的内容。

- 组（Group）：包含元素和其他组的组织结构
- 骨骼（Bone）：可以旋转的组（即在支持组旋转的格式中）
- 元素（Element）：Outliner 中不是组的任何内容（例如立方体、定位器等等）
- 立方体（Cube）：几何体中的元素（指所有长方体，无论尺寸如何，而不仅仅是几何意义上的立方体）
- 平面（Plane）：只有 2 个面的特殊立方体类型（因为立方体的某个维度为 0）
- 定位器（Locator）：模型中无维度的元素，可用作参考点（例如用于定位粒子）

<a name="keybindings"></a>

### 快捷键（Keybindings）

快捷键（键盘快捷键）是加快工作流程的主要方式之一。要了解它们，可以将鼠标悬停在操作上（快捷键会显示在标签旁边）、打开菜单，或在 "Preferences" > "Keybindings" 中搜索。如果某个操作没有快捷键，大多数情况下你可以在 "Preferences" > "Keybindings" 中定义一个。默认快捷键也可以在那里更改。

<a name="selecting-elements"></a>

### 选择元素

可以在 Viewport 和 Outliner 中通过左键单击来选择元素。

- 按住 Ctrl 同时左键单击可选择多个元素
- 在 Outliner 中按住 Shift 可选择一段连续范围的元素
- 在 Viewport 中按住 Shift 可选择整个组
- 在 UV 面板中按住 Ctrl 同时左键单击一个 UV 岛，可根据元素的 UV 贴图来选择元素
- 使用 Ctrl+A 选择所有元素

<a name="screenshots"></a>

### 截图

按 Ctrl + P 可截取屏幕截图（该快捷键可在 Preferences 中更改）。或者，打开 Preview 菜单（在 Viewport 中右键单击，或点击 Viewport 右上角的 3 个点）并选择 "Screenshot Model"。在 Preview 菜单中，你还可以在截图前选择预设角度之一，或创建、保存和加载自己的角度。

![Angles](../assets/images/wiki/guides/blockbench_guide/angles.png)

<a name="background-image"></a>

### 背景图像

你可以将背景图像加载到 Blockbench 中。背景有助于自定义界面、加载参考图像或用作蓝图。打开 Preview 菜单（在 Viewport 中右键单击，或点击 Viewport 右上角的 3 个点）来加载和编辑背景图像。

<a name="view-mode"></a>

### 视图模式（View Mode）

按 Z 可在 Textured（带纹理）、Solid（实体）和 Wireframe（线框）模式之间切换。Solid 模式使你能够在不带纹理的情况下查看模型的形状。Wireframe 模式仅显示形状轮廓，让你可以看穿模型，从而更轻松地对齐立方体和轴心点。

<a name="backups"></a>

### 备份

在 Blockbench 中，丢失进度通常不是问题，因为它默认每 10 分钟创建一次自动备份（你可以在 Settings 中调整间隔时长）。点击 "Help" > "Open Backup Folder" 并找到相应的备份文件。

<a name="progressive-web-app"></a>

### 渐进式 Web 应用

你可以将 Blockbench 安装为渐进式 Web 应用（Progressive Web App）。它介于桌面应用和网页应用之间，在手机和平板上特别有用。PWA 可以全屏启动并离线运行！可在 [Download 页面](https://blockbench.net/downloads/) 找到安装说明。

<a name="edit-mode"></a>

## Edit Mode（编辑模式）

<a name="panels"></a>

### 面板

UV 面板（UV Panel）由 UV Editor（UV 编辑器）、纹理大小、Full View（会弹出一个包含更大版本 UV 编辑器的对话框）和 UV Window 按钮（会弹出一个将所有面并排显示的对话框）组成。在 Box UV 模式下，还有一个 UV Overlay 开关（用于一次性显示/隐藏所有 UV 贴图）和一个 Mirror UV 操作（用于在 X 轴上镜像 UV）。UV Editor 带有两个滑块，分别用于水平和垂直位置。在 Per-Face UV 模式下，UV Editor 中每个面的 UV 有不同的标签页。UV Editor 还带有四个滑块，两个用于位置，两个用于缩放。

Textures 面板包含所有已导入纹理的列表以及两个操作——Import Texture 和 Create Texture。

Element 面板包含带有若干组滑块的工具栏，分别用于 Position（位置）、Size（尺寸）、Pivot Point（轴心点）和 Rotation（旋转）。在 Size 滑块旁边，还有 Inflate 滑块；在 Pivot Point 滑块旁边，还有 Center Pivot 操作。

<a name="tools-actions"></a>

### 工具与操作

![Edit Main Toolbar](../assets/images/wiki/guides/blockbench_guide/edit_main_toolbar.png)

Edit Mode 下的主工具栏默认提供以下工具：

- Move（移动）：平移元素和骨骼。
- Resize（调整大小）：更改元素的尺寸。
- Rotate（旋转）：旋转元素和骨骼。
- Pivot Tool（轴心点工具）：移动立方体和骨骼的轴心点（旋转中心）。
- Vertex Snap（顶点吸附）：通过移动或缩放两个立方体（每个立方体的一个顶点）来连接它们，使一个顶点到达另一个顶点。

按 Space 或双击可在替代工具之间切换（Move 和 Resize；Rotate 和 Pivot Tool）。此快捷键可在 Preferences 中更改。

变换空间（Global、Bone、Local）定义了元素/骨骼及其轴心点将如何根据它们的绝对和相对位置及旋转进行平移。

<a name="bones-parenting"></a>

### 骨骼与父子绑定

父子绑定（Parenting）是将骨骼按层级顺序相互连接的过程。子骨骼可以单独操作，但它们也被迫跟随父骨骼。这对于摆姿势和动画至关重要。最好的骨骼结构是能实现最直观骨骼操作的结构（例如，如果躯干移动，手臂应该跟随）。父子绑定应该由内向外进行，从近端骨骼（更靠近身体中心）到远端骨骼（远离身体）。与父子绑定一样，正确设置轴心点是创建骨骼结构最重要的部分。摆姿势和制作动画也可以由内向外进行（如下图中标记为 1-4 所示）。为了获得更清晰的工作流程，骨骼应有一致的命名规范。

![Parenting](../assets/images/wiki/guides/blockbench_guide/parenting.png)

<a name="pivot-points"></a>

### 轴心点（Pivot Points）

轴心点是骨骼的旋转中心。不应随意放置（下图最左侧的示例），因为那样会导致动画和/或模型后续编辑出现问题。旋转中心通常不应位于几何体中心（下图中间的示例）。作为一般规则，轴心点应位于关节中心（两块骨骼之间的连接点；下图最右侧的示例）。

![Pivot Points](../assets/images/wiki/guides/blockbench_guide/pivot_points.png)

可以使用 Pivot Tool（在主工具栏中找到）在视口中设置轴心点，或使用滑块（在 Element 面板中找到）在侧边栏中设置。也可以使用 Pivot Point 滑块旁边的按钮将轴心点居中到所选内容。

![Pivot Tool](../assets/images/wiki/guides/blockbench_guide/pivot_tool.png)

<a name="vertex-snap"></a>

### 顶点吸附（Vertex Snap）

为了修复某些元素位置上的裂缝和细微瑕疵，你可以使用 Blockbench 的 Vertex Snap 工具。这是一种将一个元素的顶点移动，使其与另一个元素的顶点完全重合的方法。你应在主工具栏中选择 "Vertex Snap"，并根据要执行的操作在下拉菜单中选择 "Move" 或 "Scale"。

1. 模型上的一个立方体位置不正确。
1. 选择你要移动（或缩放）的立方体。点击它需要吸附的某个顶点。
1. 选择你要吸附到的立方体，并点击它的某个顶点（即第一个立方体顶点所要指向的位置）。悬停时两个顶点之间会出现一条线。
1. 立方体被吸附到正确的位置。

![Vertex Snap](../assets/images/wiki/guides/blockbench_guide/vertex_snap.png)

Vertex Snap 也可以作为卷尺使用。只需选择一个顶点并悬停到另一个顶点上。你会在状态栏中看到两个顶点之间的距离。

<a name="inflation-deflation"></a>

### 膨胀与收缩

Inflate 功能使你能够在所有轴上（在所有方向上）以相同的数值缩放立方体，同时无论 UV 模式如何（per-face 或 box UV）都保持 UV 映射不变。Inflate 滑块可以在 Element 面板中 Size 滑块的旁边找到。

![Inflate](../assets/images/wiki/guides/blockbench_guide/inflate.png)

<a name="z-fighting"></a>

### Z-Fighting（深度冲突）

Z-buffer 是一种管理 3D 图形中图像深度坐标的技术，有助于区分被渲染的对象与隐藏在其后面的对象。Z-fighting 是由于共面立方体（或几乎共面的立方体）共享相同的 Z 值而产生的一种伪影。它会导致两个面的片段都被渲染。为避免这种情况，如果几何体允许，可以将立方体移开冲突位置（1），或者对其中的一个进行膨胀/收缩（2）。

![Z-Fighting](../assets/images/wiki/guides/blockbench_guide/z_fighting.png)

<a name="transform"></a>

### 变换

![Transform](../assets/images/wiki/guides/blockbench_guide/transform.png)

Rotate 功能使你能够将选中的元素在任意轴上沿任一方向旋转 90°。在 per-face UV 映射中，执行旋转操作后面贴图保持不变。Box UV 无法保留贴图，因此通常最好使用骨骼来整体旋转数量较多的元素。

在许多情况下，模型上有需要对称的形状。使用 Flip 功能，你可以只在一侧制作这些元素/骨骼并将它们镜像到另一侧，而不必手动完成所有工作。它在所有三条轴上都有效，但 X 轴可能是最常用的。它还会自动将骨骼从左到右重命名，反之亦然（例如，复制体称为 leg_right2，但当你翻转它时，名称会变为 leg_left）。

模型需要在坐标网格上对齐（大多数情况下在 X 和 Z 轴上居中）。要可靠地做到这一点，请对你希望模型居中的轴使用 Center 功能。

<a name="paint-mode"></a>

## Paint Mode（绘制模式）

<a name="panels-1"></a>

### 面板

UV 面板包含与 Edit Mode 中相同的功能。然而，在 Paint Mode 中，UV Editor 可以用于绘制，而不是设置 UV 映射。

Textures 面板包含所有已导入纹理的列表以及两个操作——Import Texture 和 Create Texture。

Color 面板包含 Color Bar（颜色栏，显示所选颜色及其 HEX 值，以及 Color History 颜色历史）。在其下方有三个标签页：Picker（显示 HSV 颜色选择器）、Palette（显示调色板，带有导入、导出、生成、排序和加载调色板的选项）和 Both（同时显示 HSV 颜色选择器和调色板）。HSV 颜色选择器除了色相色带和饱和度/明度坐标系外，还包含 HSV 滑块和两个操作——Add To Palette 和 Pick Screen Color。

<a name="tools-actions-1"></a>

### 工具与操作

![Paint Main Toolbar](../assets/images/wiki/guides/blockbench_guide/paint_main_toolbar.png)

Paint Mode 下主工具栏中可以找到的工具：

- Paint Brush（画笔）：在模型表面或 UV Editor 中绘制。
- Paint Bucket（油漆桶）：（根据 Fill Mode）用单一颜色填充面、立方体或纹理中相连或分离的区域。
- Eraser（橡皮擦）：将纹理上的像素替换为透明。
- Color Picker（颜色选择器）：从纹理的现有部分选择颜色。颜色选择器也适用于背景图像。这样你就可以直接从参考图像中取色，而不必创建新的调色板。按住 Alt 会在按住 Alt 期间临时切换到颜色选择器（松开 Alt 后切回）。这是优化绘制工作流程的好方法。按 Space 切换到 Color Picker。
- Draw Shape（绘制形状）：绘制简单形状（实心/空心矩形、实心/空心椭圆）。
- Gradient Tool（渐变工具）：创建颜色渐变。
- Copy Paste Tool（复制粘贴工具）：选择、复制/剪切和粘贴纹理的局部。

可以为某些工具定义大小、不透明度（缺乏透明度）和柔和度（边缘周围的渐变透明度）。使用 Paint Brush 或 Eraser 时按住 Shift 可绘制直线。

加快纹理制作过程的操作：

- Mirror Painting（镜像绘制）：根据 X 轴自动将所有编辑复制到模型的另一侧。
- Lock Alpha Channel（锁定 Alpha 通道）：禁止在纹理的透明部分上绘制。
- Painting Grid（绘制网格）：切换覆盖模型已贴图部分的像素网格。

<a name="texture-preview"></a>

### 纹理预览

你可以使用外部图像编辑器，并使用 Blockbench 进行实时 3D 预览。对于常规的像素画纹理，你可以直接使用 Blockbench 的像素画工具，而无需外部软件。

<a name="animate-mode"></a>

## Animate Mode（动画模式）

<a name="panels-2"></a>

### 面板

Animations 面板包含所有动画的列表、每个动画长度的滑块，以及创建和导入动画的操作。你可以通过左键单击在列表中选择一个动画，通过右键单击打开 Animation Menus（动画菜单），通过双击打开 Animation Properties（动画属性）。

Keyframe 面板包含时间码滑块和插值下拉菜单。它还会说明这是一个旋转、位置还是缩放关键帧，并包含每个轴的文本输入框。

Bone 面板与 Edit Mode 中的 Element 面板类似。但是，它只允许调整骨骼属性，因为元素无法制作动画。

Timeline（时间轴）提供动画及其属性的概览。它由 Header（表头）和 Main View（主视图，可以是 Keyframe View 或 Graph Editor View）组成。Keyframe View 允许你一次性设置和显示所有活动通道的关键帧。Graph Editor View 允许你在选定通道中调整动画曲线。

<a name="timeline-header"></a>

### Timeline Header（时间轴表头）

![Timeline Header](../assets/images/wiki/guides/blockbench_guide/timeline_header.png)

在 Timeline Header 中有若干操作，用于调整 Timeline 和预览动画。

- Toggle Graph Editor（切换曲线编辑器）：在 Keyframe View 和 Graph Editor View 之间切换
- Filter Channels（过滤通道）：切换通道类型和空通道的可见性
- Clear Timeline（清空时间轴）：将所有未选中的骨骼从 Timeline 中隐藏
- Animate Effects（动画特效）：添加用于为粒子、声音和指令制作动画的通道
- Set Marker（设置标记）：添加/删除标记
- Playback Speed（播放速度）：以百分比决定动画速度的滑块
- Previous/Next Keyframe（上一个/下一个关键帧）：用于在动画中跳转的走带控制
- Play Animation（播放动画）：开始/停止所选动画

<a name="timeline-main-view"></a>

### Timeline Main View（时间轴主视图）

![Timeline Main View](../assets/images/wiki/guides/blockbench_guide/timeline_main_view.png)

Time Ruler（时间标尺）是（位于 Main View 顶部的）一条带，使用等间距的刻度（时间单位）以图形方式表示时间。Time Ruler 上的蓝色方括号表示动画的结束。

Playhead（播放头）是顶部带箭头的蓝色垂直线，显示动画中的当前时间。在 Timeline 上拖动时，Playhead 默认会吸附到有效的帧时间。按住 Ctrl 可禁用吸附并平滑移动它。

Timecode（时间码，左上角）显示 Playhead 的当前位置。你可以输入以编辑 Timecode，从而跳转到动画中的特定时间。

Markers（标记）是 Time Ruler 上的指示器，可用于标记动画中的重要时间点，并让你快速跳转到它们。右键单击时，它们可以被着色为不同颜色或被删除。

在最左侧、Timecode 下方，是所有骨骼及其通道的列表。Timeline Tracks（时间轴轨道）是（Time Ruler 下方的）行，其中定义了每个通道的关键帧（每条轨道属于一个通道）。

关键帧（Keyframes）是动画中任何变化的起点和终点。它们在 Timeline Track 上以菱形（用于线性插值）和圆形（用于平滑插值）表示。可以通过左键单击并拖动来选择一组关键帧。你可以通过给关键帧颜色编码来组织时间轴。选择一个关键帧（或一组关键帧）并右键单击以选择标记颜色。

面板底部的 Scrollbar（滚动条）让你可以平移 Main View。

<a name="display-mode"></a>

## Display Mode（显示模式）

<a name="actions"></a>

### 操作

"Copy" 和 "Paste" 操作允许你将值从一个 Slot 转移到另一个 Slot。"Apply Preset" 操作提供用于不同目的的默认值列表（例如 items、blocks 等）。"New Preset" 操作用于将你自己的预设（为一个或多个 Slot 定义的值）添加到列表中。

![Display Actions](../assets/images/wiki/guides/blockbench_guide/display_actions.png)

<a name="slots"></a>

### Slot（插槽）

模型的旋转、平移和缩放可以针对每个 Slot 单独定义。

- Thirdperson（第三人称，左和右）：第一人称视角之外（即对其他玩家，或使用 F5 切换视角时）
- Firstperson（第一人称，左和右）：在第一人称视角下，手持模型对持有它的玩家所呈现的样子
- Head（头部）：放置在实体头上时
- Ground（地面）：掉落在地面上时（悬浮于地面上方）
- Frame（物品展示框）：在物品展示框中时
- GUI（图形用户界面）：在 GUI 中时（例如在物品栏槽位中）

GUI 显示提供两种光照选项：Side Light（侧光）和 Front Light（前光）。侧光适用于以一定角度显示的模型（如原版 Minecraft 中的方块）。前光适用于直接面对屏幕/玩家的模型。请务必使用正确的一种，以免你的模型在物品栏其余部分中显得突兀。

<a name="reference-model"></a>

### 参考模型（Reference Model）

某些 Slot 有不同的显示参考。可以根据模型的用途在它们之间切换。例如，Thirdperson 和 Head Slot 提供在玩家、僵尸、幼年僵尸、盔甲架和小盔甲架上显示模型的选项。
