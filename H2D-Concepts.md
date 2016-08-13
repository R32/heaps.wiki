在深入讨论 H2D 之前，我们将介始一些概念


**In-Memory Bitmap**
> 位图数据([h2d.BitmapData](https://github.com/ncannasse/heaps/blob/master/hxd/BitmapData.hx)) 存储于内存，你可以修改修改以及访问其中的某个像素，在 heaps 中显示这张图片先转换成 Texture(纹理)。

&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;

**Texture**
> 纹理([h3d.mat.Texture](https://github.com/ncannasse/heaps/blob/master/h3d/mat/Texture.hx)) 像素数据已经分配到显存，因此你不能访问或修改其中的某个像素，但是可以用于显示 2D 图片或 3D 模型

&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;

**Tile**
> 图贴([h2d.Tile](https://github.com/ncannasse/heaps/blob/master/h2d/Tile.hx))，属于 texture 的一部分。例如一个 256x256 大小的 texture 可能包含有多个图贴，如帧动画。图贴以像素为单位包含有坐标(x, y), 大小(width, height)以及支点位置(pivot position)(dx, dy)等属性

&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;

**Tile Pivot**
> 默认情况下支点位置位于 Tile 自身的左上角(0, 0)，支点位置可通过修改 dx, dy 值来改变。例如设置 pivot 为 (-tile.width, -tile.height) 后支点位置则在 Tile 自身的右下角。更改 pivot 将会影响到 sprite 的显示以及变形(如: 旋转)

&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;

**Sprite**
> [h2d.Sprite](https://github.com/ncannasse/heaps/blob/master/h2d/Sprite.hx) 是所有 2D 显示对象的基类。它包含有坐标(x, y), 缩放(scaleX, scaleY), 旋转角度(rotation)等等这些属性。它可以包含(addChild)其它的 sprite。
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;

**Scene**
> 场景([h2d.Scene](https://github.com/ncannasse/heaps/blob/master/h2d/Scene.hx))，一个特殊的 sprite 位于显示树的根部，在 hxd.App 类中可以通过属性 s2d 访问它。 你应该把需要显示的 sprite 添加到场景。场景同样可以处理交互事件，如 click, touch 以及键盘按键

&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;

**Bitmap Sprite**
>_A Bitmap sprite (represented by ) is a Sprite that allows you to display an unique Tile at the sprite position, such as in the previous example._
> 位图（[h2d.Bitmap](https://github.com/ncannasse/heaps/blob/master/h2d/Bitmap.hx)）是一个 sprite ，它允许在 sprite 的所在位置显示一个单独的 Tile 。如下边的示例

&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;

通过上边的介绍，让我们回到 Home 页中的示例,

```haxe
    class Main extends hxd.App {
        var bmp : h2d.Bitmap;
        override function init() {
            // 使用颜色值分配一个 Texture 并返回一个 100x100 大小的 Tile
            var tile = h2d.Tile.fromColor(0xFF0000, 100, 100);
            // 创建 Bitmap sprite, 将会显示这个 Tile
	    // 第二个参数表示创建后将添加到 2D 场景(s2d)
            bmp = new h2d.Bitmap(tile, s2d);
            // 修改 Bitmap sprite 的显示位置
            bmp.x = s2d.width * 0.5;
            bmp.y = s2d.height * 0.5;
        }

        // 这个方法在每一帧将会被调用
        override function update(dt:Float) {
            // 增加 Bitmap sprite 的旋转值, 每次　0.1　弧度
            bmp.rotation += 0.1;
        }

        static function main() {
            new Main();
        }
    }
```

通过更改 Tile 的支点我们可以很容易地创建一个绕着中心点旋转的图片:  将下边代码加入到 init 方法的最后

```haxe
    bmp.tile.dx = -50;
    bmp.tile.dy = -50;
```