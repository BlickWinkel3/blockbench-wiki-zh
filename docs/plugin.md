# 创建插件

> 非官方简体中文翻译｜[原文](https://blockbench.net/wiki/docs/plugin/) · [返回目录](../README.md)

本文将介绍创建你的第一个插件所需的基本步骤。

<a name="basics"></a>

## 基础

<a name="prerequisites"></a>

### 前置条件

要创建 Blockbench 插件，你需要具备 JavaScript 和 Git 的基础知识、一个可用的文本编辑器（如 [VS Code](https://code.visualstudio.com)），当然还有 Blockbench。

<a name="plugin-file-structure"></a>

### 插件文件结构

插件由一个 JavaScript 文件组成。要创建插件，请新建一个名为 `[plugin-id].js` 的 JavaScript 文件。在该文件中，使用 Plugin.register 方法来初始化插件，如示例所示。

> **注意：** 插件 ID 必须与去除扩展名后的文件名相同。

```
Plugin.register('plugin_id', {
    title: 'Plugin Name',
    author: 'Your Name',
    icon: 'icon',
    description: 'Your Description',
    version: '1.0.0',
    variant: 'both',
    onload() {
    }
});
```

- title: String 插件标题，显示在 Blockbench 的商店中
- author: String 作者姓名（一个或多个）
- description: String 插件描述，用于 Blockbench 的商店
- icon: String Blockbench 图标字符串，参见 Blockbench#icons
- tags: String Array 插件标签，将显示在商店中。最多可以有 3 个。专为 Minecraft 设计的插件必须使用以下标签之一：'Minecraft'、'Minecraft: Java Edition' 或 'Minecraft: Bedrock Edition'
- version: String 插件的版本号，使用 semver（语义化版本）
- variant: String 支持你插件的 Blockbench 版本变体。可以是 desktop、web 或 both
- min_version: String 最低兼容的 Blockbench 版本
- await_loading: String 等待插件完成加载，然后才允许 Blockbench 执行任何操作（例如加载项目）。这对于那些添加格式和编解码器（codec）的插件很有用，当你用 Blockbench 打开需要这些格式的文件时会用到
- onload() 在插件加载时或重新加载后运行
- onunload() 在插件卸载时运行
- oninstall() 在用户安装插件时运行
- onuninstall() 在用户卸载插件时运行

你可以在 [插件 API 参考](https://web.blockbench.net/docs) 中找到更多插件元数据选项。

插件文件的变量上下文是隔离的，因此你可以像这样声明变量而不会污染全局对象。

```
let plugin_variable_1;

Plugin.register('plugin_id', {
    onload() {
        plugin_variable_1 = 'foo';
    },
    ...
});
```

<a name="api-autocomplete"></a>

### API 自动补全

你可以使用 [Blockbench TypeScript 类型](https://www.npmjs.com/package/blockbench-types) 来获得 Blockbench API 的自动补全支持。此功能仅在 [VS Code](https://code.visualstudio.com) 中有效。
使用 [TypeScript](https://www.typescriptlang.org) 构建插件时必须使用类型，但在使用 JavaScript 时它们也非常有用。目前，Blockbench 类型也比 Wiki 更新更及时。
你可以通过以下命令从 NPM 安装类型：

```
npm i --save-dev blockbench-types
```

<a name="testing-the-plugin"></a>

### 测试插件

要测试插件，你可以使用标题栏中的按钮从 Plugin（插件）菜单加载它，也可以直接将其拖放到 Blockbench 中。使用 Plugin（插件）菜单或按 Ctrl/Cmd + J 重新加载插件。

<a name="an-example"></a>

## 一个示例

在这个示例中，我们将创建一个有趣的小插件，用来随机化所有选中方块的高度。

<a name="structure"></a>

### 结构

首先，新建一个名为 `height_randomizer.js` 的文件。打开该文件并定义变量 `button`。

```
let button;
```

现在我们需要注册插件。这个过程将为 Blockbench 提供处理该插件所需的所有信息。
如果用户处于离线状态或从电脑加载插件，这也会为插件商店提供插件的元数据（metadata），例如名称和作者。

在 button 变量声明之后紧跟着写上这段代码。

```
Plugin.register('height_randomizer', {
    title: 'Height Randomizer',
    author: 'YourName',
    description: 'This plugin can randomize the height of all selected cubes',
    icon: 'bar_chart',
    version: '0.0.1',
    variant: 'both'
});
```

<a name="functionality"></a>

### 功能实现

完整的 API 文档可以在 [Blockbench 参考文档](https://web.blockbench.net/docs) 中找到。

- 在本例中，我们使用一个 Action 来修改 Cube 上的某些属性。
- 我们使用 Undo API 来注册我们的更改。
- 我们使用 updateView API 来直观地更新界面，以反映我们的新更改。

<a name="result"></a>

### 结果

如果你已经按照上述步骤操作，最终代码应该类似这样：

```
let button;

Plugin.register('height_randomizer', {
    title: 'Height Randomizer',
    author: 'YourName',
    description: 'This plugin can randomize the height of all selected cubes',
    icon: 'bar_chart',
    version: '0.0.1',
    variant: 'both',
    onload() {
        button = new Action('randomize_height', {
            name: 'Randomize Height',
            description: 'Randomize the height of all selected elements',
            icon: 'bar_chart',
            click: function() {
                Undo.initEdit({elements: Cube.selected});
                Cube.selected.forEach(cube => {
                    cube.to[1] = cube.from[0] + Math.floor(Math.random()*8);
                });
                Canvas.updateView({
                    elements: Cube.selected,
                    element_aspects: {geometry: true},
                    selection: true
                });
                Undo.finishEdit('Randomize cube height');
            }
        });
        MenuBar.menus.tools.addAction(button);
    },
    onunload() {
        button.delete();
    }
});
```

<a name="submitting-your-plugin"></a>

## 提交插件

用于测试或内部使用时，你可以从文件加载插件。如果你认为自己的插件对更多用户有用，可以将其提交到 [blockbench-plugins 仓库](https://www.github.com/JannisX11/blockbench-plugins)。

要提交插件，请 fork 该仓库，并将你的插件添加到 /plugins 文件夹中。然后使用与插件文件中相同的 ID 和元数据，将你的插件添加到 plugins.json 文件中。完成后，创建一个 pull request（拉取请求）并等待其被合并。使用相同的过程来提交插件的更新和更改。

提交插件之前，请务必阅读 [README.md](https://github.com/JannisX11/blockbench-plugins#readme) 中的提交要求。
