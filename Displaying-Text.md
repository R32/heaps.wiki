首先需要了解一些概念就是所有文字，都是通过先制做 bitmap font, 之后再像图片一样显示这些字体。

> 将文字制成图片或许会有版权的问题，因为这属于嵌入字体。

### h2d.Font

一个 tile 文字管理器, 通过 heaps 的资源管理器你能很容易地创建它, 你只需要将制做好的字体放在项目根目录的 `res` 目录下就可以了（或通过 `-D resourcesPath=dir` 指定）

```hx
var defaultFont = hxd.res.DefaultFont.get();  // 这是 heaps 自带的英文字符字体。
var myfont = hxd.Res.myfont.toFont();         // 由资源管理器自动处理
```

* [FontBuilder](https://github.com/andryblack/fontbuilder/downloads) 没人发布新的 release 版本，只能下载那个旧的。 导出后需要手动修改 xml 后缀名为 .fnt

* [在线制做 (flash 应用)](http://kvazars.com/littera/)


&nbsp;
&nbsp;

### h2d.Text

一个最简单文本显示对象, 先描述几个属性或方法：

* `maxWidth: Int` : 最大的显示宽度，如果设置了这个值，那么当文本内容超过 `maxWidth` 时将会自动换行。如果这个值为 `null` 将不会自动换行。

  > h2d.Text 将会根据这个值自动处理 "英文单词" 的换行问题，但对中文字体自动换行就有点不太好用了。
  >
  > 自动换行的形式实际上与 `.splitText()` 返回的字符串是一样的。

* `letterSpacing/lineSpacing: Int` : 以像素为单位，表示字符之间隔与行间隔，它们的默认值由不同字体的 BitmapFont 定义。

* `dropShadow: {dx : Float, dy : Float, color : Int, alpha : Float}` : 字体阴影特效，dx, dy 表示偏移坐标。非常实用的效果。

* `textWidth/textHeight: Int` : 文本所占用的实际宽/高的像素大小，只读

下边是一个简单的示例:

```haxe
var ft: h2d.Font = hxd.res.DefaultFont.get(); // 这是 heaps 自带的一个英文字体。

var tf = new h2d.Text(font, s2d);

// 文字阴影效果
tf.dropShadow = { dx : 3, dy : 3, color : 0xFF0000, alpha : 0.8 };

tf.text = "hello heaps!";
```

更多细节，可参考源码或 API...


&nbsp;
&nbsp;

### h2d.TextInput

各功能非常完美，支持 selection, undo/redo。 注: 目前还不支持 copy/paste 功能。

在 hldx 或 hlsdl 桌面平台(只测试了windows)都能正常响应 IME 事件并正确地输入中文, 但 flash 和 h5 还不能响应 IME 事件。

> 也许得使用一个源生的 input 组件覆盖在上边？因为 h5 的 compositionend 相关的事件好像不用用在 canvas 元素上。
>
> 而 flash 的话, flash air 手机是不支持 IME 事件的。


* `backgroundColor`: 必须得设置其透明值, 例如: 0x80ff0000, 这个属性来自 Interactive, 一般情况下用来测试事件响应的区域。

&nbsp;
&nbsp;


### 关于中文字体

首先你可能需要处理中文的正确换行，因为自动换行时，英文如果单词断了，会把单词换行, 而中文是没有空格，有时会把整个句子自动换行。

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

