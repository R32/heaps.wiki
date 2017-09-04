在显示文本之前，我们需要了解一些与字体相关的类：

 * **`h2d.Font`** 主字体类，用于给 `h2d.Text` 提供显示字体。这个类其实就是像是一个 tile 管理器，以字符作索引获取相应的 tile。

 * hxd.res.BitmapFont 表示位图字体文件（.png + .fnt），使用 [FontBuilder](https://github.com/andryblack/fontbuilder/downloads) 制做。

   > 实际上这个工具只得到 .png + .xml 文件，你需要手动将 .xml 改名为 .fnt 并全都放置于资源目录下，资源默认为根项目下的 res 文件夹，或通过 `-D resourcesPath=resPath` 定义的目录

 * `hxd.res.Font` 表示 ttf 字体文件。它通过 hxd.res.FontBuild 动态创建字体，即动态地创建一个 png32 图，并把文字画上去。

   > 不推荐使用动态创建字体的方式，而是应该尽量使用各种文字(BitmapFont)工具来创建


上边看上去非常的复杂，但其实获得 h2d.Font 实例非常简单，当你键入 `hxd.Res.` 时, IDE 将智能提示有哪些资源可用。

对于 BitmapFont，由于字体大小是固定的，因此不需要构建直接引用就好:

```haxe
var bft: h2d.Font = hxd.Res.some_bmp_font.toFont();
```

而对于 ttf 字体（hxd.res.Font）则必须要提供 `size` 参数，以及可选的 `options` 参数，建议查看 [`hxd.res.Font`](https://github.com/ncannasse/heaps/blob/master/hxd/res/Font.hx)

```haxe
var ttf = hxd.Res.my_ttf.build(12);
```

> 目前根据 ttf 字体动态创建 h2d.Font 只持 flash, js 和 haxelib lime

&nbsp;
&nbsp;


### h2d.Text

一个文本显示对象，它包含有以下常用的属性:

* `text: hxd.UString` : 需要显示的文本字符串

* `textColor: Int` : 字体颜色，如 `0xffffff`。

* `maxWidth: Int` : 最大显示宽度，如果你设置了这个值，那么当文本内容超过 `maxWidth` 时将会自动换行。如果这个值为 `null` 将不会自动换行。

  > h2d.Text 将会根据这个值自动处理 "英文单词" 的换行问题，但这对显示中文字体非常不友好。
  >
  > 自动换行的形式实际上与 `.splitText()` 返回的字符串是一样的。

* `letterSpacing/lineSpacing: Int` : 以像素为单位，表示字符之间隔与行间隔，它们的默认值由不同字体的 BitmapFont 定义。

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


### about FontBuilder

fontBuilder 生成的 BitmapFont 为 `.png + .xml` 文件，你需要手动修改 `.xml` 为 `.fnt`。

在 fontBuilder 中去掉 Smoothing 选项会使字体更新淅，并且由于只有纯白色，因此导出的 png 文件也更小


&nbsp;
&nbsp;


### for chinese font(关于中文字体)

首先你可能需要处理中文的正确换行，除非文字中没有空格。

1. 通过 `h2d.Text::calcTextWidth(CN_Text)` 计算文字显示后占用的真实宽度如果大于 `maxWidth`，那么你应该在正确的字符后边添加 `\n` 作为换行符

2. 预先处理，在需要换行的地方加 `\n` 换行（如果是 `BitmapFont` 你可以分析 `.fnt` 文件与 `maxWidth` 来自动计算）

3. 如果你能自已处理换行, 则不需要设置 maxWidth 或者将它设置为 null。


对于字体选择，可优先选择 “像素/点阵”字体，因为这种字体在缩放后仍然非常清淅。

* DroidSansFallback ,. 相对来说也很不错, 即使是 10 号字体,虽然有变型, **Free**

* 思源黑体,SourceHanSansK, 似乎 google 与 adobe 使用的名字不一样。 **Free**

  > 或许可以选 16 号的字体, 然后缩放 50% 这样比直接使用 8 号字体要清楚。

* Hippopo 美化版宋体(或北大中文论坛-超宋体), 8,10,11,12号点阵字体, [更多描述...](http://bbs.tgbus.com/thread-401219-1-1.html) ，基于 winXp 的宋体修改，**版权未知**

  > TTC字符（估计一些只能处理ttf的软件识别不了，对于 fontbuild 可以改扩展名即可）

* "明兰终"，估计只有 7*7 字体估计是作者自已点出来的

  > 详细说明在, <http://bbs.themex.net/forumdisplay.php?f=87> 字体可以百度到下载。
  > 使用 fontBuild 工具虽然选择的字号都是一样的，但出来的字比 Hippopo 小一号

* [wiki/List_of_CJK_fonts](https://en.wikipedia.org/wiki/List_of_CJK_fonts) 里面标明 [F] 的是可以免费商用的

* <http://zenozeng.github.io/Free-Chinese-Fonts/> 这个链接字体不少，但好像也没几个能用的.

