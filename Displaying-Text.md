在显示文本之前，我们需要了解一些与字体相关的类：

 * h2d.Font 主要的文字类，用于给 h2d.Text 提供显示字体，这个类其实就是像是一个 tile 管理器，以字符作索引获取相应的 tile。

 * hxd.res.BitmapFont 表示资源文件夹下的位图字体文件（.png + .fnt），使用 [FontBuilder](https://github.com/andryblack/fontbuilder/downloads) 制做。

   > 实际上这个工具只得到 .png + .xml 文件，你需要手动将 .xml 改名为 .fnt 并全都放置于资源目录下，资源默认为根项目下的 res 文件夹，或通过 `-D resourcesPath=resPath` 定义的目录

 * hxd.res.Font 表示资源文件夹下的 ttf 字体文件。它通过 hxd.res.FontBuild 动态创建字体，即动态地创建一个 png32 图，并把这个文件画上去。

   > 个人注：不推荐使用动态创建字体的方式。


上边看上去非常的复杂，但其实获得 h2d.Font 实例非常简单:

```haxe
// 无论 some_font 是 res.BitmapFont 或者是 res.Font 都一样
var ft: h2d.Font = hxd.Res.some_font.toFont();
```

&nbsp;
&nbsp;
&nbsp;


### h2d.Text

一个文本显示对象，它包含有以下常用的字段:

* `text: hxd.UString` : 需要显示的文本字符串

* `textColor: Int` : 字体颜色，如 `0xffffff`。

* `maxWidth: Int` : 最大显示宽度，如果你设置了这个值，那么当文本内容超过 `maxWidth` 时将会自动换行。如果这个值为 `null` 将不会自动换行。

  > h2d.Text 将会根据这个值自动处理 "英文单词" 的换行问题，但这对显示中文字体非常不友好。
  >
  > 自动换行的形式实际上与 `.splitText` 返回的字符串是一样的。

* `letterSpacing/lineSpacing: Int` : 以像素为单位，表示字符之间隔与行间隔，它们的默认值由不同字体的 BitmapFont 定义，有时候是 1 有时候为 0 或者其它值。

* `dropShadow: {dx : Float, dy : Float, color : Int, alpha : Float}` : 字体阴影特效，dx, dy 表示偏移坐标。非常实用的效果。

* `textWidth/textHeight: Int` : 文本所占用的实际宽/高的像素大小，只读

下边是一个简单的示例:

```haxe
var ft: h2d.Font = hxd.Res.some_font.toFont();

var tf = new h2d.Text(font, s2d);

// 文字阴影效果
tf.dropShadow = { dx : 3, dy : 3, color : 0xFF0000, alpha : 0.8 };

tf.text = "hello heaps!";
```

更多细节，可参考源码或 API...


&nbsp;
&nbsp;
&nbsp;


------


### for chinese font(关于中文字体)

首先你可能需要处理中文的正确换行，除非文字中没有空格。

1. 通过 `h2d.Text::calcTextWidth(CN_Text)` 计算文字显示后占用的真实宽度如果大于 `maxWidth`，那么你应该在正确的字符后边添加 `\n` 作为换行符

2. 预先处理，在需要换行的地方加 `\n` 换行（如果是 `BitmapFont` 你可以分析 `.fnt` 文件与 `maxWidth` 来自动计算）

3. 如果你能自已处理换行, 则不要设置 maxWidth 的值，让这个值为 null


对于字体选择，可优先选择 “像素/点阵”字体，因为这种字体在缩放后仍然非常清淅。

* (**推荐**) Hippopo 美化版宋体(或北大中文论坛-超宋体), 8,10,11,12号点阵字体, [更多描述...](http://bbs.tgbus.com/thread-401219-1-1.html)

  - TTC字符（估计一些只能处理ttf的软件识别不了,对于 fontbuild 可以改扩展名即可）,  版权情况未知, 它是由修改了 winXP 宋体而来,

* [zpix](https://github.com/SolidZORO/zpix-pixel-font) 12号点阵字体, 商业项目需要购买授权, 导出10号字体时不如 DroidSansFallback,但标点符号比它清楚

* 微软系统自带的 mingliu 字体，8号字， 未测试

* DroidSansFallback ,Free. 相对来说也很不错, 即使是 10 号字体,虽然有变型, 但可以接受,

* 幼圆, 当导出为 10 号字体时就是英文字符分散得太开.英文字符及字母表现也不太好

* 华文细黑(STXihei), 10号字体不错, 标点符号也显示得非常清楚,字体较 Droid 稍长(这是简体中文版 Microsoft Office 一起分发的字体)




