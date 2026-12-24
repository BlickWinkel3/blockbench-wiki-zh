# 历史版本

> 非官方简体中文翻译｜[原文](https://blockbench.net/wiki/blockbench/legacy-versions/) · [返回目录](../README.md)

本页列出了在切换到 Github Releases 之前的版本与更新日志。

**警告：** 本页已不再更新！

你可以在 [github.com/JannisX11/blockbench/releases](https://github.com/JannisX11/blockbench/releases) 上找到最新的 Blockbench 更新。

<a name="_341"></a>

### 3.4.1

<a name="bugfixes"></a>

##### 错误修复

- 替换纹理时 UV 编辑器中的纹理无法正确更新
- glTF 导出器中 Keyframe（关键帧）顺序的问题
- 动画中轴控制 gizmo 居中帧的时机过晚
- 熊猫皮肤模型无法加载
- [#540](https://github.com/JannisX11/blockbench/issues/540) 打开显示菜单后出现微小的移动偏移
- [#541](https://github.com/JannisX11/blockbench/issues/541) 在动画标签页右键点击立方体并将其隐藏没有任何作用
- [#542](https://github.com/JannisX11/blockbench/issues/542) 在外部编辑纹理会破坏其 UV 编辑器
- [#544](https://github.com/JannisX11/blockbench/issues/544) 加载 .bbmodel 时纹理会重置
- [#545](https://github.com/JannisX11/blockbench/issues/545) 处于绘制模式时透视视图网格未被隐藏
- [#546](https://github.com/JannisX11/blockbench/issues/546) 较大画笔/橡皮擦缩放比例下的异常行为
- [#547](https://github.com/JannisX11/blockbench/issues/547) 移动 Locator 时轴控制不会改变位置
- [#549](https://github.com/JannisX11/blockbench/issues/549) 加载为任意面定义了 UV 的立方体会破坏其他没有 UV 的面

<a name="downloads"></a>

##### 下载

- 下载页面

<a name="_340-the-paint-tool-update"></a>

### 3.4.0 – 画笔工具更新

<a name="changes"></a>

##### 更改

- 新增矩形/圆形绘制工具
- 新增纹理选择与复制/粘贴工具
- 新增镜像绘制选项
- Sketchfab 上传器现在支持动画
- 新增 glTF 导出格式
- 新增摄像机角度预设
- 新增动画通道的静音开关
- 新的变换空间选择器
- 为 GIF 录制器新增长度模式
- 扩展了油漆桶颜色模式：全局颜色与连通颜色
- 新增对更多调色板格式的支持：ACT、ACO、ASE
- 移除了 .bbpalette 导出，改用更通用的 .gpl 调色板格式
- 新增两个新的调色板预设
- 为自由格式解锁动画
- 为缩放工具新增按钮，可围绕元素枢轴或选区中心进行缩放
- 快捷键现在显示在描述提示中
- 重新设计了工具栏选择控件
- 新增新的皮肤模式模板：唤魔者尖牙、疣猪兽、猪灵、箱子、钟、烈焰人
- 基础网格现在在绘制模式下被隐藏
- 移除了噪点画笔选项
- 为视图菜单新增着色开关
- 移动工具的新图标
- 新增“界面”设置类别
- 新增开发者子菜单
- 新增更多事件钩子
- 更新至 Electron 8.0.2
- 更新至 Three.JS 114
- 各种性能改进

<a name="bugfixes-1"></a>

##### 错误修复

- GIF 录制器将黑色渲染为透明
- 导出的 GIF 有黑色描边
- 拖拽处理器扩展名区分大小写
- 拖拽处理器无法正确读取二进制文件
- 数值滑块默认使用立方体网格分辨率
- 弹出式取色器中的确认按钮位置偏移
- 使用重新缩放 gizmo 后变换 gizmo 视觉上出现错乱
- 皮肤模式中无法使用幻影模型模板
- 生成模板时的 UV 映射问题
- [#508](https://github.com/JannisX11/blockbench/issues/508) GIF 压缩
- [#517](https://github.com/JannisX11/blockbench/issues/517) 第二张模板纹理的项目分辨率
- [#521](https://github.com/JannisX11/blockbench/issues/521) 什么都不渲染。
- [#524](https://github.com/JannisX11/blockbench/issues/524) 打开包含多张纹理的 .bbmodel 时，已分配的纹理会重置
- [#527](https://github.com/JannisX11/blockbench/issues/527) “另存为文本”背景框不会根据名称长度缩放
- [#528](https://github.com/JannisX11/blockbench/issues/528) 将剔除面设置为“无”时，关闭 UV 编辑器后会立即重置

<a name="downloads-1"></a>

##### 下载

- 下载页面

<a name="_331-a-bugfix-update"></a>

### 3.3.1 – 错误修复更新

<a name="changes-1"></a>

##### 更改

- 新增新的皮肤模板：末影龙、铁傀儡、船、矿车、Java 版狐狸
- 现在可以从 PNG 图片导入调色板
- 为对话框中的文件输入框新增清除按钮

<a name="bugfixes-2"></a>

##### 错误修复

- 立方体计数器不再位于 Outliner（大纲面板）工具栏中
- 未选中元素时 UV 编辑器菜单无法打开
- 编辑模式下 GUI 正面光照仍然可见

<a name="downloads-2"></a>

##### 下载

- 下载页面

<a name="_330-the-skin-update"></a>

### 3.3.0 – 皮肤更新

2020 年 1 月 23 日

<a name="changes-2"></a>

##### 更改

- 新增皮肤编辑模式
- 新增帮助菜单
- 新增动画 Timeline（时间轴）标记
- 为物品模型新增正面 GUI 光照选项
- 为数值滑块新增轴颜色指示器
- 变换偏移现在显示在状态栏中
- 新增前后移动关键帧的操作
- 为动画新增预粒子效果脚本输入
- 上一个/下一个关键帧按钮现在仅限当前动画器与通道
- 在 Sketchfab 上传成功对话框中新增指向 Sketchfab 设置指南的链接
- 绘制工具现在使用十字准星光标
- 画笔现在会在 UV 编辑器面板中围绕光标显示画笔目标
- [#439](https://github.com/JannisX11/blockbench/issues/439) 为 OptiFine JPM 新增 Box UV 开关
- [#496](https://github.com/JannisX11/blockbench/issues/496) 将导出的 OBJ 模型缩小 16 倍
- [#509](https://github.com/JannisX11/blockbench/issues/509) 在非 Box UV 模型上使用 Box UV 模板的选项
- [#511](https://github.com/JannisX11/blockbench/issues/511) 从剪贴板加载背景

<a name="bugfixes-3"></a>

##### 错误修复

- 双击数值滑块不会立即重置数值
- 空子菜单未被隐藏
- JSON 编译器无法正确写入制表符
- 动画纹理在 UV 编辑器中显示不正确
- 处于默认值的立方体枢轴在 Bedrock 格式中不会被导出
- 导出的 1.14 模组实体模型的父类不正确
- Box UV 在 OptiFine Part 格式中不可用
- Timeline 框选无法流畅地滚动时间轴
- 修复了 dev-plugin 文件夹路径的问题
- 创建模板不会将 UV 镜像保存到撤销点
- 粘贴元素不会更新元素旋转
- 粘贴 Locator 不会生成唯一名称
- [#452](https://github.com/JannisX11/blockbench/issues/452) 线条画笔越过 UV 区域
- [#459](https://github.com/JannisX11/blockbench/issues/459) 自动 UV 会重置 UV 镜像
- [#505](https://github.com/JannisX11/blockbench/issues/505) 放大时 UV 叠加层无法正确调整自身大小

<a name="downloads-3"></a>

##### 下载

- 下载页面

<a name="_322-a-bugfix-update"></a>

### 3.2.2 – 错误修复更新

2019 年 12 月 22 日

<a name="changes-3"></a>

##### 更改

- 改进了插件加载速度

<a name="bugfixes-4"></a>

##### 错误修复

- UV 编辑器有时使用错误的垂直吸附分辨率
- 面 UV 模板不会为小于 0.5 像素的面生成纹理
- 由于平面角度，显示 GUI 中无法使用旋转 gizmo
- 不可见立方体上的绘制网格问题
- 使用绘制工具时显示滑块消失
- Bedrock 旧版模型导出中 Z 轴反转
- 选择控件的快捷键无法正常工作
- 自定义强调文本颜色不生效
- [#445](https://github.com/JannisX11/blockbench/issues/445) OptiFine JPM——导入缺失的面时不是透明的
- [#446](https://github.com/JannisX11/blockbench/issues/446) OptiFine JEM——导出会弄乱 UV
- [#447](https://github.com/JannisX11/blockbench/issues/447) OptiFine JEM——部分 UV 导入错误
- [#493](https://github.com/JannisX11/blockbench/issues/493) 在多个父文件夹上时“居中枢轴”无法正常工作
- [#497](https://github.com/JannisX11/blockbench/issues/497) 重置工具栏时隐藏的分隔符重新出现
- [#501](https://github.com/JannisX11/blockbench/issues/501) 打开 bbmodel 时纹理显示为未保存
- [#502](https://github.com/JannisX11/blockbench/issues/502) JEM 子模型平移的问题

<a name="downloads-4"></a>

##### 下载

- 下载页面

<a name="_321-the-countdown-update"></a>

### 3.2.1 – 倒计时更新

2019 年 12 月 17 日

<a name="changes-4"></a>

##### 更改

- 新增添加设置类别的方法
- 新增删除设置的方法
- 新增禁用悬停高亮的设置
- 延时摄影录制器现在从上一次延时摄影结束的地方继续编号

<a name="bugfixes-5"></a>

##### 错误修复

- 涉及立方体引用的显示设置槽位无法加载
- 关键帧点击区域大于关键帧本身
- 条形选择滚动不会触发更新方法
- 方块模型上的 UV 坐标导出不正确
- 立方体高亮在截图中可见
- [#500](https://github.com/JannisX11/blockbench/issues/500) Outliner 中的名称清理不是全局的

<a name="downloads-5"></a>

##### 下载

- 下载页面

<a name="_320-the-color-update"></a>

### 3.2.0 – 颜色更新

2019 年 12 月 15 日

<a name="changes-5"></a>

##### 更改

- 调色板
- 自定义 CSS 编辑器
- 新的主题格式
- 新增延时摄影录制器
- UV 编辑器与预览的棋盘格背景
- Java 模型（.java）导入
- 新增立方体高亮
- 新增创建关键帧的操作
- 为动画新增指令通道
- 快捷键冲突现在会被高亮
- 取色器工具现在可以从背景图片取色
- 为 Outliner 和滑块文本输入新增 Tab 键切换功能
- 滑块输入现在支持数学表达式
- 改进了触屏设备上的用户体验
- 新增支持压力与倾斜感应的触控笔支持
- 为滑块等工具栏控件新增标签
- 如果模型是从项目加载的，Ctrl + S 现在可以保存项目文件
- 项目文件现在默认包含纹理
- Bedrock 实体模型现在会提示加载关联的纹理
- [#479](https://github.com/JannisX11/blockbench/issues/479) 列表选择器支持滚动
- [#413](https://github.com/JannisX11/blockbench/issues/413) 移除空白面的反馈
- [#438](https://github.com/JannisX11/blockbench/issues/438) 双击文件夹图标可打开和关闭
- [#471](https://github.com/JannisX11/blockbench/issues/471) 自由模型支持骨骼
- [#475](https://github.com/JannisX11/blockbench/issues/475) 如果线条穿过 2 个立方体则不要运行线条画笔
- [#488](https://github.com/JannisX11/blockbench/issues/488) 将动画文件拖入 Blockbench
- 提高了面板的拖拽阈值
- 新增停用格式大小限制的设置
- 支持 1.14 模组实体格式
- 为对话框表单 API 新增文件输入
- 为自定义设置新增 API
- 更新至 Electron 6.1.4
- [#467](https://github.com/JannisX11/blockbench/issues/467) 将 Jimp.js 更新至 0.8.5
- [#468](https://github.com/JannisX11/blockbench/issues/468) 将 Sortable js 更新至 1.10.1
- [#469](https://github.com/JannisX11/blockbench/issues/469) 更新至 Jquery 3.4.1

<a name="bugfixes-6"></a>

##### 错误修复

- UV 反向选择忽略 UV 编辑器偏移
- [#407](https://github.com/JannisX11/blockbench/issues/407) 旋转后的立方体/分组上的顶点吸附损坏
- [#431](https://github.com/JannisX11/blockbench/issues/431) 布局设置中“按钮”颜色选择标签页位置不正确
- [#451](https://github.com/JannisX11/blockbench/issues/451) 绘制模式下复制不生效
- [#453](https://github.com/JannisX11/blockbench/issues/453) 当纹理已存在时添加模型仍会再次导入同一纹理
- [#455](https://github.com/JannisX11/blockbench/issues/455) 使用方向键时旋转后的元素无法相对于分组移动
- [#458](https://github.com/JannisX11/blockbench/issues/458) 玩家显示面互换（轻微）
- [#463](https://github.com/JannisX11/blockbench/issues/463) 模型中未使用时粒子不会被导出（轻微，但有点烦人）
- [#470](https://github.com/JannisX11/blockbench/issues/470) 在 Bedrock 模式下 Shift 点击对象无法打开文件夹路径
- [#472](https://github.com/JannisX11/blockbench/issues/472) 使用方向键时更平滑的吸附
- [#474](https://github.com/JannisX11/blockbench/issues/474) 在线框模式下复制立方体会使其不可见
- [#437](https://github.com/JannisX11/blockbench/issues/437) 使用逐面 UV 时非正方形纹理支持不正确
- [#473](https://github.com/JannisX11/blockbench/issues/473) 平面大小调整不正确
- [#478](https://github.com/JannisX11/blockbench/issues/478) 北向箭头颜色随网格颜色改变
- [#484](https://github.com/JannisX11/blockbench/issues/484) UV 背景颜色有时不正确
- [#486](https://github.com/JannisX11/blockbench/issues/486) 重新加载时 Optifine Part 被删除的面会重新创建
- [#487](https://github.com/JannisX11/blockbench/issues/487) 在自由模型上添加 .json 会将项目转换为 Java/方块模型
- [#489](https://github.com/JannisX11/blockbench/issues/489) 相机在“四视图”中锁定
- 备份未被压缩
- 骨骼 Z 轴反转
- 事件 'process_chat_message' 未使用正确的聊天消息实例
- 缩放会错误地缩放仅使用整数立方体尺寸的格式。

<a name="downloads-6"></a>

##### 下载

- 下载页面

<a name="_311-a-bugfix-update"></a>

### 3.1.1 – 错误修复更新

2019 年 9 月 5 日

<a name="changes-6"></a>

##### 更改

- 现在可以一次复制和粘贴多个骨骼的关键帧
- [#443](https://github.com/JannisX11/blockbench/issues/443) GIF 录制器现在会隐藏网格和 gizmo
- 新增关于仅将 Java 实体模型保存为类文件的警告消息
- 创建新分组现在会将它们添加到单个选中元素的旁边，而不是包围它们
- 更新至 Electron 6.0.7

<a name="bugfixes-7"></a>

##### 错误修复

- 无法删除动画更新变量
- 动画中的粒子和声音无法导入
- Alt 键切出窗口后 Alt 工具仍保持选中
- Locator 无法使用滑块移动
- Locator 显示在世界空间中
- Locator 可在动画模式下被选中
- 无法在非正方形纹理的 Box UV 模型中正确拖动 UV 选区
- [#404](https://github.com/JannisX11/blockbench/issues/404) 之前版本的动画被删除
- [#406](https://github.com/JannisX11/blockbench/issues/406) 膨胀工具损坏
- [#407](https://github.com/JannisX11/blockbench/issues/407) 旋转后的立方体/分组上的顶点吸附损坏
- [#416](https://github.com/JannisX11/blockbench/issues/416) 全屏图标和旋转信息堆叠在 UV 编辑器上
- [#420](https://github.com/JannisX11/blockbench/issues/420) 可以在缺失纹理上进行绘制
- [#423](https://github.com/JannisX11/blockbench/issues/423) Blockbench 项目模型不保存项目纹理分辨率
- [#424](https://github.com/JannisX11/blockbench/issues/424) 包含旋转立方体的分组上移动轴被旋转
- [#426](https://github.com/JannisX11/blockbench/issues/426) 自动 UV 对大于 16 个单位的元素无效
- [#427](https://github.com/JannisX11/blockbench/issues/427) UV 信息文本未锁定在相机视图
- [#428](https://github.com/JannisX11/blockbench/issues/428) Windows 任务栏最近列表中包含纹理
- [#430](https://github.com/JannisX11/blockbench/issues/430) 悬停最后一个快捷键设置时屏幕抖动
- [#432](https://github.com/JannisX11/blockbench/issues/432) 显示皮肤上的取消按钮会重置皮肤
- [#440](https://github.com/JannisX11/blockbench/issues/440) 有效的 OptiFine JPM 上 UV 错误
- [#441](https://github.com/JannisX11/blockbench/issues/441) 切换线框会显示被隐藏的内容
- [#442](https://github.com/JannisX11/blockbench/issues/442) 弹出式顶栏位于主顶栏之上时无法工作
- [#444](https://github.com/JannisX11/blockbench/issues/444) 打开 .bbmodel 文件后透视视图出现轻微偏移

<a name="downloads-7"></a>

##### 下载

- 下载页面

<a name="_310-the-timeline-update"></a>

### 3.1.0 – 时间轴更新

2019 年 8 月 17 日

<a name="changes-7"></a>

##### 更改

- Timeline 现在一次支持多个骨骼
- 新增矩形关键帧选择器
- 新增声音和粒子关键帧
- 新增改进的 JPM 导入器/导出器
- 按住 Control 点击调色板现在会移除颜色
- 新增最大最近项目数设置
- 操作控制现在显示快捷键
- 双击数值滑块现在将其重置为 0
- [#398](https://github.com/JannisX11/blockbench/issues/398) 按纹理选择模型
- 新增反转关键帧顺序的功能
- 翻转现在可用于关键帧
- 使四视图和侧视图在动画模式下可访问
- 绘制模式不再重置动画姿态
- 样式菜单现在使用内置取色器
- 设计改进
- 新字体，现在在所有设备上保持一致
- Bedrock 旧版格式现在有独立的图标
- 插件现在支持所有图标类型
- 枢轴工具 gizmo 现在有一个中心部件，以区别于普通 gizmo

<a name="bugfixes-8"></a>

##### 错误修复

- 应用更新后有时不会重新启动
- 保存按钮不会询问是否保存新动画
- 实体模型中顶点吸附计算偏移不正确
- 膨胀滑块忽略大小限制
- 正交侧视图网格在截图中可见
- 在绘制模式下 Shift 点击会选中骨骼
- 不可见立方体的位置并不总是被正确计算
- 正交四视图 Viewport（视口）相机角度偏移
- [#389](https://github.com/JannisX11/blockbench/issues/389) 在绘制模式下使用 SHIFT 键画直线会选中立方体
- [#390](https://github.com/JannisX11/blockbench/issues/390) 自动 UV 网格无法检测 48x
- [#392](https://github.com/JannisX11/blockbench/issues/392) 取消保存时 Blockbench 会将其保存为 undefined.json
- [#393](https://github.com/JannisX11/blockbench/issues/393) 修改布局会导致应用崩溃
- [#395](https://github.com/JannisX11/blockbench/issues/395) 移除空白面无效
- [#396](https://github.com/JannisX11/blockbench/issues/396) Mac 上的多选使用 Ctrl 而不是 Command
- [#397](https://github.com/JannisX11/blockbench/issues/397) 靠近面侧点击时线条画笔有时无法正确工作

<a name="downloads-8"></a>

##### 下载

- 下载页面

<a name="_306-a-bugfix-update"></a>

### 3.0.6 – 错误修复更新

2019 年 8 月 1 日

<a name="changes-8"></a>

##### 更改

- 为因网络连接不稳定而失败的自动更新新增帮助消息

<a name="bugfixes-9"></a>

##### 错误修复

- 无法打开 Bedrock 旧版模型

<a name="downloads-9"></a>

##### 下载

- 下载页面

<a name="_305-the-resolution-update"></a>

### 3.0.5 – 分辨率更新

2019 年 8 月 1 日

<a name="changes-9"></a>

##### 更改

- 恢复了更改分辨率对话框
- 项目纹理大小现在会影响自动 UV 映射
- 新增 128x 和 256x UV 网格选项
- 枢轴工具现在可在动画模式下工作
- 新增复制动画的操作
- 新增切换绘制网格的操作
- Bedrock 模型现在再次以双面渲染
- 方块模型现在即使没有旋转也会保存原点
- Shift + 左键点击现在选中整个骨骼

<a name="bugfixes-10"></a>

##### 错误修复

- Bedrock 模型上逐面 UV 映射的问题
- [#385](https://github.com/JannisX11/blockbench/issues/385) Bedrock 1.12.0 格式中旋转后的立方体在游戏中 Z 旋转相反
- 膨胀不计入画布限制
- 顶点吸附和枢轴工具忽略画布限制
- 撤销关键帧更改可能产生幽灵关键帧
- UV 旋转选项在 Bedrock 模型上可见
- 变换 gizmo 方向的问题

<a name="downloads-10"></a>

##### 下载

- 下载页面

<a name="_304-a-bugfix-update"></a>

### 3.0.4 – 错误修复更新

2019 年 7 月 26 日

<a name="changes-10"></a>

##### 更改

- Locator 现在可在 Bedrock 旧版模型中工作
- 创建新模型现在会打开项目对话框

<a name="bugfixes-11"></a>

##### 错误修复

- 选中空骨骼时模组 Java 模式下 UV 编辑器可见
- 新纹理的默认文件夹是“blocks”而不是“block”
- 在变换 gizmo 上悬停时删除元素会破坏画布交互
- 原点和顶点 gizmo 并非总是随视图缩放
- 如果尺寸小于间隔，立方体无法调整到 0
- 由于字符串化的数据结构，创建元素会在会话中引起问题
- Box UV 开关在本应禁用的模式下未被隐藏
- .java 模型的导出路径未被记住
- 膨胀滑块在尺寸工具栏中未按正确顺序出现
- UV 菜单中的自动尺寸不遵循旋转
- 重置 UV 面不会完全更新预览
- 使用多重分配纹理生成模板时无法正确配置 UV 镜像
- 修复了问题模板中的拼写错误
- [#374](https://github.com/JannisX11/blockbench/issues/374) 其他模式下网格过高
- [#382](https://github.com/JannisX11/blockbench/issues/382) 将模组实体导出为 .java 时 RendererModels 未按正确顺序初始化

<a name="downloads-11"></a>

##### 下载

- 下载页面

<a name="_303-a-bugfix-update"></a>

### 3.0.3 – 错误修复更新

2019 年 7 月 21 日

<a name="changes-11"></a>

##### 更改

- 空格键现在在备选工具之间切换

<a name="bugfixes-12"></a>

##### 错误修复

- 重复的更新通知
- Bedrock 模型立方体名称不受模型格式支持
- 覆盖不保存动画
- 移除骨骼后动画出现问题
- 粘贴分组无法正确设置骨骼结构
- 动画模式会覆盖自定义粒子和声音
- 膨胀滑块默认不存在
- [#370](https://github.com/JannisX11/blockbench/issues/370) Blockbench 已打开时无法打开模型
- [#379](https://github.com/JannisX11/blockbench/issues/379) 导出 Bedrock 实体
- [#378](https://github.com/JannisX11/blockbench/issues/378) 在 Linux 上不会自动添加文件扩展名

<a name="downloads-12"></a>

##### 下载

- 下载页面

<a name="_302-a-bugfix-update"></a>

### 3.0.2 – 错误修复更新

2019 年 7 月 19 日

<a name="changes-12"></a>

##### 更改

- 为桌面设备新增元素面板
- 为编辑菜单新增“添加 Locator”按钮
- 将保存快捷键恢复为旧默认值
- 将“自由”模型格式移到列表底部，以帮助不阅读说明的人

<a name="bugfixes-13"></a>

##### 错误修复

- 缩放对话框中的输入未对齐
- 移动应用上的对话框出现位置偏移
- Bedrock 模型中的立方体名称未被导入
- 剪贴板对分组无效
- 通过 X 按钮移除元素不会删除完整选区
- 区域选择工具选中不可见立方体
- 模板生成器多次分配位置
- 插件加载器无法正确加载新的本地插件
- 选择缩放溢出的按钮并不总是有效
- 使用侧边栏后移动应用上的主预览有时会消失
- [#372](https://github.com/JannisX11/blockbench/issues/372) 在其他模式下将相机原点移到中心
- [#342](https://github.com/JannisX11/blockbench/issues/342) 桌面应用版本上的下载归档快捷键。
- [#362](https://github.com/JannisX11/blockbench/issues/362) .OBJ 导出既不导出图片也不导出 .mtl 文件
- [#364](https://github.com/JannisX11/blockbench/issues/364) 放大时主题设置超出边框
- [#368](https://github.com/JannisX11/blockbench/issues/368) 覆盖模型和设置使用相同的默认快捷键（CTRL/CMD+E）

<a name="downloads-13"></a>

##### 下载

- 下载页面

<a name="_301-a-bugfix-update"></a>

### 3.0.1 – 错误修复更新

2019 年 7 月 17 日

<a name="bugfixes-14"></a>

##### 错误修复

- Mac 上窗口不显示
- 无法创建分组
- Windows 上快捷键被转换为 Mac 格式
- 无法在世界轴上移动旋转后的立方体
- 未旋转立方体上的原点偏移导致变换控制未居中

<a name="downloads-14"></a>

##### 下载

- 下载页面

<a name="_3.0"></a>

## 3.0.0 – 格式更新

2019 年 7 月 17 日

<a name="changes-13"></a>

##### 更改

- 新增启动界面
- 新增格式系统。每种格式都针对特定输出量身定制。
- 新增 1.12 Bedrock 模型格式，支持逐立方体旋转
- 为 Bedrock 和 OptiFine 实体模型新增逐面 UV
- 新增 Locator
- 新的无边框设计
- 为移动设备新增自定义 UI 布局
- 现在可以同时显示多个动画
- 为显示模式新增弩
- 为设置和快捷键菜单新增搜索栏
- 新增开启 UV 映射的按钮
- 新增模型统计窗口（只需点击元素计数器）
- 侧视图现在显示网格
- 新增线条画笔：按住 Shift 画线
- 新增线框启用/禁用消息
- 新增对额外鼠标按键的支持
- 新增桌面通知
- 使时间轴更灵敏
- [#300](https://github.com/JannisX11/blockbench/issues/300) 聊天中的可点击链接
- [#314](https://github.com/JannisX11/blockbench/issues/314) 移除所有空白纹理面的操作
- [#313](https://github.com/JannisX11/blockbench/issues/313) 交换 UV 缩放按钮
- [#305](https://github.com/JannisX11/blockbench/issues/305) 将编辑会话用户名保存到本地存储
- [#336](https://github.com/JannisX11/blockbench/issues/336) 压缩纹理而不为共置的 UV 创建重复纹理
- [#339](https://github.com/JannisX11/blockbench/issues/339) 绘制网格
- [#354](https://github.com/JannisX11/blockbench/issues/354) 最小噪点不透明度滑块
- [#358](https://github.com/JannisX11/blockbench/issues/358) 允许一次添加多个模型

<a name="internal-changes"></a>

##### 内部更改

- 更新至 Electron 5.0.6
- 更新至 ThreeJS 105
- 更新至 VueJS 2.6.10
- 更新至 Fontawesome 5.8
- 切换至 MolangJS
- 在 Outliner 中新增对其他元素类型的支持
- 模型格式的模块化功能系统
- 改进了插件 API
- 插件描述、对话框等支持 Markdown
- 项目文件和备份现在使用 lzutf8.js 压缩

<a name="bugfixes-15"></a>

##### 错误修复

- 翻转骨骼会创建损坏的撤销点
- 从硬盘删除纹理会卸载该纹理
- 动画模式下旋转 gizmo 限制在 360° 范围内
- MacOS 上 CMD 键不能用于快捷键
- 重置关键帧不会更新 MoLang 文本框
- [#356](https://github.com/JannisX11/blockbench/issues/356) 相对自动 UV 缩写弄乱搜索功能
- [#309](https://github.com/JannisX11/blockbench/issues/309) 放大时无法将 UV 区域拖出 UV 框
- [#349](https://github.com/JannisX11/blockbench/issues/349) 未缩放的 UV 可以被拖动
- [#302](https://github.com/JannisX11/blockbench/issues/302) 拉伸图片上没有退出/取消按钮
- [#304](https://github.com/JannisX11/blockbench/issues/304) 拉伸图片对话框使用旧式下拉菜单
- [#303](https://github.com/JannisX11/blockbench/issues/303) Web 应用上拉伸后的图片无法找到图片路径
- [#325](https://github.com/JannisX11/blockbench/issues/325) 实体 .bbmodel 通过快速保存被保存为 Bedrock 实体模型
- [#317](https://github.com/JannisX11/blockbench/issues/317) 粘贴动画关键帧值后撤销无效
- [#340](https://github.com/JannisX11/blockbench/issues/340) 无法使用 F2 重命名动画、立方体或分组
- [#337](https://github.com/JannisX11/blockbench/issues/337) 在其他程序中编辑纹理后绘制会撤销在该程序中所做的编辑
- [#348](https://github.com/JannisX11/blockbench/issues/348) 网格分辨率影响绘制工具设置
- [#342](https://github.com/JannisX11/blockbench/issues/342) 桌面应用版本上的下载归档快捷键
- [#310](https://github.com/JannisX11/blockbench/issues/310) 双击可见性按钮会激活重命名
- [#320](https://github.com/JannisX11/blockbench/issues/320) Blockbench 的 MoLang 解析器区分大小写
- [#327](https://github.com/JannisX11/blockbench/issues/327) 在 Sketchfab 上传描述上按回车会提交模型而不是换行
- [#332](https://github.com/JannisX11/blockbench/issues/332) 导入包含动画的纹理时播放动画按钮不会出现

<a name="downloads-15"></a>

##### 下载

- 下载页面

<a name="_267-a-bugfix-update"></a>

### 2.6.7 – 错误修复更新

2019 年 6 月 29 日

<a name="bugfixes-16"></a>

##### 错误修复

- [#301](https://github.com/JannisX11/blockbench/issues/301) 逆时针旋转会错误地旋转 UV
- [#311](https://github.com/JannisX11/blockbench/issues/311) 立方体旋转时 UV 旋转/镜像不正确
- [#321](https://github.com/JannisX11/blockbench/issues/321) 动画“覆盖”选项保存不正确
- [#322](https://github.com/JannisX11/blockbench/issues/322) 动画更新变量未被保存
- [#324](https://github.com/JannisX11/blockbench/issues/324) 保存时产生无效的 .bbmodel 文件
- [#328](https://github.com/JannisX11/blockbench/issues/328) 导出的动画损坏？
- [#333](https://github.com/JannisX11/blockbench/issues/333) 实体模式下缩放工具无法正确取消 UV
- [#334](https://github.com/JannisX11/blockbench/issues/334) 缩放关键帧只保存 x 值
- [#347](https://github.com/JannisX11/blockbench/issues/347) 实体模式下粘贴纹理无法撤销

<a name="downloads-16"></a>

##### 下载

- 下载页面

<a name="_266-the-chat-update-2"></a>

### 2.6.6 – 聊天更新（二）

2019 年 4 月 12 日

<a name="bugfixes-17"></a>

##### 错误修复

- 编辑会话同步只能单向进行
- [#299](https://github.com/JannisX11/blockbench/issues/299) Web 应用宿主关闭 Blockbench 时会话不会结束

<a name="downloads-17"></a>

##### 下载

- 下载页面

<a name="_2.6.5"></a>

### 2.6.5 – 聊天更新

2019 年 4 月 12 日

<a name="changes-14"></a>

##### 更改

- 新增聊天
- 按住 ALT 时操作控制现在显示快捷键
- 对会话的各种改进
- 改进了 Sketchfab 上传器
- 为文件菜单新增项目导出格式
- 为对话框文本新增 Markdown 链接支持
- 为对话框表单 API 新增选择类型

<a name="bugfixes-18"></a>

##### 错误修复

- 
  - 在会话中创建模板无法正确同步
  - 移动多个关键帧无法正常工作
  - [#293](https://github.com/JannisX11/blockbench/issues/293) 下载归档不保存纹理
  - [#291](https://github.com/JannisX11/blockbench/issues/291) 拖动 UV 时缩放会增大

用户

- [#290](https://github.com/JannisX11/blockbench/issues/290) 拉伸后的纹理不会应用到会话客户端，也不会更新
- [#289](https://github.com/JannisX11/blockbench/issues/289) 项目选项不会在会话中共享
- [#288](https://github.com/JannisX11/blockbench/issues/288) 立方体颜色或纹理的更改不会对其他用户更新
- [#286](https://github.com/JannisX11/blockbench/issues/286) 立方体和分组的重命名会被其他用户的操作打断
- [#282](https://github.com/JannisX11/blockbench/issues/282) 无法更改 UV 网格

<a name="downloads-18"></a>

##### 下载

- Windows 64 位安装程序
- Linux 安装程序
- Windows 32 位安装程序
- macOS 安装程序

<a name="_2.6"></a>

### 2.6.0 – 连接更新

2019 年 4 月 7 日

<a name="changes-15"></a>

##### 更改

- 编辑会话：与世界各地的用户协作
- 新增 Sketchfab 上传器
- 使 UV 编辑器可缩放并调整了设计
- 新增颜色选择器面板
- 为对话框 API 新增表单函数
- 通过点击 UV 编辑器新增反向选择
- 新增使用缩放界面时更改中心的选项
- 为滑块和下拉菜单定义快捷键的选项
- 缩放动画现在可在所有轴上单独工作
- 新增备份恢复对话框
- 新增重置所选关键帧数值的按钮
- GIF 录制器的旋转台选项
- 操作控制现在显示所选操作的描述
- 保存现在也尽可能保存动画
- 新增在 Outliner 中显示元素颜色的设置
- 纹理现在显示具体的错误消息
- [#267](https://github.com/JannisX11/blockbench/issues/267) 生成纹理到最接近的 2 的幂的选项
- 新语言：葡萄牙语

<a name="bugfixes-19"></a>

##### 错误修复

- 未选中内容时移动骨骼原点显示不正确的位置
- 动画的撤销不可靠
- Firefox 上滚动条使用默认操作系统设计
- 拉弓显示槽位使用错误位置
- [#245](https://github.com/JannisX11/blockbench/issues/245) 显示模式下负立方体显示不正确
- [#260](https://github.com/JannisX11/blockbench/issues/260) 绘制工具的面边框不准确
- [#261](https://github.com/JannisX11/blockbench/issues/261) 加载模型时纹理会重置为默认命名
- [#263](https://github.com/JannisX11/blockbench/issues/263) 撤销添加的模型后出现幽灵立方体
- [#268](https://github.com/JannisX11/blockbench/issues/268) 如果颜色不透明，模板生成器会生成黑色模板
- [#270](https://github.com/JannisX11/blockbench/issues/270) 选择分组后选中的立方体不会被取消选择
- [#273](https://github.com/JannisX11/blockbench/issues/273) 切换 UV 叠加层故障
- [#274](https://github.com/JannisX11/blockbench/issues/274) 应用到 UV 窗口工具栏时取色器出现在错误位置
- [#276](https://github.com/JannisX11/blockbench/issues/276) 使用缩放时调色板偏移
- [#277](https://github.com/JannisX11/blockbench/issues/277) 打开模型时绘制工具的撤销不会更新
- [#278](https://github.com/JannisX11/blockbench/issues/278) 删除按钮不会删除空文件夹
- [#281](https://github.com/JannisX11/blockbench/issues/281) 移动相机时进入显示模式模型消失

<a name="downloads-19"></a>

##### 下载

- Windows 64 位安装程序
- Linux 安装程序
- Windows 32 位安装程序
- macOS 安装程序

<a name="_251-the-texture-crisis-update"></a>

### 2.5.1 – 纹理危机更新

2019 年 3 月 11 日

<a name="bugfixes-20"></a>

##### 错误修复

- 导入方块模型不会导入纹理
- 纹理命名空间未加载到纹理菜单中
- [#261](https://github.com/JannisX11/blockbench/issues/261) 加载模型时纹理会重置为默认命名
- [#264](https://github.com/JannisX11/blockbench/issues/264) 纹理删除按钮未翻译

<a name="downloads-20"></a>

##### 下载

- Windows 64 位安装程序
- Linux 安装程序
- macOS 安装程序

<a name="_2.5"></a>

### 2.5.0 – 拖拽更新

2019 年 3 月 9 日

<a name="changes-16"></a>

##### 更改

- 新增枢轴工具
- 新增动画时间轴栏
- 新增动画播放速度滑块和前进/后退按钮
- 改进了 Outliner 中的拖放
- 新增纹理分辨率标签
- Blockbench 备份的新文件格式
- 为 Web 应用新增 zip 归档导出器
- OptiFile JEM 模型现在支持嵌套骨骼
- 为方块/物品模式新增膨胀
- 新增快捷键录制界面
- 允许在深度为 0 的立方体上绘制
- 改进了高 DPI 屏幕上的渲染
- 在 GUI 槽位显示模式下拍摄的截图现在会被裁剪为槽位大小

<a name="bugfixes-21"></a>

##### 错误修复

- 立方体模式下的填充工具与拖拽不兼容
- 复制粘贴已填充的分组无效
- UV 粘贴缺少撤销注册
- Box UV 叠加层在拖拽后消失
- [#259](https://github.com/JannisX11/blockbench/issues/259) 在变换指示器上绘制时绘制工具无法正确工作
- [#246](https://github.com/JannisX11/blockbench/issues/246) UV 窗口或全视图处于活动状态时撤销无效
- [#256](https://github.com/JannisX11/blockbench/issues/256) 翻转工具无法正确粘贴面
- [#257](https://github.com/JannisX11/blockbench/issues/257) 移除透明面需要 2 次撤销操作
- [#248](https://github.com/JannisX11/blockbench/issues/248) 全视图窗口中缺少 UV 复制粘贴文本
- [#251](https://github.com/JannisX11/blockbench/issues/251) 无法导出为 OBJ | 无法读取 undefined 的属性 'id'
- [#252](https://github.com/JannisX11/blockbench/issues/252) 动画纹理未在立方体上播放
- [#255](https://github.com/JannisX11/blockbench/issues/255) 拉伸后的纹理没有其纹理

<a name="downloads-21"></a>

##### 下载

- Windows 64 位安装程序
- Windows 32 位安装程序
- macOS 安装程序
- Linux 安装程序

<a name="_240-the-action-control-update"></a>

### 2.4.0 – 操作控制更新

2019 年 2 月 3 日

<a name="changes-17"></a>

##### 更改

- 按 F 打开操作控制：用于搜索和执行操作的新界面
- 为填充工具新增模式
- 在菜单中新增预览亮度选项
- 在实体模式的 UV 编辑器下方新增工具栏
- 一次显示所有 UV 模板叠加层的选项
- 压缩纹理模板的选项
- 缩放窗口中选中所有裁剪立方体的选项
- Blockbench 现在在重启后保持本地插件加载
- 新增将纹理应用到所有空白面的选项
- 在实体模式下拖动骨骼现在会移动骨骼原点

<a name="bugfixes-22"></a>

##### 错误修复

- Mac 上文本字段中的复制/粘贴无效
- 原点到几何体对多个元素无效
- 打开 Blockbench 的第二个实例会重置用户自定义
- [#239](https://github.com/JannisX11/blockbench/issues/239) 显示缩放重置按钮重置为 0 而不是 1
- [#241](https://github.com/JannisX11/blockbench/issues/241) 在动画模式下切换线框不会正确显示修改后的帧
- [#242](https://github.com/JannisX11/blockbench/issues/242) 使用 Tab 快捷键时四视图在动画模式下打开
- [#237](https://github.com/JannisX11/blockbench/issues/237) 显示缩放镜像在保存后反转
- [#226](https://github.com/JannisX11/blockbench/issues/2) 橡皮擦、填充和取色器工具在 UV 编辑器窗口上无效
- [#224](https://github.com/JannisX11/blockbench/issues/2) 预览皮肤躯干正面和背面显示为镜像
- [#240](https://github.com/JannisX11/blockbench/issues/2) 旋转工具在普通第一人称视图中无效
- [#238](https://github.com/JannisX11/blockbench/issues/2) 48x 纹理无法拖到角落
- [#236](https://github.com/JannisX11/blockbench/issues/2) 缩放时 UV 值不正确
- [#244](https://github.com/JannisX11/blockbench/issues/2) 填充工具无法正确填充亚像素区域
- [#225](https://github.com/JannisX11/blockbench/issues/2) 区域选择工具选中隐藏的立方体
- [#227](https://github.com/JannisX11/blockbench/issues/2) 无法导出为方块模型或保存
- [#222](https://github.com/JannisX11/blockbench/issues/2) 东侧相对自动 UV 上下颠倒
- [#230](https://github.com/JannisX11/blockbench/issues/2) 取色器不复制透明度值
- [#231](https://github.com/JannisX11/blockbench/issues/2) 图片编辑器错误
- [#243](https://github.com/JannisX11/blockbench/issues/2) 分组文件夹无法使用快捷键复制

<a name="downloads-22"></a>

##### 下载

- Windows 64 位安装程序
- Windows 32 位安装程序
- macOS 安装程序
- Linux 安装程序

<a name="_232-a-bugfix-update"></a>

### 2.3.2 – 错误修复更新

2019 年 1 月 9 日

<a name="changes-18"></a>

##### 更改

- 按 Escape 键取消使用变换 gizmo 所做的更改
- Blockbench 现在从 Github 插件仓库而不是其 Web 服务器获取插件
- 更新至 Electron 4.0.1

<a name="bugfixes-23"></a>

##### 错误修复

- 拖动时间轴标记仅在时间轴头部区域内有效
- 撤销关键帧编辑的问题
- MacOS 安装程序缺失
- [#217](https://github.com/JannisX11/blockbench/issues/217) 左手显示问题

<a name="downloads-23"></a>

##### 下载

- Windows 64 位安装程序
- Windows 32 位安装程序
- macOS 安装程序
- Linux 安装程序

<a name="_231-a-bugfix-update"></a>

### 2.3.1 – 错误修复更新

2018 年 12 月 29 日

<a name="changes-19"></a>

##### 更改

- Blockbench 现在会自动检测并设置 Bedrock 模型的格式版本
- 恢复滑块上的滚动
- 工具快捷键现在会切换模式以允许选择工具
- 库更新：(Electron: 2.0.0 > 4.0.0, VueJS: 2.5.16 > 2.5.21)
- Electron 更新带来的整体性能提升。建议使用安装程序更新到此版本。

<a name="bugfixes-24"></a>

##### 错误修复

- 启用受限旋转时旋转 gizmo 出现故障
- 旋转工具/滑块导致原点重复
- 变换 > 缩放… 不会改变骨骼原点
- 实体模式下模板生成器无效

<a name="downloads-24"></a>

##### 下载

- Windows 64 位安装程序
- Windows 32 位安装程序
- Linux 安装程序

<a name="_230-the-tool-update"></a>

### 2.3.0 – 工具更新

2018 年 12 月 27 日

<a name="changes-20"></a>

##### 更改

- 新增旋转工具
- 新增模式
- 变换 gizmo 现在可在显示和动画模式下工作
- 将画笔拆分为 4 个独立工具
- 使画笔速度提升约 24 倍
- 纹理模板生成器现在可以复制现有纹理
- 新增自动清除旧备份的功能（可在设置中更改）
- 为 GIF 录制新增进度条
- 为截图新增取消按钮
- 撤销现在可在显示模式下工作
- 骨骼现在自动防止重复名称
- 库更新：(Three.JS: r99)

<a name="bugfixes-25"></a>

##### 错误修复

- 使用变换 > 旋转后不可见立方体重新出现
- GIF 录制器在处理 GIF 时录制，而不是之前
- 一次笔画跨多张纹理绘制时撤销只保存一张纹理
- [#191](https://github.com/JannisX11/blockbench/issues/191) 某些视角下选区轮廓消失
- [#206](https://github.com/JannisX11/blockbench/issues/206) 网格小于 64 不可行
- [#208](https://github.com/JannisX11/blockbench/issues/208) 导出为 .java 实体模型的问题

<a name="downloads-25"></a>

##### 下载

- Windows 64 位安装程序
- Windows 32 位安装程序
- macOS 安装程序
- Linux 安装程序

<a name="_222-a-bugfix-update"></a>

### 2.2.2 – 错误修复更新

2018 年 12 月 16 日

<a name="changes-21"></a>

##### 更改

- 新增语言：瑞典语

<a name="bugfixes-26"></a>

##### 错误修复

- 方块模型导出器损坏
- 界面调整器被隐藏
- [#204](https://github.com/JannisX11/blockbench/issues/204) 复制立方体时透明面不会被复制

<a name="downloads-26"></a>

##### 下载

- Windows 64 位安装程序
- Windows 32 位安装程序
- macOS 安装程序
- Linux 安装程序

<a name="_221-a-bugfix-update"></a>

### 2.2.1 – 错误修复更新

2018 年 12 月 16 日

<a name="changes-22"></a>

##### 更改

- 新增 X 射线轮廓选项
- 性能改进和其他调整

<a name="bugfixes-27"></a>

##### 错误修复

- 使用变换 > 旋转后方块模型旋转无法正确导出
- 编辑动画会将模型标记为未保存
- 不应出现时出现“更新项目分辨率”消息
- 更改网格分辨率不会在视觉上更新网格
- [#197](https://github.com/JannisX11/blockbench/issues/197) 玩家模型的头部预览过低
- [#198](https://github.com/JannisX11/blockbench/issues/198) 拍摄模型截图时顶点吸附立方体不会被隐藏
- [#200](https://github.com/JannisX11/blockbench/issues/200) 显示模式下无法复制/粘贴

<a name="downloads-27"></a>

##### 下载

- Windows 64 位安装程序
- Windows 32 位安装程序
- macOS 安装程序
- Linux 安装程序

<a name="_220-the-gif-update"></a>

### 2.2.0 – GIF 更新

2018 年 12 月 2 日

<a name="changes-23"></a>

##### 更改

- 新增 GIF 录制器
- 新增 .java 类模型导出器
- 使关键帧吸附到其他关键帧
- 为显示模式新增镜像选项
- 更改背景位置的新菜单

<a name="bugfixes-28"></a>

##### 错误修复

- 原点指示器对空分组无效
- [#195](https://github.com/JannisX11/blockbench/issues/195) 绘制工具的取色器未从正确位置打开
- [#196](https://github.com/JannisX11/blockbench/issues/196) UV 编辑器工具栏菜单损坏
- [#77](https://github.com/JannisX11/blockbench/issues/77) 图片拉伸错误
- [#183](https://github.com/JannisX11/blockbench/issues/183) 在不同界面缩放设置下关键帧创建按钮显示错误
- [#181](https://github.com/JannisX11/blockbench/issues/181) 无法删除分组
- [#186](https://github.com/JannisX11/blockbench/issues/186) 预览皮肤叠加层过大
- [#138](https://github.com/JannisX11/blockbench/issues/138) 无法在某些面上使用画笔

<a name="downloads-28"></a>

##### 下载

- Windows 64 位安装程序
- Windows 32 位安装程序
- macOS 安装程序
- Linux 安装程序

<a name="_210-the-animation-update"></a>

### 2.1.0 – 动画更新

2018 年 11 月 11 日

<a name="changes-24"></a>

##### 更改


- 新增动画界面
- 玩家参考模型现在支持图层和纤细手臂
- 为骨骼新增材质选项
- 恢复切换相机角度的快捷键
- 新增语言：中文和波兰语
- 新增加载错误消息
- 可以 Alt+点击操作来更改其快捷键
- 改进性能

<a name="bugfixes-29"></a>

##### 错误修复

- 变换控制通常未定位在元素上
- 导出已保存的纹理会损坏文件
- 在取色器中按回车不会将当前纹理保存到调色板
- [#51](https://github.com/JannisX11/blockbench/issues/51) 内部立方体纹理无法在具有透明纹理的外部立方体内渲染
- [#126](https://github.com/JannisX11/blockbench/issues/126) 参考模型的 UV 错误
- [#157](https://github.com/JannisX11/blockbench/issues/157) 皮肤为纤细/Alex 时玩家皮肤损坏
- [#171](https://github.com/JannisX11/blockbench/issues/161) 四视图右上角面板重置
- [#167](https://github.com/JannisX11/blockbench/issues/176) 分组的可见性被保存
- #177 重新缩放选区未恢复（无法更改重新缩放轴）

<a name="downloads-29"></a>

##### 下载

- Windows 64 位安装程序
- Windows 32 位安装程序
- macOS 安装程序
- Linux 安装程序

<a name="_202-a-bugfix-update"></a>

### 2.0.2 – 错误修复更新

2018 年 10 月 23 日

<a name="changes-25"></a>

##### 更改


- 为实体模型新增骨骼父子关系支持
- 新增语言：法语和俄语
- 再次点击菜单栏文字时菜单栏菜单现在会关闭。
- 新增相对于观察者移动立方体的快捷键（在 2.0.0 中移除）

<a name="bugfixes-30"></a>

##### 错误修复

- 移动过快时画笔线条不连接
- 自动 UV 映射问题
- 较高分辨率下 UV 编辑器中的画笔偏移
- #161 即使处于默认值立方体名称也会导出
- #159 UV 大小滑块的问题
- #150 缺少“转换模型”翻译
- [#16](https://github.com/JannisX11/blockbench/issues/165)5 启动后更新纹理只能工作 10 次
- #144 无法导出为 Optifine JPM
- #155 粒子纹理在模型导入时导致错误
- #164 更改线框模式时不可见立方体不更新
- #151 实体模式下 UV 对话框滑块堆叠
- #167 缺失纹理导致模型损坏
- [#17](https://github.com/JannisX11/blockbench/issues/170)0 复杂旋转无法导入

<a name="downloads-30"></a>

##### 下载

- Windows 64 位安装程序
- Windows 32 位安装程序
- macOS 安装程序
- Linux 安装程序

<a name="_201-a-bugfix-update"></a>

### 2.0.1 – 错误修复更新

2018 年 10 月 18 日

<a name="changes-26"></a>

##### 更改


- 移除不受支持的移动标签页系统，改用桌面网站

<a name="bugfixes-31"></a>

##### 错误修复

- macOS 上的导入对话框对文件扩展名无效
- 无法导出实体模型
- 取色器不保存透明纹理
- 取色器不会更改模板颜色
- 缺少 UV 快捷键类别的翻译
- 显示动画纹理时出错
- #143 导入样式按钮无效（+导出）

<a name="downloads-31"></a>

##### 下载

- Windows 64 位安装程序
- Windows 32 位安装程序
- macOS 安装程序
- Linux 安装程序

<a name="_200-the-action-update"></a>

## 2.0.0 – 操作更新

2018 年 10 月 17 日

<a name="features"></a>

##### 新功能

- 语言选项（英语、荷兰语、德语、日语、西班牙语，更多即将推出）
- 四视图预览
- 可自定义的界面和工具栏
- 区域选择器
- 新的 Optifine 实体导出器
- 新的旋转系统，允许 OBJ 模型进行精细旋转
- 实体模式预览图标
- 取色器的调色板
- 自动备份
- 插件信息卡片
- 纹理命名空间支持
- 为纹理选择默认图片编辑器的选项
- 更改显示模式皮肤的选项

<a name="changes-27"></a>

##### 更改

- Optifine 模型导入支持
- 改进了自动 UV 系统
- TGA 导入支持
- 相对移动选项现在可在实体模式下使用
- 移除纹理的位图/链接系统，现在自动处理模式
- 一次更改所有已加载纹理位置的选项
- 为显示和实体模式启用双面渲染
- 改进了模板纹理生成器，现在也适用于方块模型
- 设置和快捷键现在按类别排序
- 新的更清晰的上下文菜单和工具提示设计
- 新增自定义图标

<a name="technical-changes"></a>

##### 技术更改

- 完全重写撤销系统
- 处理所有快捷键、工具栏和菜单的新“操作”系统
- 新的导入、导出和文件拖放 API。
- 库更新：(Electron: 1.8.4 > 2.0.0, Three.JS: 84 > 92, FileSaver: > 1.3.8)

<a name="bugfixes-32"></a>

##### 错误修复

- 实体模式下复制和粘贴 UV 面无法正常工作
- #141 在线框模式下切换可见性时立方体不可见
- #140 在线框模式下查看零尺寸立方体时出现错误
- #125 大型上下文菜单部分不可达
- [#11](https://github.com/JannisX11/blockbench/issues/118)8 骨骼旋转时移动/缩放无法正常工作
- #135 Web 应用文件与 PC 版本不兼容
- #124 应用到所有槽位并未应用到所有槽位
- #120 选中元素并执行操作时顶点吸附和线框模式抛出错误
- #121 Optifine 实体模型导出时没有旋转
- 导出实体模型不会更新状态栏
- 使用拖拽工具时立方体超过 3x3x3 限制。

<a name="downloads-32"></a>

##### 下载

- Windows 64 位安装程序
- Windows 32 位安装程序
- macOS 安装程序
- Linux 安装程序

<a name="_1.11.6"></a>

### 1.11.6 – 错误修复更新

2018 年 5 月 7 日

<a name="changes-28"></a>

##### 更改

- 新增新的 JSON 导出器
- 改进了 JSON 导入器

<a name="bugfixes-33"></a>

##### 错误修复

- 修复了不可见元素的更新问题
- 将实体模型转换为方块模型无效

<a name="downloads-33"></a>

##### 下载

- Windows 64 位安装程序
- Windows 32 位安装程序
- macOS 安装程序
- Linux 安装程序

<a name="_1.11.5"></a>

### 1.11.5 – 不只是错误修复的更新

2018 年 4 月 28 日

<a name="changes-29"></a>

##### 更改

- 如果实体模型的纹理缺失，Blockbench 现在使用默认路径中的纹理。
- 在实体模型导入列表中新增立方体计数
- 为没有定义 UV 坐标的模型启用自动 UV
- UV 平移现在影响所有元素以保持一致
- 调整大小工具现在相对于之前的大小进行缩放
- 为无效模型文件新增更多错误对话框

<a name="bugfixes-34"></a>

##### 错误修复

- 无法通过“添加 > 模型”合并方块模型
- 实体模式下的 UV 映射不会正确舍入数值
- UV 平移不会更新预览
- 打开纹理文件夹无效
- 实体模式下分辨率不默认为 64×64
- #113 OBJ 导出器无法正确导出透明面

<a name="downloads-34"></a>

##### 下载

- Windows 64 位安装程序
- Windows 32 位安装程序
- macOS 安装程序
- Linux 安装程序

<a name="_1.11.2"></a>

### 1.11.2 – 第二次 FPS 更新

2018 年 4 月 16 日

<a name="changes-30"></a>

##### 更改

- 改进性能
- 为显示编辑器新增拉伸弓参考（第一人称射击）
- 更改 3D 辅助线和 gizmo 颜色

<a name="bugfixes-35"></a>

##### 错误修复

- 实体模式下骨骼原点在 X 轴上翻转不正确
- 实体模式下底面的 UV 映射翻转
- 显示模式下盔甲架模型出现深度冲突（Z-Fighting）
- “应用到所有面”无法正确更新预览
- 在 UV 编辑器中手动输入数值不会更新预览

<a name="downloads-35"></a>

##### 下载

- Windows 64 位安装程序
- Windows 32 位安装程序
- macOS 安装程序
- Linux 安装程序

<a name="_1.11.1"></a>

### 1.11.1 – 错误修复更新

2018 年 4 月 5 日

<a name="changes-31"></a>

##### 更改

- 在 UV 编辑器中新增绘制
- 主对话框和单个 UV 对话框可分别设置尺寸。
- 点击预览后复制/粘贴现在处理面而不是立方体
- 为立方体的上下文菜单新增纹理选项

<a name="bugfixes-36"></a>

##### 错误修复

- Bedrock 模型中的镜像属性导出不正确
- 为 Bedrock 模型创建模板纹理无效
- 点击“全部”按钮时 UV 窗口缩小
- 第三人称手臂槽位使用错误的偏移
- 实体模式下的 UV 偏移数值在分辨率改变时不会适应

<a name="downloads-36"></a>

##### 下载

- Windows 64 位安装程序
- Windows 32 位安装程序
- macOS 安装程序
- Linux 安装程序

<a name="_1.11.0"></a>

### 1.11.0 – 画笔更新

2018 年 3 月 28 日

<a name="changes-32"></a>

##### 更改

- 使在 Blockbench 内编辑纹理成为可能！
- 新增画笔工具
- 新增带模板选项的空白纹理生成器
- 将 SirBenet 的顶点吸附移植到 Blockbench
- 新增“最近项目”菜单
- 使截图自动裁剪
- 新增截图整个程序的选项（仅桌面端）
- 在项目对话框中新增转换实体/方块模型的按钮
- 新增从包外加载纹理的警告消息
- #101 为实体模型新增膨胀属性
- 改进复制/粘贴
- 为实体模型新增“镜像”选项
- #105 在 `Available` 标签页中隐藏已安装的插件

<a name="bugfixes-37"></a>

##### 错误修复

- #71 即使禁用了非限制模式，元素仍位于 3×3 框之外
- #72 部分工具提示与屏幕分辨率不对齐
- #102 加载时 Blockbench 忽略可见性选项
- #106 智能手机上拖动/缩放不会取消移动视点
- #107 骨骼内的分组在实体模式下不导出
- #108 Linux 插件无法安装
- #110 重新加载插件的快捷键无效
- 实体模式下骨骼被镜像
- 实体模式下 UV 对话框无法拖动
- Outliner 中的元素无法通过名称拖动
- 在旋转后的骨骼中拖动元素有时会反转方向
- 拖动元素时无法滚动 Outliner

<a name="api-changes"></a>

##### API 更改

- 新增编辑纹理的函数 (Painter.edit())
- 新增“JIMP”，一个编辑图片的库
- 为自定义工具新增插件 API
- 为插件新增最低兼容 Blockbench 版本属性
- 插件现在保存在用户数据文件夹中。(Windows: appdata/roaming/blockbench/plugins)
- “selected”数组现在存储立方体而不是索引
- 实体模式的纹理映射现在存储在 cube.uv_offset 中
- 新增 Canvas.raycast() 函数，返回用户悬停在预览中的内容信息

<a name="downloads-37"></a>

##### 下载

- Windows 64 位安装程序
- Windows 32 位安装程序
- Linux 安装程序

<a name="_1.10.3"></a>

### 1.10.3 – 错误修复更新

<a name="changes-33"></a>

##### 更改

- 启动 Blockbench 时插件现在自动更新
- 将文本提示的按钮标签从“保存”改为“确认”

<a name="bugfixes-38"></a>

##### 错误修复

- #93 “原点到几何体”按钮未按预期工作
- #91 “受限画布”选项描述错误
- #90 更新日志内容在更新日志窗口中显示不全
- 环境光遮蔽会自动禁用
- 启动画面不可靠
- 从模型文件导入时分组的导出开关被禁用
- Blockbench 未从文件名中提取模型名称

<a name="downloads-38"></a>

##### 下载

- Windows 64 位安装程序
- Windows 32 位安装程序
- macOS 安装程序
- Linux 安装程序

<a name="_1.10.2"></a>

### 1.10.2 – 错误修复更新

<a name="changes-34"></a>

##### 更改

- 新增禁用 3×3 方块限制的选项

<a name="bugfixes-39"></a>

##### 错误修复

- #89 使用特定显示设置时保存无效
- 实体模式下显示标签页仍可访问
- macOS 上自动更新器无效

<a name="downloads-39"></a>

##### 下载

- Windows 64 位安装程序
- Windows 32 位安装程序
- macOS 安装程序
- Linux 安装程序

<a name="_1.10.1"></a>

### 1.10.1 – 错误修复更新

<a name="changes-35"></a>

##### 更改

- 在实体模式下，添加新立方体时现在会自动创建新骨骼

<a name="bugfixes-40"></a>

##### 错误修复

- Bedrock 导出器有时将纹理分辨率写为字符串
- 如果缩放未更改，Java 导出器会省略显示设置
- 移动骨骼原点不会更新其立方体
- 移动元素时不触发自动 UV
- 发生错误时 Blockbench 无法正确移除插件

<a name="downloads-40"></a>

##### 下载

- Windows 64 位安装程序
- Windows 32 位安装程序

<a name="_1.10.0"></a>

### 1.10.0 – Bedrock 更新

2017 年 11 月 7 日

<a name="changes-36"></a>

##### 更改

- Bedrock 实体的精确纹理预览
- 现在可以旋转骨骼
- mobs.json 无效时的模型备份功能
- 为 API 新增 messageBox
- 使“地面”显示槽位的动画更平滑
- 新增提示按钮，显示关于 Blockbench 的随机提示和技巧
- #74 新增重新加载测试插件的按钮

<a name="bugfixes-41"></a>

##### 错误修复

- 缩放 gizmo 不适应立方体的旋转
- 删除纹理总是删除第一张纹理
- 更改元素可见性有时不更新

<a name="downloads-41"></a>

##### 下载

- Windows 64 位安装程序

<a name="_1.9.1"></a>

### 1.9.1 – FPS 更新

<a name="changes-37"></a>

##### 更改

- 将 FPS 提升 200%
- 微调显示模式视图

<a name="bugfixes-42"></a>

##### 错误修复

- 导入缺失纹理的模型会创建无限循环
- 修复了对话框 API 中的多个小错误
- UV 对话框工具栏中的相对自动 UV 按钮无效
- 修复了切换侧边栏时旋转面板上的多个错误
- 程序启动时主题 CSS 不加载
- #70 轴旋转下拉菜单通过“文件”菜单渲染

<a name="downloads-42"></a>

##### 下载

- Windows 64 位安装程序
- Windows 32 位安装程序

<a name="_1.9"></a>

### 1.9 – UV 更新

2017 年 8 月 28 日

<a name="changes-38"></a>

##### 更改

- 新增新的 UV 映射窗口
- 新增动画纹理支持
- 在程序内截图
- 新增显示模式参考，如盔甲架、僵尸和不同的物品栏位置
- 新增启动画面
- 新增实体模式以禁用方块模型限制
- 使用旋转滑块旋转超过 45° 时现在使用计算后的旋转
- 新增交换移动和缩放工具的快捷键（空格键）
- 为上下文菜单新增子菜单
- 改进保存警告消息
- 使桌面应用中的文件对话框停靠到主窗口

<a name="bugfixes-43"></a>

##### 错误修复

- 将分组拖入自身会导致其消失
- 移动立方体时滑块不更新
- 撤销不保存自动 UV 属性
- #59

<a name="downloads-43"></a>

##### 下载

- Windows 64 位安装程序

<a name="_1.8.2"></a>

### 1.8.2 – 错误修复更新

<a name="changes-39"></a>

##### 更改

- 更改拖动纹理的图标
- 对话框无法移动到窗口框架之后

<a name="bugfixes-44"></a>

##### 错误修复

- .obj 导出无效
- 插件对话框不适应屏幕大小
- 插件有时无法正确加载
- #59 导出时禁用分组会出错

<a name="downloads-44"></a>

##### 下载

- Windows 64 位安装程序
- Windows 32 位安装程序
- macOS 安装程序

<a name="_1.8.1"></a>

### 1.8.1 – 错误修复更新

<a name="changes-40"></a>

##### 更改

- 为快捷键菜单新增大量重置按钮
- 为插件新增 onInstall 事件
- 将元素拖入 Outliner 时，如果它已经在根图层中，则将其移到底部
- #56 在“关于”标签页中新增指向错误跟踪器的链接

<a name="bugfixes-45"></a>

##### 错误修复

- 画布旋转快捷键默认无效
- 程序无法连接到 API 时插件菜单损坏
- #54 状态栏开关无效
- #57 镜像模式下 UV 工具菜单停留在左侧

<a name="downloads-45"></a>

##### 下载

- Windows 安装程序

<a name="_1.8"></a>

### 1.8 – 插件更新

2017 年 8 月 1 日

<a name="changes-41"></a>

##### 更改

- 新增插件库！你可以提交自己的插件
- 新增分组层级
- 新增上下文菜单
- 新图标
- 使对话框可拖动
- 新增导入和导出布局
- 为布局新增更多选项
- 新增点击画布背景时取消选择的选项
- 改进画布控制快捷键
- 为不受支持的浏览器新增警告消息
- 改进菜单栏
- 为 Bedrock 模型导入对话框新增搜索栏
- 为大写纹理名称新增警告消息
- 新增镜像布局的设置
- 改进移动布局
- #36 新增隐藏状态栏的菜单选项

<a name="bugfixes-46"></a>

##### 错误修复

- 在 Web 应用中更改纹理源也会更改之前的纹理
- #46 数值舍入

<a name="downloads-46"></a>

##### 下载

- Windows 安装程序

<a name="_1.7"></a>

### 1.7 – 彩虹更新

<a name="changes-42"></a>

##### 更改

- 彻底改进缩放控制
- 整理 UV 面板
- 新增着色
- 改进镜像 UV 映射支持
- 为编辑/显示模式新增标签页
- 调整“文件”菜单
- 将“编辑”菜单拆分为“编辑”和“变换”
- 新增“反选”菜单
- 未选中任何内容时隐藏未使用的控件
- 为画笔工具新增光标
- #3 为无纹理元素新增不同颜色
- #32 使用方向键移动元素现在适应相机位置
- #41 新增 3×3 轮廓框
- #36 新增隐藏状态栏的菜单选项

<a name="bugfixes-47"></a>

##### 错误修复

- 撤销/重做破坏分组链接
- 画笔在边界之外工作
- #45 编辑有时无法正确更新预览

<a name="downloads-47"></a>

##### 下载

- Windows 安装程序（不可用）
- Mac OS 应用

<a name="_1.6.5"></a>

### 1.6.5 – 错误修复更新

<a name="changes-43"></a>

##### 更改

- 调整控件
- 新增“移除旋转”按钮
- 新增重新加载更新的按钮
- #13 排序元素的按钮
- #30 自定义署名注释的能力
- #20 为各种 UV 按钮新增 Shift 键用法
- 优化处理大量元素时的性能

<a name="bugfixes-48"></a>

##### 错误修复

- Obj 导出崩溃
- 显示设置中玩家皮肤的 UV 映射不正确
- 对象宽度为 0 时缩放工具无效
- 侧视图中非活动轴可见
- 旋转、重新缩放的元素偏移略有偏差
- #40 Firefox 中滑块/输入行为不正确

<a name="downloads-48"></a>

##### 下载

- Windows 安装程序

<a name="_1.6"></a>

### 1.6 – 流程更新

<a name="changes-44"></a>

##### 更改

- 新增用于移动和缩放元素的 3 轴控制工具
- 新增可自定义背景
- 新增 Optifine .jpm 导出
- 将所有纹理设置合并到一个纹理菜单中
- 新增更新通知
- 新增在状态栏中广播每个操作的选项
- 将剔除面设置从开关改为下拉菜单
- 新增完整 3×3 网格
- 在快捷键菜单中新增分区
- 调整 UV 工具
- 新增抗锯齿
- 新增绕 Z 轴旋转的菜单项

<a name="bugfixes-49"></a>

##### 错误修复

- #29 显示缩放输入中奇怪的光标行为
- #34 点击外部链接时崩溃
- #35 状态栏间隙
- 滚动使用错误原点

<a name="downloads-49"></a>

##### 下载

- Windows 安装程序

<a name="_1.5"></a>

### 1.5 – 最后一次更新

<a name="changes-45"></a>

##### 更改

- 新增更新菜单
- 新增项目菜单
- 新增状态栏
- 新增线框模式
- 改进缩放选项

<a name="bugfixes-50"></a>

##### 错误修复

- #25 移除纹理后纹理仍保留在 UV 编辑器中
- #28 点击撤销或重做时 UV 窗口关闭
- #31 文本字段中的方向键移动元素
- 实体模型立方体原点加载不正确
- 实体模型 UV 使用 0-16 数值

<a name="downloads-50"></a>

##### 下载

- Windows 安装程序

<a name="_1.4.2"></a>

### 1.4.2 – 错误修复更新

<a name="bugfixes-51"></a>

##### 错误修复

- #16 高亮菜单没有布局选项
- #19 无法重命名分组
- #21 清除的侧面纹理不相同
- #22 拖动的模型不出现在 Windows 应用名称中
- #23 “从纹理拉伸”对话框不关闭

<a name="downloads-51"></a>

##### 下载

- Windows 安装程序

<a name="_1.4"></a>

### 1.4 – UI 更新

<a name="changes-46"></a>

##### 更改

- 新增自定义颜色菜单
- 调整了 UI 周围的许多小细节
- 美化设置菜单
- 处理大量元素时性能大幅提升
- 新增多级纹理文件夹支持
- 新增居中菜单
- 新增绕 X 轴旋转的滚动功能
- 新增实体模型导入
- 实体模型导出现在可以修改 mobs.json 文件
- 新增移动元素的快捷键
- 文件名显示在窗口标题中
- “打开方式… Blockbench”支持
- 导入和导出分组
- 新增隐藏网格的选项
- UV 编辑器现在改变颜色以在不同背景上更明显
- 为 .OBJ 导出新增纹理导出
- 重新排列导入和导出按钮
- 新增显示反馈的消息框
- 新增界面缩放菜单
- 更改 UV 编辑器中的面顺序
- 更改 UV 复制系统
- 新增立方体属性菜单
- 新增更多编辑和删除纹理的按钮

<a name="bugfixes-52"></a>

##### 错误修复

- 修复撤销系统并新增重做功能
- 修复：轴辅助线的颜色与 Minecraft 不匹配
- 修复屏幕边缘的滑块不准确
- 修复显示缩放输入不更新预览
- 修复：清除侧面不会更新 UV 编辑器中的纹理
- 修复纹理错误图标不更新
- 修复导入模型时可能出现的纹理 ID 重叠
- 修复从 JSON 文件导入时粒子纹理丢失

<a name="downloads-52"></a>

##### 下载

- Windows 安装程序

<a name="_1.3"></a>

### 1.3 – 纹理更新

<a name="changes-47"></a>

##### 更改

- 新增图片拉伸，将纹理转换为模型
- 新增选区创建器
- 新增大网格选项
- 新增缺失纹理图标
- 网格现在从设置中适应网格大小

<a name="bugfixes-53"></a>

##### 错误修复

- 修复神秘的 UV 旋转错误
- 调整并修复 Web 应用中的文件加载器
- 缺失纹理现在在桌面应用中也能按预期工作
- 修复更改分组原点时的数字重复

<a name="downloads-53"></a>

##### 下载

- Windows 安装程序
- Mac 安装程序

<a name="_1.2"></a>

### 1.2 – 第一次更新

<a name="changes-48"></a>

##### 更改

- Blockbench 及相关内容的官方 Discord：https://discord.gg/fZQbxbg
- 新增视图菜单和新的相机角度
- 为方块平移、缩放和原点新增箭头
- 使旋转滑块即时更新
- 更改缺失纹理的纹理，现在更有意义了！

<a name="bugfixes-54"></a>

##### 错误修复

- 修复实体模型导出中的空值错误
- 修复列表底部时立方体上下文菜单被隐藏
- 修复缩放对话框中的取消按钮
- 修复重新打开纹理时纹理缩略图不即时更新

<a name="downloads-54"></a>

##### 下载

- Windows 安装程序

<a name="_1.1.1"></a>

## 1.1.1 – 最初版本

2017 年 5 月 5 日

<a name="downloads-55"></a>

##### 下载

- Windows 安装程序
