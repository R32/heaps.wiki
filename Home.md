这个 WiKi 的源文档（英语）在: <https://github.com/ncannasse/heaps/wiki>

------

**Heaps** 是一个跨平台图形引擎用于高性能游戏，在桌面端和移动端都将使用 GPU 渲染。目前这个框架支持 HTML5 WebGL，Flash Stage3D，HashLink(OpenGL 的 Window桌面程序)。

> 移动端目前支持不太好, 只能是 Flash AIR 的形式, 虽然有 Lime 但是支持不太好!

Heaps 的 API 由下列顶层包（目录）组成:

- **`h2d`** : 用于 2D 显示（如: 2D 游戏或菜单界面）

- **`h3d`** : 用于展现 3D 模型

- **`hxd`** : 包含了跨平台的各种工具类， 如 Bitmaps, 资源智能提示及管理等等

- **`hxsl`**: 着色器实现

你可以从 [Getting Started](Getting-Started) 开始

注: 实际上这个引擎还有一个配套的[数据编辑器](https://github.com/ncannasse/castle),

