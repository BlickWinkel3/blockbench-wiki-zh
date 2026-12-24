# Minecraft 基岩版中的粒子与音效

> 非官方简体中文翻译｜[原文](https://blockbench.net/wiki/guides/minecraft-particles-sounds/) · [返回目录](../README.md)
> 原文作者：[JannisX11](https://github.com/JannisX11)

Blockbench 允许用户为动画添加粒子效果和声音，预览它们，并将其导出到 Minecraft：基岩版（Bedrock Edition）。本指南将教你如何做到这一点。

<a name="adding-effect-keyframes"></a>

## 添加效果关键帧

声音和粒子效果由关键帧（keyframe）触发。要启用效果动画器，请按时间轴（timeline）上方的 “Animate Effects” 按钮。在效果动画器中，你可以添加各种类型的关键帧

- 粒子关键帧播放粒子效果
- 声音关键帧播放声音效果
- 指令关键帧（Instruction keyframes）允许你在动画期间随时对实体运行任意的 MoLang 表达式。
这可以用来修改变量，以便切换纹理或更改其他渲染属性。

![Effect animator in Blockbench](../assets/images/wiki/guides/effect-animator.png)

<a name="previewing-effects"></a>

## 预览效果

添加关键帧后，使用关键帧面板中的 “Select Keyframe File” 按钮为预览选择一个文件。
对于声音效果，这必须是一个 .ogg 音频文件。对于粒子文件，它必须是一个 .json 粒子文件。
加载后，效果将在 Blockbench 中预览。

对于粒子效果，你也可以在关键帧面板中从模型里选择一个定位器（locator）。即使定位器的位置有动画，粒子效果也会附着到该特定定位器上。对于粒子效果，你还可以定义一个脚本。该脚本将在粒子效果创建时运行。请注意，在游戏中 query 命名空间与实体相关，而 variable 命名空间专门引用粒子发射器（particle emitter）上的变量。

一旦你编辑了粒子文件，粒子效果会自动重新加载。如果你想重新加载声音效果，或者你使用的是网页版，只需再次选择该文件即可重新加载它。

<a name="using-effects-in-game"></a>

## 在游戏中使用效果

为了在游戏中使用效果，需要一些额外的步骤：

<a name="effect-identifiers"></a>

### 效果标识符

效果标识符（identifier）用于在资源包（resource pack）中的某个位置引用粒子效果或声音

- 对于粒子效果，标识符是在粒子文件或 Snowstorm 中指定的。
只要粒子文件位于资源包的 particles 文件夹中，或者位于它的某个子文件夹中，粒子效果就能正常工作。
- 对于声音效果，标识符在文件 sound_definitions.json 中定义，该文件应放置在资源包的 sounds 文件夹内。
此文件定义了你的包中的所有自定义声音。每个声音链接到资源包中的一个或多个 .ogg 文件。
有关定义声音的更多信息可以在这里找到：Sounds - Bedrock Wiki

`sound_definitions.json`

```
{
    "format_version": "1.14.0",
    "sound_definitions": {
        "rainbow.bling": {
            "category": "ui",
            "sounds": [ "sounds/rainbow/bling" ]
        }
    }
}
```

<a name="assigning-a-short-name"></a>

### 分配一个短名称

1. 打开你正在制作动画的自定义实体的客户端实体文件。客户端实体文件可以在资源包的 entity 文件夹中找到。
1. 在 “description” 内部，添加一个列出这些效果的新对象。对于声音效果，添加一个名为 “sound_effects” 的对象。对于粒子效果，添加一个名为 “particle_effects” 的对象。
1. 现在，将你的效果作为键值对添加到此对象中。
键是效果的短名称，从现在起我们将在实体作用域内使用它来引用该效果。
值是效果的完整标识符。

`some_mob.entity.json`

```
{
    "format_version": "1.10.0",
    "minecraft:client_entity": {
        "description": {
            
            // Other information like identifier, models and textures
            [...]

            "particle_effects": {
                "rainbow": "snowstorm:rainbow"
            },
            "sound_effects": {
                "pling": "rainbow.pling"
            }
        }
    }
}
```

<a name="using-the-short-name-in-blockbench"></a>

### 在 Blockbench 中使用短名称

既然短名称已定义，我们就可以在动画中使用它。只需将短名称输入到 Blockbench 关键帧面板中的 “Effect” 输入框中。

![Keyframe panel in Blockbench with short name placed into the effect input](../assets/images/wiki/guides/keyframe-panel.png)

现在声音或粒子效果应该能在 Minecraft 中正常工作了！
