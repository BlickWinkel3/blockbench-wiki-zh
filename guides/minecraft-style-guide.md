# Minecraft 风格指南

> 非官方简体中文翻译｜[原文](https://blockbench.net/wiki/guides/minecraft-style-guide/) · [返回目录](../README.md)
> 原文作者：[MasterianoX](https://github.com/MasterianoX)

这套指南涵盖了 Minecraft 美术风格（art style）的特性。它旨在帮助你创作能完美融入原版（vanilla）游戏的模型与纹理，并统一社区术语，以便给出更高效、更具建设性的反馈。请记住，并非所有提到的原则都普遍适用于非原版美术风格或与 Minecraft 无关的美术作品。如果你打算创作 Minecraft 美术作品，但对它的技术层面还不太熟悉，强烈建议先阅读 [Blockbench Overview & Tips](blockbench-overview-tips.md)。它包含了如何正确使用 Blockbench 并充分发挥其功能的材料。

<a name="modeling"></a>

## 建模（Modeling）

<a name="element-count"></a>

### 元素数量（Element Count）

Minecraft 的美术风格建立在简约（simplicity）之上。物体的整体形状应由模型来定义，而大部分细节则由纹理来表现。应始终以尽可能少的元素数量来准确描绘物体为目标。不过，简化形状也不应过度，以致于物体变得无法辨认。

<a name="shape-depiction"></a>

### 形状表现（Shape Depiction）

因此，需要避免把斜面与曲线表现为阶梯。相反，旋转一个元素来形成斜面是更好的做法。在许多 Minecraft 模型中都能找到旋转过的元素，但旋转的使用需要有其合理性。例如，为了让相邻元素拼成一条曲线而旋转它们，并不符合 Minecraft 的美学。

![Rotations](../assets/images/wiki/guides/minecraft_style_guide/rotations.png)

球形或圆柱形的物体会被转化为单个元素。这一原则的例子在游戏中随处可见（木桶、蛋糕、原木、砂轮、南瓜、西瓜、可可豆……）。

![Round Shapes](../assets/images/wiki/guides/minecraft_style_guide/round_shapes.png)

Minecraft 模型会利用平面（plane，即只有 2 个面的元素）和透明度（transparency），而且常常二者并用。物体的小部分可以用一个较大的元素来表现，通过让某些像素刻意地完全透明来实现。在 Minecraft 的美术风格中，这种方案比使用许多小元素来表现同一物体或物体的某些部分更可取。

![Planes](../assets/images/wiki/guides/minecraft_style_guide/planes.png)

<a name="uv-mapping"></a>

### UV 映射（UV Mapping）

UV 贴图定义了纹理如何应用到模型上。在 Minecraft 中，纹理上的一个像素对应模型上的一个像素（即 Blockbench 中的 1 个缩放单位）。非常重要的一点是，像素比例在模型上也要保持不变，也就是说纹理不能被压扁或拉伸。

![UV Ratio](../assets/images/wiki/guides/minecraft_style_guide/uv_ratio.png)

在逐面 UV 映射（per-face UV mapping）中，Blockbench 提供了自动 UV（Auto UV）功能，它能正确地缩放每个面的映射。

![Auto UV](../assets/images/wiki/guides/minecraft_style_guide/auto_uv.png)

在盒式 UV 映射（box UV mapping）中，元素的贴图会被自动展开，默认适用于所有面。在下面的图片中，你可以看到一个展开后的 UV 贴图示例（蓝色 = 北、黄色 = 南、粉色 = 西、绿色 = 东、白色 = 顶、灰色 = 底）。北通常位于前方（例如，角色面部或橱柜门所在的位置）。

![Box UV](../assets/images/wiki/guides/minecraft_style_guide/box_uv.png)

<a name="mixels"></a>

### 混分辨率（Mixels）

正如像素（pixels）是图像元素（pix + el）一样，mixels 是混合分辨率（resolutions）的元素，无论是 2D 还是 3D。大多数低规格美术（low-spec art，即刻意限制像素数的美术）会完全避免 mixels。Minecraft 美术一般而言不允许出现 mixels（一个显著的例外是某些模型上略微膨胀的元素）。模型上的 mixels 表现为小于 1px（即 Blockbench 中 1 个缩放单位）的元素，或者过度膨胀的元素。

![Model Mixels](../assets/images/wiki/guides/minecraft_style_guide/model_mixels.png)

<a name="size-proportions"></a>

### 尺寸与比例（Size & Proportions）

一个 Minecraft 方块的尺寸是 16x16x16 像素，代表 1m³，也就是说单个像素长 6.25cm。这个比例应被考虑在内，但它并不总是适用。小物体能被辨认出来优先于严格按比例缩放（例如，蜜蜂如果严格按比例的话，将不得不小于 1px）。

此外，游戏自身比例中的功能性可能无法直接从现实中照搬。最重要的例子就是玩家模型。它明显比普通人类更魁梧，因此玩家会与之互动的物体在创作时应牢记这一点。

![Human Proportions](../assets/images/wiki/guides/minecraft_style_guide/human_proportions.png)

与任何艺术形式一样，改变模型某些部分的比例会影响用户对被描绘对象及其功能的解读。例如，小身体上的大脑袋能让角色显得可爱，而夸大的躯干和手臂则暗示力量。

![Character Proportions](../assets/images/wiki/guides/minecraft_style_guide/golem_proportions.png)

<a name="texturing"></a>

## 纹理绘制（Texturing）

<a name="hsv"></a>

### HSV

色相（Hue）是由波长决定的颜色族（例如，棕色归入红色或橙色，海蓝宝石色归入蓝色等）。它可以被理解为彩虹光谱上的一个点。其范围是 0°-360°（彩虹环绕成一个圆）。

饱和度（Saturation）是颜色强度，即某一色相的存在程度。饱和度越高，色相越强。其范围是 0-100（位于水平轴上）。

明度（Value）是颜色的亮度。明度值越高，颜色越亮。其范围是 0-100（位于垂直轴上）。

![HSV](../assets/images/wiki/guides/minecraft_style_guide/hsv.png)

<a name="color-ramps-palettes"></a>

### 色阶与调色板（Color Ramps & Palettes）

色阶（color ramp）是按亮度排列的单一颜色的所有色度的队列。调色板（color palette）是一个纹理文件中使用的所有色阶的集合。最好从中间调（midtone）开始创建色阶。从那里开始，建议只创建一个阴影和一个高光，并应用基础明暗。之后，可以添加更多色度。

在色度之间改变色相、饱和度和明度被称为偏移（shifting，即色相偏移、饱和度偏移、明度偏移）。保持各色度之间的步长均衡是很重要的。

直线色阶（straight ramp）是一种其所有色度只在明度（亮度）上有所不同的色阶。直线色阶非常容易创建，但由于其沉闷的外观而常常不被使用，不过它们也适合某些材质和颜色。在下面的图片中，左侧是直线色阶，右侧是色相偏移色阶。

![Hue Shifting](../assets/images/wiki/guides/minecraft_style_guide/hue_shifting.png)

<a name="shading"></a>

### 明暗（Shading）

在像素画中，因而也在 Minecraft 美术中，放置像素需要经过深思熟虑。为了实现这一点，使用刻意受限的调色板和一套没有平滑度的工具（铅笔、形状工具、油漆桶和橡皮擦）是必要的。材质属性需要被清晰地定义。

抗锯齿（Anti-aliasing 或 AA）是一种通过边界上放置不同颜色的像素来手动平滑形状之间过渡的方法。左边的鸡蛋包含 AA，右边的不包含。

![Anti-Aliasing](../assets/images/wiki/guides/minecraft_style_guide/anti_aliasing.png)

抖动（Dithering）是一种通过以某种模式交错排列两个像素簇的像素来过渡它们的方法。棋盘格抖动（checkered dithering）是最常见的类型。

![Dithering](../assets/images/wiki/guides/minecraft_style_guide/dithering.png)

使用画笔会产生噪点的纹理。噪点不会给纹理增加任何信息，在最坏的情况下，会让纹理在没有上下文时无法辨认。

![Noisy Texture](../assets/images/wiki/guides/minecraft_style_guide/noisy_texture.png)

明暗处理可能以许多方式走向错误的方向，而且往往是无意中造成的。条带（Banding），从最广义上讲，是像素从最亮到最暗依次排列成序列的一种瑕疵（artifact），无论是以直线（又称粗线 fat lines 或粗像素 fat pixels）、斜线（又称阶梯条带 staircase banding）还是以拐角（又称抱团 hugging）的形式。需要避免它的原因是，它会暴露像素网格、分散观者视线，并使形状被错误地表现。条带通常出现在艺术家试图创建抗锯齿，或者难以在表面上分配色度的时候。

![Banding](../assets/images/wiki/guides/minecraft_style_guide/banding.png)

枕头明暗（Pillow shading）是一种类似条带的瑕疵，艺术家以同心方式从最暗到最亮应用色度，试图以某种方式覆盖表面。

![Pillow Shading](../assets/images/wiki/guides/minecraft_style_guide/pillow_shading.png)

煎饼明暗（Pancake shading）是一种把高光放在表面一侧、阴影放在相反一侧的瑕疵。它无视了表面的形状。

![Pancake Shading](../assets/images/wiki/guides/minecraft_style_guide/pancake_shading.png)

不必要的抖动（Unnecessary dithering）以不同形式出现，最基本的是在过渡开始处过度使用抖动，覆盖了过多的表面区域。其他情况是根本不需要抖动，或者在纹理内部使用得不一致（随机地、只在某些地方使用）。

![Unnecessary Dithering](../assets/images/wiki/guides/minecraft_style_guide/unnecessary_dithering.png)

纹理上的 mixels 只有在艺术家刻意放大纹理并在其上继续绘制时才会出现。这么做通常是为了添加更多细节。如果在 16x16 分辨率下没有空间容纳额外细节，那么要么需要重新评估整个纹理，要么该细节是不必要的。分辨率冲突的元素会让纹理显得失衡且缺乏吸引力。它通常看起来像是被错误地放大或缩小了。

![Texture Mixels](../assets/images/wiki/guides/minecraft_style_guide/texture_mixels.png)

<a name="lines-shapes"></a>

### 线条与形状（Lines & Shapes）

锯齿（Jaggies）是像素画中由于线条/边缘未经打磨或缺少抗锯齿而出现的形状（无意的拐角）。直线需要有一致的步长，这样才不会显得未经打磨。这与对角线的几何性质有关。曲线也可能包含锯齿，通常表现为拐角或对角线（本意是表现圆形形状）。

![Jaggies](../assets/images/wiki/guides/minecraft_style_guide/jaggies.png)

<a name="item-textures"></a>

### 物品纹理（Item Textures）

所有绘制的物品都在 16x16 的网格内。

1. 先用中间调绘制物品的形状。给它一个明显更暗的轮廓线。
1. 添加一个高光和一个阴影。物品纹理的明暗处理将光源想象为来自左上角。相应地给轮廓线做明暗。
1. 添加调色板的其余部分（更多高光和阴影）。
1. 添加表面属性。在这个例子中，物品是半透明且光滑的。在其他情况下，属性可能是粗糙、裂纹、褶皱、污渍……

![Item Creation](../assets/images/wiki/guides/minecraft_style_guide/item_creation.png)

<a name="block-textures"></a>

### 方块纹理（Block Textures）

方块纹理既要独自看起来好看，也要在彼此相邻摆放时好看。将多个同种方块彼此相邻摆放被称为平铺（tiling）。如果纹理的一部分明显重复，暴露了平铺的图案，这被称为平铺瑕疵（tiling artifact），需要加以修正。

Blockbench 可以用来直接制作方块纹理（在 Paint 模式下），也可以仅作为外部图像编辑器所创建纹理的实时 3D 预览。预览平铺效果的最佳方式是创建一堵 3x3 的方块墙。

在做过多明暗处理之前检查平铺是很重要的。一个只有两三种色度的早期纹理版本就足够了。检查平铺后，你可以继续做明暗，但在做明暗的过程中仍要定期检查平铺。

![Block Tiling](../assets/images/wiki/guides/minecraft_style_guide/block_tiling.png)

<a name="entity-textures"></a>

### 实体纹理（Entity Textures）

实体纹理使用盒式 UV 映射，并遵循一套特殊的纹理绘制准则。实体的顶部和前部需要比底部和后部更亮。这既适用于逐个面做明暗，也适用于各个面之间相对明暗的处理（例如，顶面会明显比底面更亮）。

1. 生成纹理模板以使纹理绘制过程更轻松。Blockbench 也会自动映射元素。
1. 勾画颜色分布，添加一个阴影和一个高光。
1. 向调色板添加更多色度。
1. 通过编辑某些色度簇的相对位置来定义材质。去除前面步骤中的条带和任何其他明暗瑕疵。

![Entity Creation](../assets/images/wiki/guides/minecraft_style_guide/entity_creation.png)
