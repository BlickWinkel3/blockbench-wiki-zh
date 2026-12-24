# 3D 导出

> 非官方简体中文翻译｜[原文](https://blockbench.net/wiki/guides/export-formats/) · [返回目录](../README.md)
> 原文作者：[JannisX11](https://github.com/JannisX11)、[WeiseSchokolade](https://github.com/WeiseSchokolade)

<a name="introduction"></a>

## 简介

你在 Blockbench 中创建了一个模型，现在想在程序之外使用它？Blockbench 自带多种与外部应用兼容的 3D 导出格式。所以，无论你是想为模型创建渲染图、在你自己的 Unity、Unreal 或 Godot 游戏中使用它，还是想 3D 打印它，很可能都有一种适合你的格式！

所有导出格式都可以从 File > Export 菜单中获得。但格式之间存在差异。每种格式都有其独特的优缺点，因此你需要找到最适合你的用例的格式。

本文将介绍常见的导出格式，帮助你找到适合自己的格式，并解释如何将模型导入一些常见程序。

有关如何将模型导出为专用格式（例如用于 Minecraft 等单个游戏的 3D 模型）的指南，请改看 [Quickstart Guide](https://www.blockbench.net/quickstart/)。

<a name="recommended-formats-by-use-case"></a>

## 按用例推荐的格式

对于每种应用，通常都有一种理想的格式：

|  |  |
| --- | --- |
| Blender（用于建模） | DAE |
| Blender（用于渲染） | glTF |
| Unity 游戏 | FBX、DAE |
| Unreal Engine 游戏 | FBX |
| Godot 游戏 | glTF |
| Sketchfab | glTF（File > Export > Upload to Sketchfab） |
| 3D 打印 | STL |

<a name="_3d-formats"></a>

## 3D 格式

<a name="obj"></a>

### OBJ

OBJ 可能是支持最广泛的 3D 模型格式。然而，虽然它支持广泛，但也极其受限。如果你需要任何形式的层级或动画支持，这不是适合你的格式。

<a name="advantages"></a>

#### 优点

- 几乎一致的支持
- 易于手动编辑

<a name="disadvantages"></a>

#### 缺点

- 没有层级
- 没有动画
- 材质选项有限

<a name="gltf-glb"></a>

### glTF / glb

glTF，或其二进制编码的对应格式 glb，是一种现代且被广泛采用的 3D 导出标准。然而，尽管它在 3D 导出方面表现出色，但在不同 3D 编辑器之间交换文件时，它也有一些缺点。

<a name="advantages-1"></a>

#### 优点

- 广泛支持
- 出色的层级和动画支持
- 良好的材质支持，包括像素级精确的过滤
- 内嵌纹理

<a name="disadvantages-1"></a>

#### 缺点

- 未针对进一步编辑进行优化。四边形（quad）会被转换为三角形（tri），顶点不再在不同面之间共享
- Unreal Engine 和 Unity 中没有原生支持。

<a name="fbx"></a>

### FBX

FBX 是 Autodesk 的一种专有 3D 格式。它被广泛用于 3D 游戏和电影。然而，该格式的闭源特性使其难以被开源应用支持。

<a name="advantages-2"></a>

#### 优点

- 支持 Unity 和 Unreal Engine
- 支持所有重要功能
- 内嵌纹理

<a name="disadvantages-2"></a>

#### 缺点

- 与 Blender 不兼容，因为 Blender 只能导入二进制 FBX，而 Blockbench 只能导出 ASCII FBX

<a name="stl"></a>

### STL

STL 是一种用于计算机辅助制造和 3D 打印的文件格式。它专注于简单网格，不包含纹理或动画。

<a name="advantages-3"></a>

#### 优点

- 与 CAD 和 3D 打印软件兼容
- 与 Blender 和 Unity 兼容
- 支持 3D 打印

<a name="disadvantages-3"></a>

#### 缺点

- 不支持纹理、动画或材质

<a name="dae-collada"></a>

### DAE（Collada）

Collada 是一种开源 3D 格式，用于在不同 3D 程序之间交换文件。它支持层级和动画。

<a name="advantages-4"></a>

#### 优点

- 支持所有重要功能
- 与 Blender、Unity 和许多其他程序兼容

<a name="disadvantages-4"></a>

#### 缺点

- 与 glTF 相比，材质选项更有限

<a name="import-guides"></a>

## 导入指南

导出后，将模型导入目标应用通常很简单。但可能需要一些调整才能正确渲染。除非你在兼容的程序中使用 glTF，否则你的纹理很可能看起来完全模糊，透明度也可能无法生效。以下是在一些最常见的应用中解决此问题的指南。

<a name="blender"></a>

### Blender

- 通过 File > Import 导入你的模型
- 使用视口右上角的 Viewport Shading 选项切换到 Material Preview 选项，这样你就能看到你的纹理
- 确保你的对象被选中，并切换到屏幕右下角属性面板中的 Material Properties 选项卡。
- 在 Surface 下，按下 Base Color 旁边的 Arrow 按钮展开选项，并将第二个选项从 Linear 设置为 Closest。
- 向下滚动，将 Roughness 一直设置为 1.000
- 向下滚动到 Settings，将 Blend Mode 设置为 Alpha Clip。或者，如果你的纹理有半透明部分，请将其设置为 Alpha Blend。
- 在这里，你还可以根据个人偏好启用或禁用 Backface Culling。如果启用，你将无法看到面的背面。

<a name="unity"></a>

### Unity

- 将你的模型拖放到 Unity 文件浏览器中你偏好的文件夹里。
- 从某些文件类型加载时，所有的几何体、材质和纹理都会被烘焙到一个预制体（prefab）中，因此你无法更改它们。要解决此问题，请在项目浏览器中定位并展开模型。右键点击纹理并点击 Extract From Prefab。对你所有的纹理和材质都这样做。
- 接下来，选中材质并将 Rendering Mode 设置为 Cutout
- 现在，选中纹理，将 Filter Mode 设置为 Point (no filter)，并在底部将 Format 设置为 RGBA 32 bit。
- 别忘了按下 Apply！

![Configuring material options in Unity](../assets/images/wiki/guides/export_formats/unity_material.png)
