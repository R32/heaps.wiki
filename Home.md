这个 WiKi 的源文档（英语）在: <https://github.com/ncannasse/heaps/wiki>

------

**Heaps** 是一个跨平台图形引擎用于高性能游戏，在桌面端和移动端都将使用 GPU 渲染。目前这个框架支持 HTML5 WebGL，Flash Stage3D，原生手机(iOS 和 Android)，以及桌面平台的 OpenGL。

Heaps 的 API 由下列顶层包（目录）组成:

- **`h2d`** : 用于 2D 显示（如: 2D 游戏或菜单界面）
- **`h3d`** : 用于展现 3D 模型
- **`hxd`** : 包含了跨平台的各种工具类， 如 Bitmaps, 资源智能提示及管理等等
- **`hxsl`**: 着色器实现

### Getting Started

使用 Heaps 你需要:

* haxe 3.2+, 建议下载 [git 版本](http://build.haxe.org)

* 使用 haxelib 安装. 如 `haxelib git heaps https://github.com/ncannasse/heaps.git`

  > 可以先 `git clone https://github.com/ncannasse/heaps.git PATH/TO --depth=1 ` 到本地
  >
  > 然后 `haxelib dev heaps PATH/TO`


&nbsp;
&nbsp;
&nbsp;


尝试运行下边这个示例：`haxe main Main -lib heaps -js test.js`

```haxe
    class Main extends hxd.App {
        var bmp : h2d.Bitmap;

        override function init() {
            var tile = h2d.Tile.fromColor(0xFF0000, 100, 100);
            bmp = new h2d.Bitmap(tile, s2d);
            bmp.x = s2d.width * 0.5;
            bmp.y = s2d.height * 0.5;
        }

        override function update(dt:Float) {
            bmp.rotation += 0.1;
        }

        static function main() {
            new Main();
        }
    }
```

&nbsp;
&nbsp;
&nbsp;

* 如果你想将上边示例编译为 javascript 用于 html5
  - 需要一个 html 文件并使用 `<script type="text/javascript" src="test.js"></script>` 添加编译后的文件。
  - html 文件内需要放置 `<canvas id="webgl"></canvas>`, 注意 id 值必须为 "webgl"

* 对于 flash, 最低要求 11.8 版本（实际上一些滤镜或着色器要求 16.0 以上）


你可以在 samples 目录下找到更多的示例. [samples directory](https://github.com/ncannasse/heaps/tree/master/samples).
