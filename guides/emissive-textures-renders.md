# 渲染中的自发光纹理

> 非官方简体中文翻译｜[原文](https://blockbench.net/wiki/guides/emissive-textures-renders/) · [返回目录](../README.md)
> 原文作者：[SirJain0](https://github.com/SirJain0)、[Incernion](https://github.com/Incernion)

<a name="introduction"></a>

## 引言

你可能见过一些很酷的模型渲染图，它们因为部分区域发光而格外引人注目。也许你甚至想在自己的模型上尝试一下。本文将教你如何做到。

要创建任何类型的渲染图，你都需要先决定使用哪款渲染软件。如果你想了解不同的渲染软件并比较各自的优缺点，请参阅 [渲染模型](model-rendering.md) 指南，因为本指南不会深入讲解通用渲染。

本指南将详细介绍两款最流行的软件 [Blender](https://www.blender.org/) 和 [Sketchfab](https://sketchfab.com/) 所需的步骤，不过这些步骤在制作自发光纹理时也可能与其他软件相通。每种软件所需的步骤都会详细说明，你可以向下滚动页面，或通过页面右侧的目录来访问这些步骤。除了讲解所需步骤外，本指南还提供了一个可以跟着操作的示例，帮助你直观地理解整个过程。我们将在 Blender 和 Sketchfab 中分别渲染一个台灯模型。

请注意，本文推荐的方法并非在渲染图中实现自发光纹理的唯一途径，而是旨在为你提供实现这一效果的一般思路。我们鼓励你多多尝试，找到最适合自己的工作流程。

本示例中，我们将使用下面这个台灯模型。

![Base lamp model](../assets/images/wiki/guides/emissive-textures-renders/sketchfab-base-model.png)

<a name="blender"></a>

## Blender

<a name="_1-making-the-emissive-texture"></a>

### 1. 制作自发光纹理

在 Blender 中，你可以通过 Shading（着色）标签页中的节点来更改纹理的属性。与 Sketchfab 不同，Blender 要求用户为发光元素和不发光元素分别创建纹理，因为我们需要将每个纹理的属性作为一个整体来编辑。如果你想让多个部分以各自不同的强度发光，就需要为每个想要设置不同发光强度的对象分别创建纹理。

![Model in Blockbench](../assets/images/wiki/guides/emissive-textures-renders/blender-model-in-bb.png)

<a name="_2-exporting-into-blender"></a>

### 2. 导出到 Blender

将模型、纹理和动画导入 Blender 最简单的方法是：通过 File > Export > Export glTF model（文件 > 导出 > 导出 glTF 模型）将模型导出为 .gltf 文件。要将导出的 glTF 导入 Blender，请选择 File > Import > glTF 2.0（文件 > 导入 > glTF 2.0），然后选择你的文件。你的模型会显示为灰色；要查看纹理，请确保在右上角启用了 Viewport Shading（视口着色）。

![Blender import option](../assets/images/wiki/guides/emissive-textures-renders/blender-import.png)

![Blender viewport shading](../assets/images/wiki/guides/emissive-textures-renders/blender-shading.png)

<a name="_3-configuring"></a>

### 3. 配置

本示例中，我们将启用 Cycles 而不是 EEVEE<sub>1</sub>，因为 Cycles 具有光线路径追踪功能。如果你想进一步了解 EEVEE 和 Cycles 之间的区别，请查看 [Blender Wiki](https://docs.blender.org/manual/en/latest/render/eevee/introduction.html)。

进入着色标签页<sub>2</sub>，然后点击你想要设为发光的对象。节点应会出现在底部（如果没有出现，请确保已启用 Use Nodes（使用节点）切换开关<sub>3</sub>）。接下来，将 Base Color（基础颜色）节点的颜色输出拖到 PrincipledBSDF 节点的 Emission（自发光）输入上，对象就会发光了！如有需要，请相应地调整你想要的发光强度，该设置位于 Emission（自发光）输入下方。

![Handling nodes](../assets/images/wiki/guides/emissive-textures-renders/blender-nodes.png)

完成后，将相机调整到你想要的位置，然后按 F12 渲染模型，并下载最终结果。

![Final result](../assets/images/wiki/guides/emissive-textures-renders/blender-final.png)

<a name="sketchfab"></a>

## Sketchfab

<a name="_1-making-the-emissive-texture-1"></a>

### 1. 制作自发光纹理

为了让 Sketchfab 知道哪些部分需要发光，你需要制作一种叫做自发光纹理（emissive texture）的东西。这张纹理将告诉 Sketchfab 哪些部分需要视为自发光，哪些部分不需要。

要制作自发光纹理，首先复制你的纹理。我们将在这张新纹理上做修改，同时保持主纹理不变。为了区分两者，建议将自发光纹理重命名为其他名称（例如，你可以在纹理名称后加上 `-emissive`）。

重要提示：在复制之前，请确保纹理的尺寸是 2 的幂。否则它将无法正常工作！（如果不是，你可以右键点击纹理并选择 `Resize` 来调整尺寸，并创建一个新的模板纹理以确保 UV 正常。）

![Duplicate textures](../assets/images/wiki/guides/emissive-textures-renders/sketchfab-duplicate-texture.png)

为了在模型上直观地看到我们对纹理所做的更改，我们需要让 Blockbench 将纹理应用到模型上，因为目前它仍在应用主纹理。为此，请使用 `Ctrl + A` 选中整个模型，然后右键点击 Outliner（大纲）中的方块。接着，选择 `Texture > [Your Emissive Texture Name]`，如截图所示。现在，我们对自发光纹理所做的所有更改都会直观地反映在模型上。

![Apply emissive texture to model](../assets/images/wiki/guides/emissive-textures-renders/sketchfab-apply-emissive-texture.png)

我们的自发光纹理与普通纹理完全相同（这也是我们要复制原始纹理的原因），但它只会突出显示我们想要自发光的部分。实现这一点有很多方法；本指南介绍的是内置且通常最受推荐的自发光纹理制作方式。

首先，我们需要告诉 Blockbench，我们复制的纹理需要设为自发光。为此，只需右键点击复制的纹理，将 `Render Mode` 设置为 `Emissive`。

![Set the render mode to emissive](../assets/images/wiki/guides/emissive-textures-renders/sketchfab-render-mode.png)

接下来，我们需要标记想要设为自发光的元素。为此，请选择顶部工具栏中的橡皮擦工具，将不透明度降低到 1-247 左右（数值越高，你在 Blockbench 中看到的自发光效果越强），然后擦除你想要设为自发光的像素。这会让这些像素发光。极其重要的是要调低橡皮擦的不透明度，否则你会不小心把自发光像素完全擦除！

![Eraser settings](../assets/images/wiki/guides/emissive-textures-renders/sketchfab-eraser.png)

提示：为了更好地查看你对自发光纹理所做的更改，请在 `File > Preferences > Settings` 中调低 Blockbench 预览的亮度。

如果一切操作正确，你应该会看到类似这样的效果——我们想要自发光的部分应该比模型的其他部分更亮：

![In-Blockbench emissive texture](../assets/images/wiki/guides/emissive-textures-renders/sketchfab-bb-emissive.png)

最后，要导出自发光纹理，右键点击纹理并选择 `Export Emission Map`。保持设置默认即可，*但是*请务必勾选 `Flip Y-Axis` 复选框，因为 Sketchfab 会对我们的普通纹理自动执行此操作。

![Export emission map](../assets/images/wiki/guides/emissive-textures-renders/sketchfab-export-emission.png)![Emission settings](../assets/images/wiki/guides/emissive-textures-renders/sketchfab-emission-settings.png)

<a name="_2-exporting-to-sketchfab"></a>

### 2. 导出到 Sketchfab

目前，我们的模型仍然应用着自发光纹理。要让模型应用我们最初制作的原始纹理，我们需要执行与之前相同的操作：按 `Ctrl + A` 选中整个模型，右键点击方块，然后点击 `Texture > [Original Texture Name]`。模型应该会恢复成之前的样子，自发光部分不再比模型的其他部分更亮。

![Apply back default texture](../assets/images/wiki/guides/emissive-textures-renders/sketchfab-apply-default.png)

现在我们可以将模型导出到 Sketchfab 了。幸运的是，Blockbench 提供了一种快捷方式。只需前往 `File > Export > Upload to Sketchfab`，填写所需信息，然后按 `Confirm`。执行此操作后，应该会弹出一个提示，让你可以在 Sketchfab 上查看模型。

![Export to Sketchfab](../assets/images/wiki/guides/emissive-textures-renders/sketchfab-export.png)

点击该提示后，我们会被重定向到 Sketchfab 网站，在那里开始渲染模型。由于我们特别关注自发光纹理，因此这将是我们主要关注的重点。

<a name="_3-configuring-1"></a>

### 3. 配置

现在，你应该会看到类似这样的界面：

![Model on Sketchfab](../assets/images/wiki/guides/emissive-textures-renders/sketchfab-model-uploaded.png)

要开始渲染模型，请点击屏幕右上角蓝色的 `Edit 3D Settings` 按钮。在这里，我们会看到一系列面板以及我们的 3D 模型，这些面板都是可以配置的渲染设置和选项。目前我们先跳过其他渲染选项，直接开始使用我们的自发光纹理。

与自发光纹理相关的所有内容都位于 `Materials` 标签页中，如图中标注所示。这个标签页不仅允许我们配置自发光纹理，还可以配置不透明度等内容。每一个可折叠的分类都是我们为模型配置的不同类型设置。现在，请向下滚动，直到找到 `Emission` 分类：

![Location of emissive tab](../assets/images/wiki/guides/emissive-textures-renders/sketchfab-emissive-feature.png)

接下来，我们需要上传保存在电脑上的自发光纹理。为此，请点击颜色选择器，选择 `Texture` 面板，然后点击 `Manage Textures`。

![Manage textures](../assets/images/wiki/guides/emissive-textures-renders/sketchfab-manage-textures.png)

进入此菜单后，点击蓝色的 `Import Texture` 按钮并导入你的纹理。瞧，我们就拥有了一张可用的自发光纹理！

![Our model with an emissive texture + bloom](../assets/images/wiki/guides/emissive-textures-renders/sketchfab-bloom.png)

从这里开始，你可以随意调整提供给你的其他设置，来修饰并最终确定你的渲染图。例如，你可以考虑更改背景图像、添加泛光（bloom），或者添加一些投影。例如，上面的图片就是应用了泛光的自发光纹理。

另外值得一提的是，Sketchfab 为我们提供了便捷的方式来调整自发光纹理应用于模型的方式。例如，默认的渲染模式是 "trilinear"，但我们也可以将其更改为 "nearest"。

![Different rendering settings](../assets/images/wiki/guides/emissive-textures-renders/sketchfab-nearest.png)

这就是我们的最终结果！

![Sketchfab final result](../assets/images/wiki/guides/emissive-textures-renders/sketchfab-finished.png)
