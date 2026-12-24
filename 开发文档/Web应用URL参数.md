# Web 应用 URL 参数

> 非官方简体中文翻译｜[原文](https://blockbench.net/wiki/docs/url-parameters/) · [返回目录](../README.md)
> 原文作者：[JannisX11](https://github.com/JannisX11)

URL 参数（也称为查询字符串）是在通过链接打开 [Blockbench web app](https://web.blockbench.net) 时可以传递的特定参数。它们可用于将 Blockbench 与其他应用集成，例如通过链接打开模型。

传递参数时，请确保使用 [encodeURIComponent](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent) 正确地对它们进行编码。

<a name="supported-parameters"></a>

## 支持的参数

<a name="files"></a>

### 文件

**参数**：`loadtype`、`loadname`、`loaddata`

你可以结合使用这些参数创建一个链接，在 Blockbench 中打开特定模型：

- loadtype (enum)：如何加载所提供的数据
  - json：将数据作为 JSON 加载
  - image：将数据作为图像加载到图像编辑器中
  - minecraft_skin：将图像作为 Minecraft 皮肤加载。这会打开常规的“新建皮肤”对话框，以便用户可以更改这些选项
- loadname：用于加载项目的文件名
- loaddata：项目数据，作为字符串化的 JSON，或用于图像的 base64 编码数据 URL

**示例**：

```
https://web.blockbench.net?loadtype=image&loadname=smiley&loaddata=data%3Aimage%2Fpng%3Bbase64%2CiVBORw0KGgoAAAANSUhEUgAAAAUAAAAFCAYAAACNbyblAAAAAXNSR0IArs4c6QAAADFJREFUGFdj/H+Z4b9amA7DrVVXGGA0I0iQAQ0wqmrq/AepggGQarBKEAMGQAqwagcAH0YYw0zbfWUAAAAASUVORK5CYII=
```

<a name="shared-models"></a>

### 共享模型

**参数**：`m`

从 Blockbench 内置的共享服务（File > Export > Share...）加载模型。

- m：模型的 ID

**示例**：（当你阅读本文时，此链接可能已过期）

```
https://web.blockbench.net?m=vsLdlR
```

<a name="plugins"></a>

### 插件

**参数**：`plugins`

打开时，提示用户安装某些插件。

- plugins：要安装的插件 ID。多个插件 ID 可以用逗号分隔。

**示例**：

```
https://web.blockbench.net?plugins=animation_sliders,plaster
```

<a name="sessions"></a>

### 会话

**参数**：`session`

可以提供活动编辑会话的会话令牌。这会提示用户加入指定的会话。

- session：会话令牌

**示例**：（并非已存在的会话）

```
https://web.blockbench.net?session=jx5elzheyzh00000
```

<a name="additional-data"></a>

### 附加数据

为了实现更深入的集成，可以将 Blockbench 原生不支持的附加查询参数添加到 URL 中。然后你可以使用自定义插件来相应地访问和处理它们。

查询参数值可以按如下方式访问：

```
Blockbench.queries['my-query']
```
