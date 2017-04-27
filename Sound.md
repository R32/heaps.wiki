**Note: 最近的 commit 完全改动了声音方面的 API, 例如移除了 Worker 播放, 因此下边内容可能是过时的**

播放声音非常的简单:

```haxe
Res.mySound.play();
```

mySound 是一个 `hxd.res.Sound` 的实例，属于资源类型，由资源管理器自动将任意的 mp3, ogg, 或 wav 文件转换成统一的 Sound 类型以便于直接播放。资源自动转换规则（参看 [资源管理](https://github.com/r32/heaps/wiki/Resource-Management)）

> 注: 播放 ogg 需要 [haxelib stb_ogg_sound](https://github.com/shohei909/haxe_stb_ogg_sound) 支持


`hxd.res.Sound` 有如下方法和属性 :

* `.play(loop = false, volume = 1.0, ?channelGroup, ?soundGroup)` : 播放音乐，并返回一个 `hxd.snd.Channel` 对象。

* `.stop()` : 停止播放

* `.dispose()` : 停止播放，并使这个对象作废，这时对象将不再可用。

* `lastPlay` : Float 属性，表示最后一次调用 play 时的时间戳。（似乎没什么用处，因为 Channel 类的 currentTime 更适用）


&nbsp;
&nbsp;


对于 `hxd.snd.Channel`，则有如下属性和方法可用 :

* `loop` : 在当声音播放完成后是否再次重复

* `mute` :

* `volume`: 音量, 0~1.0

* `pause` : 可用于暂停音乐或从恢复播放

* `duration` : 音乐的播放时长, 以秒为单位。例如: 一首歌可能时长3分20秒

* `position` : 播放的当前位置, 以秒为单位。但播放结束后这值并不精准, 因此不适合来检测只否处于 playing 中

* `.stop()` : 停止播放

* `.fadeTo(volume: Float, time = 1.0, ?onFadeEnd: Void -> Void)` : 在指定的 time 秒内将声音平滑调整至 volume 指定的音量，如果 onFadeEnd 参数不为 null， 那么当调整完成后将调用这个方法。这个方法并不会停止播放。

* `.onEnd()` : 可重写。当声音播放完成后时将调用，如果 loop 值为 true, 则每次播放完都会调用。**注:** 主动调用 `stop()` 时不会触发 onEnd。

* `.queueSound(s: Sound)` :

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

参考 `hxd/snd/Convert` 可知你需要下载 lame 和 oggenc2 命令行工具用来处理音频格式转换.

* lame 用于将 wav 转换成 mp3
* oggenc2 用于将 wav 转换成 ogg
* 如果你使用 linux 或 cygwin 可以使用 `sox` 用于转换 mp3 到 ogg

&nbsp;
&nbsp;

### ~~使用 Worker 播放声音~~

**最新的版本已经移除了worker的播放, 因此后边的内容不需要再看了**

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


## 高级

这里描述一些较底层的原理。（不保证内容的正确性）

TODO: 感觉这个工作线程的播放设计得非常复杂，因为还要兼容正常播放，我不知道把这些写在这里是否合适。

> `hxd.Worker::isWorker == true` 表示当前是否处于工作线程，或者 **伪工作线程(debugPeer)** ,
> 因此你应该使用 `useWorker` 来检测是否为工作线程
>
> 对于开启工作线程模式的状态下，播放音乐时将在 “主线” 和 “分线” 分别建立一个同 ID 值的 Channel
>
> 但是即使没有开启工作线程，同样会建立了二个 Channel，它们各自存在于不同的 Worker(伪Worker)