# 自定义主题

> 非官方简体中文翻译｜[原文](https://blockbench.net/wiki/blockbench/themes/) · [返回目录](../README.md)
> 原文作者：[JannisX11](https://github.com/JannisX11)

主题（Theme）允许你更改 Blockbench 的视觉外观。你可以将 `.bbtheme` 文件拖放到 Blockbench 中来加载它们。

<a name="creating-themes"></a>

## 创建主题

主题可以使用 Blockbench 中的主题编辑器来创建。你可以通过转到 `File` > `Preferences` > `Theme...` 来打开它。

<a name="colors-and-fonts"></a>

### 颜色和字体

你可以通过点击彩色矩形并选择颜色来更改基础界面颜色。你还可以更改字体。

- 主字体（main font）是默认字体。
- 标题字体（headline font）用于标题和较大文本，例如面板标签。
- 代码字体（code font）用于代码框和编辑器内部。

要选择字体，请输入你系统上已安装字体的完整字体名称。
如果你要分享一个带有自定义字体的主题，你需要确保使用该主题的每个人都拥有这种字体。
如果你想定义一个或多个备用字体以防第一个字体未安装，你可以创建一个以逗号分隔的字体名称列表。

<a name="custom-css"></a>

### 自定义 CSS

Blockbench 使用网络技术构建。如果你想进一步自定义 Blockbench 的外观，你可以使用网页的样式语言：CSS。

你可以将 CSS 规则输入到主题对话框底部的 Custom CSS 编辑器中。例如，使用以下代码为对话框添加磨砂玻璃背景：

```
dialog {
  background-color: rgba(20, 22, 30, 0.7);
  backdrop-filter: blur(5px);
}
```

为了检查界面并找出要使用哪些 CSS 选择器，请转到 `Help` > `Developer` > `Open Dev Tools`。你可以在[这篇关于使用 Chrome 开发者工具查看和更改 CSS 的文章](https://developer.chrome.com/docs/devtools/css/)中了解更多信息。

如果你是 CSS 新手并想了解更多，请查看 [W3Schools CSS Tutorial](https://www.w3schools.com/css/)。

<a name="sharing-themes"></a>

## 分享主题

当你对主题满意后，可以使用对话框标题栏中的 `Export Theme` 按钮将其导出为文件。
你可以亲自与朋友分享该文件。
如果你想与 Blockbench 社区分享主题，你可以将它发布到 [Blockbench Discord server](https://discord.gg/blockbench) 上的 #bb-themes 频道。
务必包含名称、描述和预览图像。
