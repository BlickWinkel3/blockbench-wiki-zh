# Blockbench 格式功能

> 非官方简体中文翻译｜[原文](https://blockbench.net/wiki/blockbench/formats/) · [返回目录](../README.md)
> 原文作者：[Wackyblocks](https://github.com/Wackyblocks)、[JannisX11](https://github.com/JannisX11)、[TDY2012](https://github.com/TDY2012)

Blockbench 拥有多种内置格式，可针对特定导出优化界面和工作流程。
此列表旨在概述每种格式启用的功能以及可以在何处使用它们。

|  | Java Block/Item | Bedrock Model | Bedrock Legacy | Modded Entity | OptiFine Entity | OptiFine Part | Generic Model | GeckoLib Model |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 游戏 |  |  |  |  |  |  |  |  |
| Minecraft: Java Edition | x |  |  | x | x | x |  | x¹ |
| Minecraft: Bedrock Edition |  | x | x |  |  |  |  |  |
| 其他 |  |  |  |  |  |  | x |  |
|  |  |  |  |  |  |  |  |  |
| **模型类型** |  |  |  |  |  |  |  |  |
| 方块模型 | x | x² |  | x |  |  |  | x³ |
| 物品模型 | x |  |  | x |  |  |  | x |
| 实体模型 |  | x | x | x | x |  |  | x |
| 盔甲模型 |  | x | x | x |  |  |  | x |
|  |  |  |  |  |  |  |  |  |
| **导出格式** |  |  |  |  |  |  |  |  |
| .json (java blockmodel) | x |  |  |  |  |  |  | x |
| .json (bedrock geo) |  | x | x |  |  |  |  | x |
| .json (bedrock animation) |  | x | x |  |  |  | x | x |
| .java |  |  |  | x |  |  |  |  |
| .jem |  |  |  |  | x |  |  |  |
| .jpm |  |  |  |  |  | x |  |  |
| .obj | x | x | x | x | x | x | x | x |
| .gltf | x | x | x | x | x | x | x | x |
| .bbmodel | x | x | x | x | x | x | x | x |
|  |  |  |  |  |  |  |  |  |
| **常规** |  |  |  |  |  |  |  |  |
| 尺寸限制（方块） | 3x3x3 | 无限 | 无限 | 无限 | 无限 | 无限 | 无限 | 无限 |
| 逐面 UV | x | x |  |  | x | x | x | x |
| 盒子 UV | x | x | x | x | x | x | x | x |
| UV 面旋转 | x |  |  |  |  |  | x |  |
| 父模型 | x |  |  |  |  |  |  |  |
| 不受限的立方体尺寸⁴ | x | x | x |  |  | x | x | x |
| 双面渲染 |  | x | x | x | x | x | x | x |
| 多纹理支持 | x |  |  |  |  |  | x |  |
|  |  |  |  |  |  |  |  |  |
| **旋转** |  |  |  |  |  |  |  |  |
| 骨骼旋转 |  | x | x | x | x | x | x | x |
| 单个立方体旋转 | x | x |  | x |  | x | x | x |
| 立方体轴向旋转 | 1 | 3 |  | 3 |  | 3 | 3 | 3 |
| 旋转角度限制 | 无限⁵ | 无限 | 无限 | 无限 | 无限 | 无限 | 无限 | 无限 |
|  |  |  |  |  |  |  |  |  |
| **动画** |  |  |  |  |  |  |  |  |
| 模型动画 |  | x | x | x | x⁶ |  | x | x |
| 纹理动画 | x | x | x |  |  |  |  |  |
| MoLang |  | x | x |  |  |  | x | x |
| 保持最后一帧 |  | x | x |  |  |  | x |  |
| 动画时间更新 |  | x | x |  |  |  | x |  |
| 混合权重 |  | x | x |  |  |  | x |  |
| Snowstorm 粒子渲染 |  | x | x |  |  |  |  | x |
| 声音/粒子/自定义关键帧 |  | x | x |  |  |  | x | x |

<a name="notes"></a>

### 注释

- ¹ 使用 GeckoLib 在 Minecraft 模组中运行 Blockbench 动画
- ² 实验性功能
- ³ 仅导出物品显示设置 json（用于控制物品在 GUI 和手中显示的外观）
- ⁴ 不支持无限立方体尺寸的模型，其立方体尺寸仅限整数，即 0、1、2 等。
- ⁵ 在 1.21.6 之前，限制为 22.5° 的倍数
- ⁶ Optifine 实体支持基于表达式的动画。需要 CEM Template Loader 插件才能在 Blockbench 中编辑和预览。文档
