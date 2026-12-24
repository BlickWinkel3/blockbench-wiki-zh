# Utils（工具函数）

> 非官方简体中文翻译｜[原文](https://blockbench.net/wiki/docs/utility/) · [返回目录](../README.md)

Blockbench 自带大量自定义工具函数，让开发者的工作更加轻松。

<a name="general-things"></a>

## 通用功能

<a name="condition-condition-booleanfunctionundefined-context-object"></a>

#### Condition( condition: Boolean/Function/undefined , context: Object)

如果条件成立则返回 true。条件可以是

- 简单的布尔值
- 返回值的函数
- 如果条件为 undefined，则返回 true

<a name="oneliner-data-object"></a>

#### oneLiner( data: Object )

用作对象的包装器，告知 JSON 导出器将整个 Object 打印到一行。

<a name="guid"></a>

#### guid()

生成一个 uuid。示例：`df818b11-0785-2753-599a-95d6818ed846`

<a name="isuuid-uuid-string"></a>

#### isUUID( uuid: String )

如果 `uuid` 确实是一个 UUID 则返回 true。

<a name="bbuid-length-number"></a>

#### bbuid( length: Number )

使用给定的 `length` 和字符 a-zA-Z0-9 返回一个短的随机唯一标识符。

<a name="autostringify-object-object"></a>

#### autoStringify( object: Object )

使用 Blockbench 自定义的 JSON 编译器将 `object` 编译为 JSON 字符串，并考虑压缩输出设置。

<a name="pathtoname-path-string-extension-string"></a>

#### pathToName( path: String, extension: String )

将文件路径 `path` 转换为对应的文件名；当 extension 设为 true 时包含文件扩展名。

<a name="pathtoextension-path-string"></a>

#### pathToExtension( path: String )

返回文件路径或名称的扩展名。

<a name="libraries"></a>

## 库

<a name="dom-manipulation"></a>

### DOM 操作

[jQuery](https://api.jquery.com) 可作为与 DOM 交互的简便方式。请注意，原生 DOM 操作函数通常比 jQuery 更快。一般来说，推荐使用原生函数或 vue 组件而非 jQuery。

<a name="colors"></a>

### 颜色

Blockbench 使用 [Spectrum](https://bgrins.github.io/spectrum/) 作为颜色选择器，并使用 [tinycolor](https://github.com/bgrins/TinyColor) 作为颜色处理和转换库。

<a name="_3d-editor"></a>

### 3D 编辑器

THREE.JS 用于显示和处理 3D 预览。更多信息请阅读 [three.js 文档](https://threejs.org/docs/)。

<a name="math"></a>

## 数学

<a name="mathradtodeg-rad"></a>

#### Math.radToDeg( rad )

将弧度转换为角度

<a name="mathdegtorad-deg"></a>

#### Math.degToRad( deg )

将角度转换为弧度

<a name="mathroundto-number-digits"></a>

#### Math.roundTo( number, digits )

将数字 `number` 四舍五入到 `digits` 位小数。

<a name="mathlerp-a-b-m"></a>

#### Math.lerp( a, b, m )

使用 `lerp`（介于 0 和 1 之间）在值 `a` 和 `b` 之间进行线性插值

<a name="mathisbetween-n-a-b"></a>

#### Math.isBetween( n, a, b )

如果 `n` 介于 `a` 和 `b` 之间则返回 true。

<a name="mathtrimdeg-deg"></a>

#### Math.trimDeg( deg )

将给定的角度数值规整为 -180 到 180 之间的标准化值。

<a name="mathispoweroftwo-x"></a>

#### Math.isPowerOfTwo( x )

如果 `x` 是 2 的幂则返回 true。

<a name="mathrandomab-a-b"></a>

#### Math.randomab( a, b )

返回 `a` 和 `b` 之间的随机数

<a name="mathclamp-n-a-b"></a>

#### Math.clamp( n, a, b )

将数字 `n` 限制在 `a` 和 `b` 之间（含端点）的数值。

<a name="matharemultiples-a-b"></a>

#### Math.areMultiples( a, b )

如果 `a` 是 `b` 的倍数，或反之亦然，则返回 true。

<a name="trimfloatnumber-n"></a>

#### trimFloatNumber( n )

将给定的浮点数规整为可读格式，最多四舍五入到 4 位小数，以避免诸如 `1.59999999` 这样的值

<a name="getaxisnumber-letter-string"></a>

#### getAxisNumber( letter: String )

将轴字母（`x, y, z`）转换为轴编号（`0, 1, 2`）

<a name="getaxisletter-number-number"></a>

#### getAxisLetter( number: Number )

将轴编号（`0, 1, 2`）转换为轴字母（`x, y, z`）

<a name="dates"></a>

## 日期

<a name="dategetdatearray"></a>

#### Date.getDateArray()

以 `[d, m, yyyy]` 格式返回 `Date` 日期的数组

<a name="dategetdatestring"></a>

#### Date.getDateString()

以 `"dd.mm.yyyy"` 格式返回 `Date` 日期的字符串

<a name="datedayofyear"></a>

#### Date.dayOfYear()

返回一年中的第几天

<a name="array"></a>

## 数组

<a name="arraysafepush-item-any"></a>

#### Array.safePush( item: Any )

仅当 `item` 尚未在数组中时，才将其压入 `Array`。

<a name="arrayequals-array-array"></a>

#### Array.equals( array: Array )

检查 `Array` 与 `array` 是否具有相同内容。

<a name="arrayremove-item-any"></a>

#### Array.remove( item: Any )

从 `Array` 中移除 `item`

<a name="arrayempty"></a>

#### Array.empty()

清空数组

<a name="arraypurge"></a>

#### Array.purge()

清空数组，同时为 VueJS 更新它

<a name="arrayfindinarray-key-string-value-any"></a>

#### Array.findInArray( key: String, value: Any )

通过查找 `key: value` 匹配来在数组中查找对象

<a name="arraylast"></a>

#### Array.last()

返回数组的最后一项

<a name="arraypositiveitems"></a>

#### Array.positiveItems()

返回数组中真值项的数量。

<a name="arrayallequal-value-any"></a>

#### Array.allEqual( value: Any )

如果数组中的所有项都等于 `value`，则返回 true。

<a name="arrayrandom"></a>

#### Array.random()

返回数组中的一个随机项。

<a name="arrayforeachreverse-callback-function"></a>

#### Array.forEachReverse( callback: Function )

从末尾开始，对列表中的每一项运行函数 `callback`。
