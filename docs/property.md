# Property（属性）

> 非官方简体中文翻译｜[原文](https://blockbench.net/wiki/docs/property/) · [返回目录](../README.md)

Property（属性）用于动态地为与撤销（undo）相关的现有类分配属性。
使用属性的优点包括：

- 属性的值会由 Undo（撤销）系统正确处理
- 属性会被存储到 .bbmodel 文件中，并从中加载
- 复制粘贴或复制对象时，属性也会被复制

以下类支持属性：

- ModelProject
- Group
- Cube
- Locator
- Face
- Texture
- Animation
- Keyframe
- KeyframeDataPoint

<a name="new-property-target-type-name-options"></a>

### new Property( target, type, name, options )

在目标类上创建新的属性

- target: Class 目标类
- type: String 数据类型，可为以下之一：
  - string 字符串
  - molang Molang 值，同时支持字符串和数字。还会在类上创建一个访问器属性（<name>_string），将该值作为字符串返回
  - number 数字
  - boolean 布尔值
  - array 数组
  - vector 三维向量
  - vector2 二维向量
- name: String 属性的名称/键
- options: Object 可选的附加设置
  - default: Any 默认属性值
  - merge: Function 自定义合并函数
  - reset: Function 自定义重置函数
  - merge_validation: Function 在合并前验证值
  - condition: ConditionResolvable 使用此属性的条件
  - exposed: Boolean 属性是否对用户可见。目前适用于项目设置（Project 对话框）和关键帧数据点属性（keyframe 面板）
  - options: Object 使用提供的选项将字符串输入转换为下拉选择输入。目前仅适用于项目设置

<a name="example"></a>

#### 示例

```
// Creates a simple property named 'rotation' on faces
new Property(Face, 'number', 'rotation');

// Creates a property named 'cullface' on faces that is validated against a list of possible values
let valid_cullfaces = ['north', 'south', 'east', 'west', 'up', 'down', ''];
new Property(Face, 'string', 'cullface', {
    merge_validation: val => valid_cullfaces.includes(val)
});
```

<a name="propertydelete"></a>

#### Property#delete()

删除该属性

<a name="propertymerge-instance-data"></a>

#### Property#merge( instance, data )

将 `data` 中的属性值合并到目标类 `instance` 实例上的属性中。

<a name="propertycopy-instance-target"></a>

#### Property#copy( instance, target )

删除该属性

<a name="propertyreset-instances"></a>

#### Property#reset( instances )

将给定 `instance` 上的属性重置为默认值。
