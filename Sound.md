在资源管理器的帮助下, 声音的播放非常简单:

```haxe
Res.mySound.play();
```

mySound 是一个 `hxd.res.Sound` 的实例，属于资源类型，由资源管理器自动将任意的 mp3, ogg, 或 wav 文件转换成统一的 Sound 类型以便于直接播放。资源自动转换规则（参看 [资源管理](Resource-Management)）

> 注: 播放 ogg 只支持 hashlink 平台或者使用 [haxelib stb_ogg_sound](https://github.com/shohei909/haxe_stb_ogg_sound)


`hxd.res.Sound` 有如下方法和属性 :

* `.play(loop = false, volume = 1.0, ?channelGroup, ?soundGroup)` : 播放音乐，并返回一个 `hxd.snd.Channel` 对象。

* `.stop()` : 停止播放

* `.dispose()` : 停止播放，并使这个对象作废，这时对象将不再可用。

* `lastPlay` : Float 属性，表示最后一次调用 play 时的时间戳。（似乎没什么用处，因为 Channel 类的 currentTime 更适用）


&nbsp;


实际上大多数情况下都是使用 Channel 来控制 Sound 的播放，因为 `.play()` 将返回一个 Chnanel 对象.


`hxd.snd.Channel`，的属性和方法大致如下 :

* `loop` : 在当声音播放完成后是否再次重复

* `mute` :

* `volume`: 音量, 0~1.0

* `pause` : 可用于暂停音乐或从恢复播放

* `duration` : 音乐的播放时长, 以秒为单位。例如: 一首歌可能时长3分20秒

* `position` : 播放的当前位置, 以秒为单位。但播放结束后这值并不精准, 因此不适合来检测只否处于 playing 中

* `.stop()` : 停止播放

* `.fadeTo(volume: Float, time = 1.0, ?onFadeEnd: Void -> Void)` : 在指定的 time 秒内将声音平滑调整至 volume 指定的音量，如果 onFadeEnd 参数不为 null， 那么当调整完成后将调用这个方法。这个方法并不会停止播放。

* `.onEnd()` : 可重写。当声音播放完成后时将调用，如果 loop 值为 true, 则每次播放完都会调用。**注:** 主动调用 `stop()` 时不会触发 onEnd。

  > Note: 一个短的 Sound 似乎会触发二次? 也许是个 Bug

* `.queueSound(s: Sound)` : 添加另一个声音到队列当当前 sound 播放完毕后会立即播放队中的下一个,
这个方法同样会触发 onEnd 事件.

  > note: 从 mp3 queue 到一个短的 wav 时有杂音, 但从 wav queue 到 mp3 则没问题.

* 如何检测处理 playing? 似乎可以通过检测 source 是否为 null, 这有一个问题就是在调用 .play() 之后的瞬间 source 的值同样是为 null.

#### NativeChannel

需要注意的是 NativeChannel 与 Channel 并没有继承的关系


#### SoundGroup & ChannelGroup


### 压缩 WAV 音乐

当选择以 “嵌入”（`hxd.Res.initEmbed`）的形式挂载资源时，你可以选择是否压缩音乐文件: 例

```js
hxd.Res.initEmbed({
    // [可选] 是否压缩 WAV 音乐文件
    compressSounds : false,

    // [可选] true 则将 wav 压缩成 mp3, false 则压缩成 ogg，
    // 注: 如果不存在 haxelib stb_ogg_sound 库的话, 则还是压缩成 mp3。
    compressAsMp3 : true
});
// 需要注意的是: 由于 initEmbed 是宏方法，因此它的参数不能是变量
```

> 注 : 将 wav 转换成 mp3 需要有 [lame](http://lame.sourceforge.net) 工具，并且 lame 在 `PATH`上。
> 将 wav 转换成 ogg 则需要 [oggenc2](http://www.rarewares.org/index.php) 工具。

&nbsp;
&nbsp;

### 工具

参考 `hxd/snd/Convert` 可知, 你需要下载 lame 和 oggenc2 命令行工具用来处理音频格式转换.

* lame 用于将 wav 转换成 mp3
* oggenc2 用于将 wav 转换成 ogg
* 如果你使用 linux 或 cygwin 可以使用 `sox` 用于转换 mp3 到 ogg

&nbsp;
&nbsp;


### 其它


heaps 更改了声音播放的底层, 任何可播放的音乐都必须自行解压提取出 PCM，因此一个音乐文件最后将被解压成:

```haxe
// 参考 hxd.snd.Data
samples: Int;        // 音乐文件 sample 的总数量
samplingRate : Int;  // 每 1 秒所包含的 sample 数量。例如这个值一般等于: 44100
sampleFormat: Enum;  // UI8, I16, F32,
channels: Int;       // 声道的数量

// 一个音乐的总播放时间 duration 的值为 samples / samplingRate
```

一个音乐文件一次性便解压提取出所有 PCM 数据，而非固定大小的 sample-buffer 形式


&nbsp;
&nbsp;

### ~~使用 Worker 播放声音~~

**最新的版本已经移除了worker的播放, 因此后边的内容已经是过时的**

这项功能目前 **只支持 flash**, 这是一个超赞的特性，因为它将播放开销转移到了工作进程。可参考下边示例来启用这个特性 :


```haxe
import hxd.Res;
import hxd.Key as K;

class Game extends hxd.App {
	override function update(dt:Float) {
		if (K.isPressed(K.SPACE)) {
		// 当你按下 space 键时 :)
			Res.myEffect.play();
		}
	}

	public static function main() {
		Res.initEmbed();
		// 在挂载资源后，尝试启动 Worker，如果返回 false 则表示主进程, 非 Worker
		if (!hxd.res.Sound.startWorker()) {
			new Game();
		}
	}
}
```

> 注 : (1) 如果你选择 PAK 的挂载方式，则必须打包成 AIR。
> (2) Flash Player 只支持以 initEmbed 的形式开启 Worker 播放，而远程加载 PAK 的方式 Worker 将取不到资源，而且资源挂载可能会冲突，如果你已经 initembed 了一些文件,就不能再切换到 pak 了。