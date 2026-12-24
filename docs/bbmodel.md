# .bbmodel 文件格式

> 非官方简体中文翻译｜[原文](https://blockbench.net/wiki/docs/bbmodel/) · [返回目录](../README.md)
> 原文作者：[JannisX11](https://github.com/JannisX11)

Blockbench 使用 .bbmodel 文件格式将项目保存为文件。本页旨在描述该格式，并概述如何在技术层面与这些文件进行交互。

<a name="overview"></a>

## 概述（Overview）

.bbmodel 文件基于 JSON。但这并不意味着它们与其他类型的 JSON 文件兼容。该格式的确切规范如下所列。

该格式主要旨在作为一种内部格式来保存 Blockbench 项目。如果你希望创建一个能与 Blockbench 协同工作的模型加载器或类似系统，通常建议通过 Blockbench 插件创建一个单独的自定义格式，而不是依赖 bbmodel 文件。
然而，在某些情况下，直接处理 .bbmodel 文件是有意义的。

<a name="format-changes"></a>

## 格式变更（Format changes）

.bbmodel 文件在未来可能会发生破坏性变更（breaking changes）。因此，建议在规划时对此有所准备。每个 bbmodel 文件都包含一个格式版本（format version）字段，可用于识别并处理这些变更。
以下部分描述了该格式中近期的破坏性变更：

请注意，新增内容和非破坏性变更不会在本页列出。这包括已添加到格式中、但不影响格式其余部分运作的新功能。

- [5.0](https://blockbench.net/wiki/docs/bbmodel#_50)随 Blockbench 5.0 发布，2025 年 10 月 12 日
  - 组（Groups）和大纲（outliner）层级现在保存为独立的字段。"groups" 现在保存组，大纲层级保存在 "outliner" 中，不包含任何组数据：
`"groups": [...],
"outliner": [
    {
        "uuid": "0396ecb8-33d8-ca4a-d1d2-d756c50123ae",
        "isOpen": true,
        "children": [
            {
                "uuid": "b147a4cf-3f58-9e94-8f4c-b7b0657c3c56",
                "isOpen": true,
                "children": ["36d606d8-1baa-08f0-e4e6-f70f2f2e3657", "7594f374-dece-aa7b-e553-4dca3c243b1f"]
            }
        ]
    }
]
`
  - 关键帧值的方向已被修正。对于位置关键帧，值在 X 轴上被反转；对于旋转，值在 X 轴和 Y 轴上被反转。从这个版本开始，不再如此。
- [4.10](https://blockbench.net/wiki/docs/bbmodel#_410)随 Blockbench 4.10 发布，2024 年 5 月 9 日
  - 修复了相对纹理路径的一个问题。相对路径过去是相对于 .bbmodel 文件的，仿佛它是一个目录；现在它们被正确地保存为相对于 .bbmodel 文件所在的目录。
  - "name" 字段现在会被忽略，并在项目是从文件加载时被覆盖为 .bbmodel 文件名。
  - 修复了具有默认纹理的格式中的纹理问题。若纹理未被显式分配给某个面，则不再逐面指定纹理。
- [4.9](https://blockbench.net/wiki/docs/bbmodel#_49)随 Blockbench 4.9 发布，2023 年 12 月 2 日
  - 在通用模型以及其他通过 per_texture_uv_size 功能启用它的格式中，UV 尺寸现在按纹理设置，而不是全局设置。
旧格式：`    "resolution": {
        "width": 16,
        "height": 16
    }
`新格式（按纹理）：`        "uv_width": 16,
        "uv_height": 16,
`

<a name="format-documentation"></a>

## 格式文档（Format documentation）

目前尚无该 JSON 格式的完整规范。要理解它，建议查看示例 .bbmodel 文件并检查 Blockbench 源代码：[js/formats/bbmodel.js](https://github.com/JannisX11/blockbench/blob/master/js/formats/bbmodel.js)
