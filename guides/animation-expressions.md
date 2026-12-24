# 动画表达式

> 非官方简体中文翻译｜[原文](https://blockbench.net/wiki/guides/animation-expressions/) · [返回目录](../README.md)
> 原文作者：[JannisX11](https://github.com/JannisX11)

<a name="overview"></a>

## 概述

Blockbench 在动画工作流程中的多个位置支持数学表达式。

表达式可用于各种任务，从使用数学表达式驱动数值以创建沿正弦曲线（sine curve）的动画，到动态响应的数值，再到通过变量修改模型的状态和变换。

表达式使用一种类似 C 的语法，该语法基于 Minecraft 动画所使用的 Molang 语言。

这意味着同一表达式既可以用于 Blockbench 内部各种用途的动画，也可以用于一般的 3D 导出，以及导出到 Minecraft Bedrock Edition。

<a name="syntax-summary"></a>

### 语法摘要

- 表达式支持类似 C 的语法。任何表达式都会返回一个数值。
- 某些语法需要布尔值，在这种情况下，0 值将被视为 false，任何其他值都将被视为 true。
- 所有三角函数都使用角度制（degrees）来描述角度。
- 表达式不区分大小写，换行符和大多数空白都会被忽略。

以下是几个简短示例中最重要的语法：

<a name="add-multiply-subtract-divide"></a>

#### 加、乘、减、除

```
5 * 7 + 49 / (4+3)
```

<a name="math-expressions"></a>

#### 数学表达式

```
Math.sin( time * 400 ) * 12
```

<a name="assigning-variables"></a>

#### 赋值变量

```
v.my_value = 20;
```

<a name="using-variables"></a>

#### 使用变量

```
20 * v.my_value
```

<a name="ternary-operators"></a>

#### 三元运算符

三元运算符由三个值组成，用问号和冒号分隔。

首先计算第一个值。如果它为 true 或具有某个值，则返回第二个值。否则，返回第三个值。

```
v.is_enabled ? 20 : 10
```

<a name="common-variables"></a>

#### 常用变量

这些变量是在动画中使用表达式时常用的变量。

| 变量 | 描述 | 是否在 Minecraft Bedrock 中支持 |
| --- | --- | --- |
| `time` | 返回动画内当前的秒数 | 否 |
| `q.anim_time` | 返回动画内当前的秒数 | 是 |
| `q.delta_time` | 返回自上一渲染帧以来的增量时间（delta time） | 是 |
| `Math.PI` | 圆周率 Pi 的值 | 是 |
| `q.distance_from_camera` | 相机与场景中心之间的距离 | 是 |

Blockbench 会为大多数语法提供自动补全选项。

可以在以下位置找到 Molang 语法的完整概述：[Molang 语法指南](https://learn.microsoft.com/en-us/minecraft/creator/documents/molang/syntax-guide)

本文还将解释 Blockbench 独有的其他功能和语法。

<a name="exporting-expressions"></a>

### 导出表达式

诸如 glTF 和 FBX 等常见的 [3D 导出格式](export-formats.md) 不支持动画中的表达式，它们仅限于关键帧。

因此，在导出到这些格式时，表达式会被烘焙（bake）成关键帧。这将表达式的用途限制在诸如由正弦曲线驱动的动画及类似方法上。诸如由变量驱动的模型状态这类用例，在这些格式中是无法实现的。

高级动画表达式最适合在 Blockbench 中直接预览动画，或将动画录制为 GIF 或视频时使用。

此外，导出到 Minecraft Bedrock Edition（以及通过 [GeckoLib](https://github.com/bernie-g/geckolib) 导出到 Java Edition）会完全支持表达式。

<a name="how-to-use-expressions"></a>

## 如何使用表达式

表达式可以用在动画内的多个位置。如果一个用于数值的字段允许你输入非数值的表达式，这通常表明该字段支持表达式。

表达式输入字段会用不同颜色高亮显示语法，并提供自动补全。

<a name="keyframes"></a>

### 关键帧

关键帧的值既可以是数值，也可以是表达式。如果只有一个关键帧，则整个通道（channel）将根据该关键帧的表达式进行动画化。

否则，表达式将在时间轴的当前时间点被求值，然后像线性数值关键帧一样在其间进行插值。

关键帧表达式通常不适用于带有平滑（smooth）或贝塞尔（bézier）插值的关键帧。

要向关键帧中输入表达式，请创建或选择一个关键帧。然后在关键帧字段中相应轴的输入框里写入你的表达式。

![关键帧表达式](../assets/images/wiki/guides/animation-expressions/keyframe-expression.png)

<a name="anim-time-update"></a>

### Anim Time Update（动画时间更新）

右键单击一个动画，然后点击 **Properties...**（属性），你会看到一个包含动画属性的对话框。其中一些属性支持表达式。

Anim Time Update 是一个控制动画推进速度的表达式。该表达式会在每次渲染动画帧时被求值。

默认情况下，如果该字段为空，表达式将如下所示：

```
query.anim_time + query.delta_time
```

`query.anim_time` 指的是动画中的当前时间。`query.delta_time` 是自上一帧渲染以来实际经过的时间。此表达式确保动画每次渲染时都精确地推进与实际经过时间相同的量，从而保证即使某些帧渲染耗时更长，播放速度也能保持一致。

修改它的一种简单方法是输入 `query.anim_time + query.delta_time * 2`。这会使增量时间翻倍，从而使动画以两倍速度播放。

或者输入 `query.anim_time + query.delta_time * (1 + 0.6 * math.sin(query.anim_time * 500))` 来调制播放速度。

<a name="blend-weight"></a>

### Blend Weight（混合权重）

在同一个对话框中，你可以为混合权重（blend weight）输入一个表达式。混合权重允许你将整个动画的幅度乘以一个系数。输入 `0.5` 会让动画只以一半的幅度播放，输入 `2` 则会让效果翻倍。

和往常一样，也支持复杂的表达式来实现特定效果。

<a name="placeholders"></a>

### 占位符

**Variable Placeholders**（变量占位符）面板允许你运行任意表达式，而这些表达式不会直接影响动画。这对于为变量定义数值特别有用，使你能预览模型在特定状态下的样子。

你可以像这样简单地定义变量：

```
variable.foo = 25;
v.bar = 5 + 5;
```

此外，你还可以使用 UI 输入，如下一节所述。

<a name="placeholder-ui-inputs"></a>

### 占位符 UI 输入

你可以使用特殊语法来添加 UI 输入，从而提供一种更简便的方式来更改数值：

```
v.enabled = toggle('Enabled')
```

![定义 UI 输入](../assets/images/wiki/guides/animation-expressions/variable-ui-inputs.png)

以下类型的输入是可用的：

<a name="togglename"></a>

#### toggle(name)

添加一个复选框。启用时返回 `1`，禁用时返回 `0`。

- Name：元素的显示名称，应使用单引号（'）书写。

<a name="slidername-step-min-max"></a>

#### slider(name, step, min, max)

添加一个数字滑块输入，用户可以滑动滑块或直接输入数字。

- Name：元素的显示名称，应使用单引号（'）书写。
- Step：设置使用滑块时数值递增的步长。可选，默认为 1。
- Min：设置最小值。可选。
- Max：设置最大值。可选。

<a name="impulsename-duration"></a>

#### impulse(name, duration)

添加一个按钮。按下后，它会在短时间内返回 1，然后再次返回 0。

- Name：元素的显示名称，应使用单引号（'）书写。
- Duration：设置脉冲持续的秒数。可选，默认为 0.1。

<a name="use-cases"></a>

## 用例

<a name="animating-with-sine-curves"></a>

### 使用正弦曲线制作动画

在创建动画时，正弦曲线有很多用例。正弦曲线可以产生平滑的往返运动。

根据频率和幅度的不同，它可用于各种场景，从呼吸效果，到行走循环（walk cycle）动画，再到像震动或颤抖这样的高频运动。

一个基本的正弦曲线如下所示：

```
20 + Math.sin(q.anim_time * 180) * 5
```

这里的 `20` 是添加曲线之前的基准值。`180` 是曲线的频率，在这种情况下，曲线每秒会完成 180 度，即半个周期。`5` 是曲线的幅度。

使用此表达式，数值将每两秒在 15 和 25 之间平滑摆动。

除了 Blockbench 预览之外，你还可以使用 Graph Editor（图表编辑器）来预览正弦曲线。可以通过单击时间轴左上角的 Toggle Graph Editor 按钮来打开 Graph Editor。

![Graph Editor 中的正弦曲线](../assets/images/wiki/guides/animation-expressions/sine-graph.png)

<a name="baking"></a>

### 烘焙

除了让导出器负责烘焙之外，你还可以在 Blockbench 中制作动画时，将表达式烘焙为静态关键帧。这里的烘焙只是指将单个数学表达式转换为大量具有静态数值的关键帧，这些数值代表该曲线。

要烘焙一组关键帧，请按照以下步骤操作：

1. 安装 Bakery 插件。
1. 确保你要烘焙的部分有起始关键帧和结束关键帧。对于简单曲线，只需复制起始关键帧并粘贴到末尾。
1. 选择你要烘焙的所有关键帧。
1. 在菜单栏中，点击 Animation > Bake Animations。
1. 调整参数
  - Rate（速率）：设置生成关键帧的间隔。设置为 1 时，每个吸附（snapping）间隔都会得到一个关键帧，但你可以增大该值以减少生成的关键帧数量，从而同时降低曲线的精度和生成的数据量。
  - Spherical Interpolation（球面插值）：在旋转关键帧之间启用四元数（quaternion）插值，确保旋转的线性插值（lerp）走最短路径。这通常不支持与表达式结合使用。

<a name="face-rig"></a>

### 面部绑定

你可以使用表达式和变量来设置复杂的绑定（rig），并根据变量切换部件。一个很好的例子是面部绑定（face rig），你可以拥有多种嘴型、不同的眼睛变体，并在它们之间切换以创造独特的面部表情。

以下是一个解释此方法的视频教程：[在 Blockbench 中进行面部绑定（使用变量）- YouTube](https://www.youtube.com/watch?v=MmMJuuX5Ago)

关于该视频的说明：`mouth` 父组上不需要关键帧。

<a name="model-setup"></a>

#### 模型设置

首先，选择你想要动画化的一个面部部位。以嘴为例。为所有与嘴相关的内容创建一个名为 `mouth` 的新组。在其中创建一个名为 `mouth_1` 的组，并在其中添加一个包含你第一个嘴型的立方体或网格（mesh）。在最简单的示例中，它可以是一个你在上面绘制嘴的空平面。但你也可以做更复杂的事情，使用多个元素。

现在，复制 `mouth_1` 以创建 `mouth_2`，它应该是不同的嘴型。根据需要创建任意多个嘴型。

![包含面部绑定的 Outliner](../assets/images/wiki/guides/animation-expressions/face-outliner.png)

<a name="animation-setup"></a>

#### 动画设置

现在，切换到 Animate 模式并创建一个动画。在 `mouth_1` 骨骼上创建一个缩放（scale）关键帧，使用以下表达式：

```
v.mouth_shape == 1
```

这将把变量 `mouth_shape` 与数字 1 进行比较。如果该变量确实为 1，它将返回 1，使骨骼保持原始缩放。否则，它将返回 0，从而将骨骼缩小并有效地将其隐藏。

对所有其他嘴型变体重复此步骤，使 `mouth_2` 仅在变量为 2 时显示，依此类推。

现在你可以添加一个滑块来手动控制嘴部。更多细节请参阅 [占位符](#placeholders) 部分。在这种情况下，我们将添加一个名为 “Mouth” 的滑块，它可以让我们以步长为 1、在 1 到 3 的范围内控制该变量的值：

```
v.mouth_shape = slider('Mouth', 1, 1, 3)
```

![面部绑定设置，包括缩放关键帧和变量占位符滑块](../assets/images/wiki/guides/animation-expressions/face-rig-expressions.png)

你可以对绑定中任意多的细节重复前面的步骤，包括眼睛、眉毛、鼻子等。

<a name="use-the-rig-in-animations"></a>

#### 在动画中使用绑定

最后一步是为该变量的值设置关键帧。你可以在同一个动画中完成这一步，也可以为此创建一个新动画，并让两者同时播放。

单击时间轴顶部的 “Animate Effects” 按钮以打开效果动画器（effects animator），然后在 “Instructions” 下创建一个关键帧。Instructions 关键帧允许我们在动画中的特定时间运行表达式。

在关键帧面板中，将 Script 字段设置为更改变量的脚本。你还可以使用多行，用分号分隔，一次设置多个变量：

```
v.mouth_shape = 2;
v.eye_right_shape = 1;
v.eye_left_shape = 8;
```

现在你可以在动画中的不同时间创建多个这样的 instruction 关键帧。这样，你就可以动画化在动画过程中不断变化的动态面部表情，例如让你的角色眨眼、说话或表达情绪。

<a name="speed-ramping"></a>

### 变速（Speed Ramping）

如上所述，动画播放速度可以通过表达式实时修改。这可以用来创建变速（speed ramping）效果。

请注意，即使经过烘焙，这一效果也不会转移到 glTF 等传统导出格式中。

在此示例中，假设我们有一个 4 秒长的时间轴。在 1 秒到 1.3 秒标记之间发生了动作，我们希望放慢动画，以慢动作播放这一部分。

首先，让我们编写一个可以检测该时间范围的表达式。我们将使用 `q.anim_time`，它是一个返回当前时间轴时间的表达式。

```
q.anim_time > 1 && q.anim_time < 1.3
```

现在，我们希望在该时间范围内返回 0.2，以将动画减速到 20% 的速度。其余时间，我们将返回 1，表示正常速度。

```
(q.anim_time > 1 && q.anim_time < 1.3) ? 0.2 : 1
```

我们将把它作为速度系数代入默认的 anim time update 变量中。请记住用括号包裹表达式以保持正确的运算顺序。最终得到如下结果：

```
q.anim_time + q.delta_time * ((q.anim_time > 1 && q.anim_time < 1.3) ? 0.2 : 1)
```

当你在动画属性中的 Anim Time Update 字段中输入此表达式时，你就会得到所需的变速效果。

<a name="expressions-in-numeric-inputs"></a>

## 数值输入中的表达式

除了动画之外，表达式还可以用于 Blockbench 内几乎所有的数值输入，在确认输入后它会立即被求值。

可以使用它的示例包括：

- 元素位置和旋转的数值滑块
- UV 位置滑块
- 用于设置纹理或 UV 尺寸的数值输入
- 任何对话框和设置中的数值输入
- 诸如画笔尺寸之类的滑块

这可用于一些有趣的用例，例如程序化地处理和修改元素的位置数值。

<a name="special-rules-for-number-sliders"></a>

### 数值滑块的特殊规则

滑块通常会同时控制多个元素，因此它们使用特殊规则来允许在每个元素上分别运行表达式：

- 以符号 +、* 或 / 开头表达式，将分别对每个元素当前的值进行加、乘或除运算。由于 - 已被保留用于输入负值，你可以改用 +- 来减去一个值。
- 在表达式中使用 val 将为每个元素返回该字段之前的值。
- 使用 n 将返回该元素在所有被处理元素列表中的索引。顺序可能是任意的，也可能取决于选择顺序。

当选择多个元素时，表达式会按每个元素分别求值。在顶点（vertex）选择模式下，位置输入按每个顶点求值。UV 输入按每个面求值。

<a name="use-cases-1"></a>

### 用例

实际的用例是无穷无尽的，这个数字太大，无法在一篇文章中全部涵盖。不过，这里有一些示例：

| 表达式 | 描述 |
| --- | --- |
| `16*4` | 返回 64 |
| `*2` | 将所有值翻倍 |
| `+-Math.PI` | 从所有值中减去 PI |
| `Math.random(0, 8)` | 将所有选中元素的位置值随机化为 0 到 8 之间的值 |
| `val < 0 ? 0 : val*2` | 将所有负值设为 0，将所有正值翻倍 |
