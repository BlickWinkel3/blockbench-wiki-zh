# 实体建模与动画

> 非官方简体中文翻译｜[原文](https://blockbench.net/wiki/guides/bedrock-modeling/) · [返回目录](../README.md)
> 原文作者：[JannisX11](https://github.com/JannisX11)

*本文是 Minecraft Creator Portal 的“Minecraft 实体入门”教程系列的一部分，也可以在 [Microsoft Docs](https://docs.microsoft.com/en-us/minecraft/creator/documents/entitymodelingandanimation) 上找到。*

在本指南中，我们将介绍为 Minecraft: Bedrock Edition 创建模型和创建动画的基础知识。作为示例，我们将为一个在 [Introduction to Add Entity](https://docs.microsoft.com/en-us/minecraft/creator/documents/IntroductionToAddEntity) 文章中开始制作的小机器人建模并制作动画。

在本教程中，你将学到以下内容：

- 如何使用 Blockbench 为实体创建模型。
- 如何将纹理和动画应用到模型上。

<a name="requirements"></a>

### 要求

建议在开始本教程之前完成以下内容。

- Introduction to Add Entity

<a name="model"></a>

## 模型

Minecraft 中的模型使用一种特定格式，通过 JSON 来定义形状。每个模型使用一种纹理，可以通过渲染控制器（render controller）来分配。

为了创建模型和纹理，我们将使用 [Blockbench](https://blockbench.net/)，这是一个能够为 Minecraft Bedrock Edition 创建模型的 3D 建模程序。

<a name="setting-up-the-model"></a>

### 设置模型

当你第一次打开 Blockbench 时，你会看到一个可用模型格式的列表。选择 **Bedrock Model**。你会看到一个关于项目基本设置的对话框。

![Blockbench 中 Bedrock Edition 模型的项目设置](../assets/en-us/minecraft/creator/documents/Media/EntityModeling/blockbenchnewproject.png)

重要的部分是 **Mob Geometry Name**。在这里，我们将为模型输入一个唯一的名称。最佳实践是使用 snake_case——即只使用小写字母、数字和下划线以及点号。不支持空格和其他特殊字符。对于我们的模型，我们只需输入 `robot`。

我们现在可以暂时将文件名字段留空，因为稍后导出模型时会再定义它。Box UV 设置和纹理大小也可以保留默认值，因为我们稍后会更改它们。确认按钮将保存这些设置。

<a name="bone-structure"></a>

### 骨骼结构

制作模型时首先要考虑的是骨骼（bone）结构。骨骼是模型中可以被动画化的部分，它们可以排列成任意深度的层级结构。每个骨骼本身是不可见的，但可以包含用于塑造模型形状的立方体（cube）。

![Blockbench 中的骨骼列表](../assets/en-us/minecraft/creator/documents/Media/EntityModeling/bonestructure.png)

一个良好的做法是为每个模型使用一个根骨骼（root bone），并将其他所有内容放入其中。这意味着你稍后能够一次性动画化整个模型，也能动画化它的特定部分。在 Blockbench 中创建一个新组（group）。“组”（Groups）和“骨骼”（Bones）在此上下文中本质上是一回事。

你可以右键单击该组或按 **F2** 来重命名它。骨骼的名称应为 `snake_case`（即只包含小写字母、数字和下划线）。每个骨骼名称必须是唯一的，以便将来在动画中引用。

在接下来的步骤中构建模型时，请确保结构设置正确。你可以拖动各组来更改顺序，或将它们拖放到其他组中。此截图显示了完成模型的正确骨骼结构。

<a name="shape"></a>

### 形状

现在你可以开始创建模型的形状了。创建新的立方体，并使用移动、缩放和旋转工具来调整它。一个更快添加立方体的技巧是：选中一个已定位的立方体，然后按 **Ctrl + D**（复制）来获得一个副本。

![Blockbench 中机器人的无纹理形状](../assets/en-us/minecraft/creator/documents/Media/EntityModeling/shape.png)

通过同时按住 Shift、Ctrl 或两者，你可以更精确地移动立方体。根据建模风格的不同，完全贴合网格，或仅以半步或四分之一为增量移动立方体，可能是合理的。

Bedrock Edition 模型默认使用 Box UV 映射。这意味着纹理映射将只使用整数，并在必要时向下取整到较小的数值。为避免出现拉伸或不可见的面，请确保立方体的大小保持为整数。

如果你正在制作像四肢这样的对称部件，请先在右侧创建它们，稍后再镜像到左侧。你可以根据是否希望两侧使用相同的纹理，选择在创建纹理之前或之后进行镜像。

在为模型的可动部件创建骨骼时，始终要考虑该部件应围绕哪个点旋转。选中一个骨骼并按 **P** 键以获取 Pivot（轴心点）工具。此工具允许你移动骨骼的轴心点。如果你想围绕某个特定点旋转立方体，也可以在立方体上使用此工具。

<a name="texturing"></a>

## 纹理处理

<a name="templates"></a>

### 模板

模型形状完成后，你可以创建纹理模板。模板是一种纹理，为模型的每个立方体和每个面都分配了唯一空间。你也可以手动为立方体进行 UV 映射，但创建模板会替你完成这项工作，并找到最节省空间的布局。请记住，Minecraft 不喜欢高分辨率图像。

创建纹理时，输入 `robot` 作为纹理名称，并勾选 Template 选项。在模板对话框中，选择你的分辨率。16x 是 Minecraft 的默认分辨率，但如果你愿意，也可以使用更高的分辨率。

<a name="base-color"></a>

### 基础颜色

模板创建完成后，你可以切换到 Blockbench 中的 Paint（绘制）选项卡。这将显示所有用于修改纹理的工具。选择 Paint Bucket（油漆桶）工具，并将工具旁边的填充模式设置为 Cube。在右侧的颜色面板中选择一种颜色。现在你可以遍历各个立方体，并为它们涂上各自的基础颜色。

<a name="details"></a>

### 细节

现在你可以开始处理纹理了。如果你更习惯在图像编辑程序中处理纹理，现在可以通过单击纹理旁边的保存图标来保存纹理。然后，你可以在图像编辑器中打开它。只要你在保存纹理后，任何更改都会立即出现在 Blockbench 中。但是，如果你更喜欢直接在模型上工作，也可以使用 Blockbench 内置的绘制工具。

以下是一些在 Blockbench 中更高效地使用画笔的技巧：

- 要绘制更大的区域，你可以增大画笔尺寸。
- 你可以直接在 3D 预览中绘制，也可以在左侧的 UV 编辑器中绘制。
- 如果你想创建一条直线，请先单击线条的起点，然后在线条终点按住 Shift。
- 为了确保你不会漏掉可能通过动画显露出来的被遮挡区域，你可以隐藏立方体。只需单击 Outliner（大纲视图）中的眼睛图标即可。

<a name="animations"></a>

## 动画

动画可以动画化模型的形状，但它们也可以播放声音和粒子效果。在下一节中，我们将介绍如何向你的实体添加动画、如何在 Blockbench 中创建自己的动画，以及最后如何使用动画控制器（animation controller）。

<a name="using-default-animations"></a>

### 使用默认动画

原版（vanilla）资源包包含了一些通用动画，你可以在自己的资源包中引用它们，而无需实际复制这些文件。这些动画可以作为制作类原版实体的良好起点，但当然，自定义动画的功能要强大得多。你可以在原版资源包 [这里](https://aka.ms/resourcepacktemplate) 找到所有原版动画。

在此示例中，我们将使用 *look at* 动画。此动画将旋转 “head” 骨骼。这就是为什么模型头部的骨骼必须使用完全相同的名称。

此外，实体还需要在其行为文件（behavior file）中有一个 *look at* 组件。以下是从牛（cow）那里拿来的 look 相关组件。如果你愿意，可以随意调整这些数值。

```
            "minecraft:behavior.look_at_player": {
                "priority": 7,
                "look_distance": 6,
                "probability": 0.02
            },
            "minecraft:behavior.random_look_around": {
                "priority": 9
            }
```

现在行为已设置好，我们将转到客户端实体文件（client entity file）。为确保其正常工作，请确保此文件的 format version 设置为 1.10.0 或更高版本。

首先，让我们链接动画。这需要在实体 description 标签的 animations 部分完成。这里的第二部分（`animation.common.look_at_target`）是动画的 **global identifier**（全局标识符）。该名称在动画文件中定义，在本资源包或任何其他资源包中的任何位置都有效。第一部分（`look_at_target`）是 **short name**（短名称）。这是我们在此实体文件中引用动画的方式，且仅在该实体的作用域内有效。

```
            "animations": {
                "look_at_target": "animation.common.look_at_target"
            }
```

现在，我们需要播放动画。对于在实体存在期间始终处于活动状态的简单动画，只需在客户端实体文件的 scripts/animate 数组中列出短名称即可。

```
            "scripts": {
                "animate": ["look_at_target"]
            }
```

如果你现在在游戏内测试该机器人，你会看到它会转动头部并环顾四周。

<a name="creating-an-animation"></a>

### 创建动画

在 [添加实体指南](https://docs.microsoft.com/en-us/minecraft/creator/documents/IntroductionToAddEntity) 中，我们为机器人创建了一个小的行驶动画。现在让我们创建一个当机器人失去脚下（轮下）地面时播放的动画。在创建动画之前，始终检查是否有办法触发它。我们可以很容易地为此触发一个失去平衡的动画，因为我们只需使用 MoLang 查询 `query.is_on_ground` 来检测机器人何时不再接触地面。

![Blockbench 中的动画控件](../assets/en-us/minecraft/creator/documents/Media/EntityModeling/animation.png)

简单的动画可以在文本编辑器中创建，但对于更复杂的、基于关键帧（keyframe）的动画，Blockbench 会让这变得更简单。打开模型，然后切换到右上角的 **Animate** 选项卡。在左侧的 **Animations** 面板中创建一个新动画，并将其命名为 `animation.robot.sway`。你也可以选择更长的名称，或包含一个命名空间（namespace）以确保与其他插件（addon）兼容。但请记住，动画标识符只支持 snake_case、字符串和点号，不支持冒号或连字符。

设置好动画后，你就可以开始制作动画了。选中实体的根骨骼。将时间轴（timeline）中的时间游标移动到 0 秒，然后点击 Rotation（旋转）旁边的加号图标。这将在新位置创建一个新的关键帧。现在将游标移动到约 0.2 秒。选择旋转工具，将整个机器人稍微向左旋转。这将自动生成一个新的关键帧。在屏幕左侧，你可以看到这些数值。将其旋转到约 10 度。

现在将时间向前推进到大约半秒，并将根骨骼旋转到另一侧。最后，移动到 1 秒处，再将其旋转回 0。

如果你现在将游标移回开头并按下播放，你会看到一个短暂的摇摆动画。既然你现在已经知道如何制作动画，你可以进一步完善动画，例如让天线也稍微摆动一下。

最后，按 **Ctrl + S** 保存模型和**动画**。将动画保存到资源包的 `animations` 文件夹中，命名为 `robot.animation.json`。

现在，像我们处理 *look at* 动画那样，在客户端实体文件中引用并播放该动画。但这一次，我们只在机器人不在地面上时播放摇摆动画。它看起来会像这样：

```
            "animations": {
                "look_at_target": "animation.common.look_at_target",
                "sway": "animation.robot.sway"
            },
            "scripts": {
                "animate": [
                    "look_at_target",
                    {"sway":"!query.is_on_ground"}
                ]
            }
```

如果你现在生成一个机器人并将其从边缘推下，动画就会播放。但它只会播放一次。

原因是 scripts 部分中的查询只是动画的混合值（blend value）。它定义的是动画“播放多少”，而不是何时播放、何时不播放。这就是为什么一旦 `!query.is_on_ground` 为 `true/1`，动画就会开始播放，但它永远不会停止播放。一旦数值再次变为 `false/0`，它只会淡出，而下一次它又会重新淡入动画中。它不会从头开始播放。

对于没有开始和结束的静态动画或循环动画，我们可以很好地利用这种行为。但如果我们希望每次查询变化时都重新开始动画，就需要一种不同的方法。这就是动画控制器（animation controller）登场的地方。

<a name="animation-controllers"></a>

### 动画控制器

动画控制器以状态（state）来工作。一个动画控制器可以拥有无限数量的状态。同一时间只有一个状态处于活动状态。控制器可以通过 MoLang 表达式转换到其他状态。每个状态都可以播放一组不同的动画、声音和粒子效果。

每当客户端加载实体时（例如加入世界时），动画控制器都会从一个初始状态开始。默认情况下，此状态称为 `default`。

要设置动画控制器，请在资源包中创建一个名为 `animation_controllers` 的新文件夹。在该文件夹内，创建一个名为 `robot.animation_controllers.json` 的新文件。像这样创建一个动画控制器：

```
{
    "format_version": "1.10.0",
    "animation_controllers": {
        "controller.animation.robot.ground": {}
    }
}
```

现在，我们需要创建一个初始状态。默认情况下，此状态称为 `default`。当实体被加载时，动画控制器将始终从此状态开始。例如，在重新加入世界之后。

此状态的唯一任务是一旦实体不再位于地面上时，转换到摇摆状态。为此，我们将使用一个转换（transition）。一旦 `query.is_on_ground` 查询不再为 true，控制器就会切换到该状态。

```
{
    "format_version": "1.10.0",
    "animation_controllers": {
        "controller.animation.robot.ground": {
            "states": {
                "default": {
                    "transitions":[
                        {"swaying": "!query.is_on_ground"}
                    ]
                }
            }
        }
    }
}
```

现在，我们将添加摇摆状态。此状态将播放摇摆动画，之后通过返回默认状态来重置控制器。我们可以使用查询 `query.all_animations_finished`，以便仅在动画播放完毕后才进行转换。只有当当前状态的所有动画都播放完毕后，此查询才会返回 true。此外，我们还将检测实体是否再次位于地面上。

```
{
    "format_version": "1.10.0",
    "animation_controllers": {
        "controller.animation.robot.ground": {
            "states": {
                "default": {
                    "transitions":[
                        {"swaying": "!query.is_on_ground"}
                    ]
                },
                "swaying": {
                    "animations":[
                        "sway"
                    ],
                    "transitions":[
                        {"default": "query.all_animations_finished && query.is_on_ground"}
                    ]
                }
            }
        }
    }
}
```

现在我们需要将动画控制器链接到我们的实体。动画控制器可以像动画一样在客户端实体文件中进行链接。控制器在 animations 部分中链接，并在 scripts 中播放。

```
            "animations": {
                "look_at_target": "animation.common.look_at_target",
                "sway": "animation.robot.sway",
                "ground": "controller.animation.robot.ground"
            },
            "scripts": {
                "animate": [
                    "look_at_target",
                    "ground"
                ]
            }
```

如果你在游戏内测试这一点，动画现在可以多次播放了。但是，取决于你的动画时长，你可能会注意到，如果机器人在短时间内两次失去地面，第二次将不会播放动画。这是因为第一个动画尚未播放完毕，所以控制器还没有被重置到默认状态。

我们来看一种能解决此问题的不同方案。通过移除 `all_animations_finished` 查询，我们将在实体再次着陆时立即退出摇摆状态。如果我们再次测试，动画会非常突然地停止。

为了防止这种情况，我们可以使用 `blend_transition` 选项，它允许我们在设定的时间内平滑地转出动画。这是动画控制器最重要的属性之一，甚至允许我们在实体的两个固定姿势之间创建简单的过渡。

最终，哪种方案最好取决于具体用例。在此示例中，一旦机器人再次落到地面上，动画就会平滑地淡出。

```
                "swaying": {
                    "animations":[
                        "sway"
                    ],
                    "transitions":[
                        {"default": "query.is_on_ground"}
                    ],
                    "blend_transition":0.5
                }
```
