# Undo（撤销）

> 非官方简体中文翻译｜[原文](https://blockbench.net/wiki/docs/undo/) · [返回目录](../README.md)

<a name="creating-an-undo-point"></a>

## 创建撤销点

当修改元素、纹理、动画或模型相关的任何其他内容时，这些更改需要注册到撤销（Undo）系统。这将会 a) 创建一个撤销点，允许用户撤销更改，以及 b) 在编辑会话（Edit Session）中将模型同步给其他用户。这可以通过使用 Undo.initEdit 和 finishEdit 来实现。

<a name="undoinitedit-aspects"></a>

#### Undo.initEdit( aspects )

初始化一次编辑。在你即将进行编辑、在更改任何内容之前调用它。

- aspects。要保存模型的哪些方面。见 #Aspects

<a name="undofinishedit-edit_name-aspects"></a>

#### Undo.finishEdit( edit_name, aspects )

结束并保存一次编辑。在完成编辑后调用此函数。

- action_name 所执行编辑的名称。
- aspects 可选。如果你正在编辑的方面集合发生了变化，请提供变化后的方面。

<a name="aspects"></a>

## Aspects（方面）

Aspects 用于告诉 Blockbench 在撤销点中保存模型的哪些部分。所有方面都位于一个 `aspects` 对象内。当添加或删除元素、纹理等时，请确保相关对象出现在第一个 aspects 中但不出现第二个 aspects 中，反之亦然。

| Aspect | 描述 | 示例 |
| --- | --- | --- |
| selection | 如果为 true，将保存元素和组的选中状态 | `{selection: true}` |
| elements | 要保存的所有元素（立方体和定位器）的数组。 | `{elements: [cube1, cube2, locator]}` |
| outliner | 如果为 true，将保存完整的大纲结构。这包括名称等组数据。 | `{outliner: true}` |
| group | 单个组。 | `{group: Group.selected}` |
| textures | 纹理数组。 | `{textures: [texture]}` |
| bitmap | 如果为 true，将保存所列纹理的内容。 | `{textures: [texture], bitmap: true}` |
| uv_mode | 为 true 时，保存当前的 UV 模式和项目分辨率设置。 | `{uv_mode: true}` |
| animations | 动画数组 | `{animations: [Animator.selected]}` |
| keyframes | 动画关键帧数组 | `{keyframes: [keyframe]}` |
| display_slots | 显示槽（display slot）id 的数组 | `{display_slots: ['thirdperson_righthand', 'head']}` |
| uv_only | 如果为 true，仅保存立方体的 UV 和面信息。 | `{elements. Cube.selected, uv_only: true}` |

<a name="example"></a>

## 示例

```
Undo.initEdit({elements: []});

let new_cube = new Cube({name: 'kevin'}).init();
let other_cube = new Cube({name: 'lars'}).init();

Undo.finishEdit('add new cubes', {elements: [new_cube, other_cube]});
```
