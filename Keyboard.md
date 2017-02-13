由于名字可能会冲突，因此首先需要在 import 时改一个别名:

```haxe
import hxd.Key in K;
```

之后, 将这些检测方法放置于 `update` 函数内, 例:

```haxe
if (K.isDown(K.Q)) { }
if (K.isDown(K.DOWN)) { }
```

这个类非常简单，可自已参考下源码