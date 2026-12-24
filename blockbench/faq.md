# Blockbench 常见问题

> 非官方简体中文翻译｜[原文](https://blockbench.net/wiki/blockbench/faq/) · [返回目录](../README.md)
> 原文作者：[JannisX11](https://github.com/JannisX11)

<a name="is-blockbench-free"></a>

### Blockbench 是免费的吗？

是的，Blockbench 对所有人、用于任何用途都完全免费！该项目是开源的，由出色的社区支持，并依靠捐赠和赞助提供资金。

<a name="can-i-use-blockbench-models-in-my-commercial-project"></a>

### 我可以在我的（商业）项目中使用 Blockbench 模型吗？

你用 Blockbench 制作的一切都是你的作品。Blockbench 只是一个工具。这意味着你可以使用和再分发用 Blockbench 制作的任何内容，甚至可以用于商业用途。

<a name="how-do-i-get-started"></a>

### 我该如何开始？

[快速入门向导](https://blockbench.net/quickstart) 会告诉你该选择哪种格式，并针对你的具体需求提供有用的信息、教程和资源。

<a name="does-mojang-use-blockbench"></a>

### Mojang 使用 Blockbench 吗？

Mojang 内部将 Blockbench 用作建模和动画制作生物及其他资源的工具。一些在 Blockbench 中设计的生物示例包括 Axolotl（美西螈）、Goat（山羊）、Camel（骆驼）和 Sniffer（嗅探兽）。
Mojang 也支持 Blockbench 的开发，既用于内部使用，也服务于 Minecraft 社区。

<a name="where-do-i-report-bugs"></a>

### 我在哪里报告 bug？

你可以在 [Blockbench bug 追踪器](https://github.com/JannisX11/blockbench/issues)（位于 Github）上报告问题。在报告 bug 之前，请确认它尚未被报告过。

<a name="where-do-i-find-error-messages"></a>

### 我在哪里查看错误信息？

如果 Blockbench 本身或某个插件出现问题，你可以在 Blockbench 控制台中看到错误信息。要查看控制台，请同时按下 Control + Shift + I。在某些情况下你不会直接看到控制台，因此你必须点击 "Console" 标签页。在你的 bug 报告中附上错误信息的截图。

<a name="the-web-app-preview-does-not-load-what-can-i-do"></a>

### 网页版预览无法加载。我该怎么办？

确保你的浏览器与 WebGL 兼容。前往 [get.webgl.org](https://get.webgl.org) 检查是否出现一个立方体。如果没有出现，请更新或更换浏览器。最新版本的 Chrome、Edge、Firefox 和 Opera 应该可以正常工作。

如果这没有帮助，那可能是你的显卡驱动的个别问题。

<a name="what-limitations-does-the-web-app-have"></a>

### 网页版有哪些限制？

网页版是功能完整的应用版本。只是由于浏览器的安全限制，某些导入/导出功能需要额外步骤。模型导入仍然可行，但在许多情况下纹理必须手动加载。

<a name="is-blockbench-available-as-a-mobile-app"></a>

### Blockbench 有移动应用吗？

Blockbench 以渐进式 Web 应用的形式提供。这意味着你可以直接从浏览器安装它，而无需使用 APK 或通过应用商店。你可以在 [下载页面](https://blockbench.net/downloads/) 找到安装说明。

<a name="how-do-i-add-reference-imagesblueprints"></a>

### 如何添加参考图像/蓝图？

你可以向 Blockbench 添加参考图像。它们可以作为背景放在模型后面，也可以放在 UI 之上。在正交相机角度下，图像可以用作蓝图。要添加新的参考图像，请在预览中右键单击并点击 "Add Reference Image"。右键单击参考图像可更改其设置、将其移动到不同的图层，或为蓝图启用清除模式。退出参考图像编辑模式后，你可以双击参考图像再次编辑它。

<a name="which-technology-and-programming-language-is-blockbench-built-on"></a>

### Blockbench 基于什么技术和编程语言构建？

Blockbench 基于 Web 技术构建。这使得它能够跨不同平台无缝运行，甚至可以作为网页应用在 Android、iOS 和 Chromebook 上运行。

该程序主要使用 JavaScript 和 TypeScript 编写。3D 预览使用 WebGL 和 THREE.JS 渲染。可自定义界面主要使用 JavaScript 和 TypeScript 编写，其中一些动态组件（如 Outliner）使用 Vue.js 2 进行动态渲染。

Windows、Linux 和 Mac 上的桌面应用使用 Electron 创建。

Blockbench 还使用了各种其他开源库。完整列表可在 Help > About 中找到。

<a name="why-is-the-blockbench-interface-flickering-and-turning-blurry"></a>

### 为什么 Blockbench 界面会闪烁并变得模糊？

这是你的图形设置问题。如果你使用的是 Nvidia 显卡，请打开 Nvidia Control Panel，选择 "3D Settings" > "Manage 3D Settings" 并禁用 "Antialiasing - FXAA"。点击 "Apply"。重启 Blockbench 后更改就会生效。

<a name="discord-server"></a>

### Discord 服务器

更多常见问题（包括关于建模的问题）可在 [Blockbench Discord 服务器](https://discord.gg/WVHg5kH) 上得到解答。
