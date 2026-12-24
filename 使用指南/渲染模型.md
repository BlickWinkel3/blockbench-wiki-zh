# 渲染模型

> 非官方简体中文翻译｜[原文](https://blockbench.net/wiki/guides/model-rendering/) · [返回目录](../README.md)
> 原文作者：[JannisX11](https://github.com/JannisX11)

要获得带有逼真光照的 Blockbench 模型图像，你需要在外部的程序中渲染它。本文将介绍最流行的渲染程序，并解释如何为你的模型创建渲染图。

![Preview VS Final Render](../assets/images/wiki/guides/rendering/preview-vs-render.png)
Blockbench 预览（左）与最终渲染（右）之间的区别

<a name="software-choice"></a>

## 软件选择

第一步是选择一个渲染程序。通常，你需要的渲染质量和选项越多，程序的学习难度就越大。

|  | Sketchfab | Light Tracer | Blender |
| --- | --- | --- | --- |
| **难度** | 简单 | 中等 | 困难 |
| **质量** | 中等 | 高 | 高 |
| **功能** | 4/10 | 6/10 | 10/10 |
| **光线追踪** | - | 支持 | 支持，通过 Cycles |
| **透明背景** | 支持 | （付费） | 支持 |
| **平台** | Web | Windows、Mac | Windows、Linux、Mac |
| **价格** | 免费 | 免费增值 | 免费 |

> [!NOTE]
> 
>     光线追踪（Raytracing）是一种渲染技术，其中从光源发出的光线在模型周围反弹，并被场景中的物体反射和遮挡。在常规的实时渲染器中，阴影是根据物体形状计算并在边缘模糊的，环境光遮蔽（ambient occlusion）则是根据模型形状模拟出来的。与之相比，光线追踪能产生更逼真、更吸引人的结果，因为它更接近地模拟了光在现实世界中的工作方式。
> 

<a name="sketchfab"></a>

### Sketchfab

Sketchfab 是一个用于分享 3D 模型的在线平台，类似于 YouTube 之于视频。上传模型时，你有许多选项来配置模型的呈现方式，包括背景、光照和渲染效果。

凭借其 3D 编辑器的功能，Sketchfab 也是渲染模型的一个绝佳选择。

<a name="light-tracer"></a>

### Light Tracer

Light Tracer 是一款专注于渲染的应用。相比 Sketchfab，它在质量上有了很大的提升，但仍然非常易于使用。

Light Tracer 有一个免费的浏览器应用，功能有限，但仍能产生出色的结果。具有完整功能的桌面应用可以订阅购买，也可以一次性支付 49 美元购买。

<a name="blender"></a>

### Blender

Blender 是一款专业的 3D 建模和渲染软件。它几乎拥有无限的选项，但同时也伴随着陡峭的学习曲线。
Blender 拥有与付费 3D 程序相似的功能集，例如 Cinema 4D、3ds Max 和 Maya。如果你拥有其中某个程序，也可以用它们来渲染。

<a name="how-to-render"></a>

## 如何渲染

在将模型导入你所选的渲染程序之前，你需要以兼容的格式导出它。这里推荐使用 glTF 格式，因为它与列表中的所有程序兼容，它将所有内容保存到一个文件中，甚至还支持模型层级和动画。通过 **File** > **Export** > **Export as glTF** 导出你的模型。

<a name="sketchfab-1"></a>

### Sketchfab

将模型上传到 Sketchfab 是 Blockbench 的内置功能。转到 **File** > **Upload to Sketchfab...**，填写模型元数据，并按照说明获取你的访问令牌（access token）。

![Sketchfab Upload Dialog in Blockbench](../assets/images/wiki/guides/rendering/sketchfab-upload.png)

模型上传后，点击 **Edit 3D Settings** 以访问 3D 编辑器。

在 3D 编辑器中，你可以配置模型的光照、背景和效果。要了解更多关于 Sketchfab 光照的内容，请阅读 [How to Fine-tune your Lighting and Shadows on Sketchfab](https://sketchfab.com/blogs/community/how-to-fine-tune-your-lighting-and-shadows-on-sketchfab/?utm_source=website&utm_campaign=newsfeed)。

![Sketchfab 3D Settings](../assets/images/wiki/guides/rendering/sketchfab-editor.jpeg)

当你对结果满意后，导出图像的一种方法就是直接截图。大多数网络浏览器都内置了截图功能。你也可以在 Windows 上按 `Windows Key + Shift + S`，或在 macOS 上按 `Command + Shift + 4` 来截图。

如果这还不够，你也可以使用 Sketchfab 的 [Screenshot tool](https://labs.sketchfab.com/experiments/screenshots/)。它允许你指定图像分辨率，或导出带透明背景的图像。

<a name="light-tracer-1"></a>

### Light Tracer

打开 [Light Tracer Browser App](https://lighttracer.org/app.html)，或者桌面应用（如果你有的话），然后将你的模型 glTF 文件从文件浏览器拖入程序中。在弹出的对话框上，按 **Replace**。

![Light Tracer Interface](../assets/images/wiki/guides/rendering/light-tracer.jpeg)

你可以使用鼠标左键和右键来定位相机。在左侧边栏的 Scene Explorer 中，按 **Make floor** 创建一个地面平面，以在模型下方承接阴影。

在地图编辑器中，你可以创建环境贴图（environment map），它基本上是一张环绕模型、用来控制光线来源的图像。你可以调整贴图的旋转和强度，并添加额外的光源。

在付费版本中，你还可以配置背板（back plate），即与环境贴图不同的自定义背景。选择 **Gradient** 并将两种颜色的 alpha 值都降低到 0，即可获得透明背景。

当你对角度和光照满意后，按下位于模型正上方的 **Save render to image** 按钮。这会将你的模型导出为图像。

<a name="blender-1"></a>

### Blender

你可以从 [Blender.org - Download](https://www.blender.org/download/) 下载 Blender。

打开 Blender 后，务必按下 Delete 并确认弹出的提示来删除默认的立方体。现在导航到 **File** > **Import** > **glTF 2.0**，然后打开你的模型文件。

![Blender Interface](../assets/images/wiki/guides/rendering/blender.png)

本文不会深入讲解如何在 Blender 中设置相机和光照，但这里有一个很棒的[教程视频](https://youtu.be/5UCc3Z_-ibs)。

当你对光照满意后，按下 **F12** 来渲染你的模型。转到 **Image** > **Save**，将你的渲染图导出为 PNG 图像。
