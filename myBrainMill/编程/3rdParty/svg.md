# Qt SVG 的读写/绘制原理
## 读取（解析）：流式 XML → 轻量 DOM 树
核心入口是 QSvgHandler（私有实现），底层用 Qt 的 QXmlStreamReader 做拉模式（pull）流式解析，而不是一次性加载完整 DOM。

解析主循环在 qsvghandler.cpp 的 parse()，逐个读取 StartElement / EndElement / Characters 事件，并调用 startElement() 把每个 SVG 元素转换成对应的 C++ 节点对象。

构建出来的是一棵专用的轻量节点树，根是 QSvgTinyDocument（注意名字里的 "Tiny"，代表它只实现 SVG Tiny 子集）。节点体系：

结构节点：QSvgStructureNode / QSvgG / QSvgDefs / QSvgSwitch，维护子节点列表 m_renderers 和 m_scope（id → 节点，用于 use/url(#id) 引用解析）。

图形节点：QSvgPath / QSvgRect / QSvgEllipse / QSvgLine / QSvgPolygon / QSvgText / QSvgUse 等，每个都持有自己的几何数据（如 QPainterPath、QRectF）。

引用关系（`<use>`、渐变 `url(#...)`）在解析完成后的后处理阶段统一解析，见 resolveGradients() 和 resolveNodes()。
## 样式：内嵌的 CSS 子集解析
样式分两层：

style="" 属性和 presentation attributes（fill、stroke 等）直接解析成 QSvgStyle 属性对象；
`<style>` 里的 CSS 规则用 Qt 内置的 QCss::Parser 解析，通过 QSvgStyleSelector（继承自 QCss::StyleSelector）做选择器匹配，见 qsvghandler.cpp 的样式选择器。
CSS 支持是子集（这是与 librsvg 差异的重要来源之一）。

## 绘制：遍历节点树 → 委托给 QPainter
公开 API 是 QSvgRenderer，它的 render() 最终调用 QSvgTinyDocument::draw()：

先通过 mapSourceToTarget() 把 viewBox 逻辑坐标映射到目标矩形（scale + translate，建立 QPainter 的世界变换）；
设置默认 pen/brush，开启抗锯齿；
递归遍历 m_renderers，每个节点 applyStyle(p, states) → node->draw(p, states) → revertStyle(p, states)（进栈/出栈式地应用和还原样式）。
关键点：真正画图的是 QPainter。例如 QSvgPath::draw() 就是 p->drawPath(m_path)，QSvgEllipse::draw() 就是 p->drawEllipse(...)。所以 Qt SVG 自身不实现光栅化，只是把 SVG 图元映射成 QPainter 调用，由 Qt 的 paint engine（raster/OpenGL 等）完成实际像素输出，因此天然支持任意 QPaintDevice（widget、QImage、QOpenGLWidget、打印等）。

动画方面，QSvgRendererPrivate 用一个 QTimer 驱动，QSvgTinyDocument 记录起始时间 m_time，按时间算当前帧（见 currentFrame()），每次重绘重新遍历树。

## 写入：把 QPainter 命令"反向翻译"成 SVG 文本
写入用的是 QSvgGenerator，它本身是一个 QPaintDevice，内部是 QSvgPaintEngine（继承 QPaintEngine）。

思路是：你在普通 QPainter 上画图（drawPath、drawRect、drawText、渐变等），这个 paint engine 拦截所有绘制命令，把它们逐个转成 `<path>`、`<rect>`、`<text>`、`<linearGradient>` 等 XML 片段，攒在 header/defs/body 字符串里，最后拼成完整 SVG 文档写进 QIODevice。这样 Qt 应用里已有的绘图代码不用改，就能直接导出 SVG。
## qt的svg 与 librsvg 的区别


从代码里能直观看到"子集"这一点：qsvghandler.cpp 里可识别的元素基本就集中在 节点名表 那一小串——svg/g/defs/switch/circle/ellipse/image/line/path/polygon/polyline/rect/text/tspan/use 等，外加渐变、`<style>`、字体等，没有 filter/clipPath/marker 这些完整实现。而 librsvg 是面向完整 SVG 1.1/2.0 的。

| 维度 | Qt SVG（qtsvg） | librsvg |
| --- | --- | --- |
| 语言/库    | C++，Qt Core/Gui    | 历史 C（libxml2 + cairo），2.x 后核心用 Rust 重写    |
| XML 解析 | QXmlStreamReader 拉模式流式解析 | libxml2 的 DOM 解析 |
| 渲染后端 | QPainter（Qt 自绘栈，可走 raster/OpenGL） | cairo（以及 pango 做文本、libxml2） |
| 内部模型 | 专用轻量节点树（QSvgNode 体系） | 完整场景图/渲染树 |
| SVG 支持范围 | SVG Tiny 1.2 子集（类名就叫 QSvgTinyDocument） | SVG 1.1 / 2.0 大部分特性 |
| CSS 支持 | Qt 内置 CSS 解析器的子集 | 较完整的 CSS 支持 |
| 高级特性 | 基本不支持 filter、clipPath、marker、复杂 mask 等 | 支持 filter、mask、clipPath、marker 等 |
| 依赖 | 只依赖 Qt（方便集成） | 依赖 cairo/pango/libxml2（Rust 版打包进 glib 生态） |
| 定位 | 应用内嵌简单图标/矢量资源 | GNOME 桌面图标渲染的完整 SVG 引擎 |
一个很本质的架构区别：

Qt SVG 是"解析成 Qt 自己的轻量树 + 用 QPainter 现画"，每次 render() 都是即时遍历并光栅化；
librsvg 是"libxml2 建 DOM + cairo 建渲染对象"，两者都成熟，但 Qt 方案的优点是渲染结果天然进入 Qt 的绘制管线，无需跨库格式转换/像素拷贝。
## 性能对比
没有权威的统一 benchmark，但可以从架构推断出典型结论：

加载/解析（内存与耗时）

Qt SVG 用流式解析 + 专用轻量节点树，只保存渲染所需的最小信息，对简单图标/小型 SVG 通常更快、更省内存；
librsvg 走 libxml2 DOM 全量构建 + 完整场景图，功能更全，但内存占用和解析开销一般更高。
光栅化/渲染

两者最终都靠底层矢量引擎（QPainter vs cairo）。cairo 光栅化质量与性能都不错；QPainter 的 raster/OpenGL 引擎同样高效，且在 Qt 应用内复用同一渲染栈，避免跨库往返，还可用 QOpenGLWidget 等硬件加速。
对于复杂 SVG（大量 filter、mask、复杂 CSS、外部资源），Qt SVG 因功能缺失要么不支持、要么结果不完整，此时只能选 librsvg——这类场景比较性能没意义。
需要注意的 Qt SVG 开销点

每次 render() 都会重新遍历节点树并重新光栅化，没有内部像素缓存。高帧率动画或频繁重绘时，最好自己在调用侧缓存成 QPixmap/QImage。
样式应用是 applyStyle/revertStyle 的进栈出栈方式（见 QSvgTinyDocument::draw），每节点都会 save/restore 状态，深树会有一定开销。
一句话总结

原理上：Qt SVG = 「QXmlStreamReader 流式解析 → 专用 QSvgNode 轻量树 → 逐节点委托 QPainter 绘制」，写入则是「QSvgPaintEngine 把 QPainter 命令反向生成 SVG 文本」。
差异上：Qt SVG 是 Qt 生态内、面向 SVG Tiny 子集的轻量实现；librsvg 是依赖 cairo/libxml2 的完整 SVG 1.1/2.0 引擎。
性能上：简单图标/小 SVG，Qt SVG 加载更轻快；完整复杂 SVG 只有 librsvg 能正确处理。渲染速度两者量级接近，更多取决于 SVG 复杂度与缓存策略。
如果你有具体使用场景（比如要不要支持 filter、要不要离屏缓存、渲染目标是什么），我可以帮你判断该选哪个、以及如何在 Qt 侧做性能优化。

# OSG的svg插件
`\osgPlugins\svg`是 OSG 的一个**插件（ReaderWriter）**，注册了 `svg` 扩展名，让 `osgDB::readImageFile("xxx.svg")` 能把 SVG 文件直接读成一个 `osg::Image`（即一张 CPU 端位图，后续可挂成 `osg::Texture2D` 上 GPU）。

注册语句就是最后这行宏：
```cpp
REGISTER_OSGPLUGIN(SVG, ReaderWriterSVG)
```
## 入口：readImage
readImage负责把文件变成图像，步骤是：
1. 检查扩展名，不是 svg 就返回 `FILE_NOT_HANDLED`；
2. 用 `osgDB::findDataFile` 在数据路径里定位文件；
3. `rsvg_handle_new_from_file` 解析 SVG，`rsvg_handle_get_dimensions` 拿内在尺寸（即 SVG 自己声明的宽高）；
4. 解析 `options` 字符串，支持 `"256x256"` 这种 `宽x高` 覆盖尺寸；没写或解析失败就用 SVG 内在尺寸；
5. 调 createImage生成 `osg::Image`；
6. `g_object_unref(handle)` 释放 librsvg 句柄，`image->setFileName(file)` 记录来源，返回。
## 核心：createImage（原理重点）
精髓，逐行看：
**1. 尺寸修正**
```cpp
if (width < 128) width = 128;   // cairo 在 <128 时有伪影的 workaround
width  = osg::Image::computeNearestPowerOfTwo(width);
height = osg::Image::computeNearestPowerOfTwo(height);
```
把尺寸抬到最小 128，再向上取整到 2 的幂。后者是为了兼容**不支持 NPOT（非 2 次幂）纹理的老 GPU**。
**2. 分配 OSG 图像缓冲（关键的一步）**
```cpp
image->allocateImage(width, height, 1, GL_RGBA, GL_UNSIGNED_BYTE);
image->setPixelFormat(GL_BGRA);
```

- `allocateImage(GL_RGBA, ...)`：告诉 OSG 这张纹理的**内部格式**是 RGBA；
- `setPixelFormat(GL_BGRA)`：告诉 OSG 这块 **CPU 内存的字节排列是 B,G,R,A**。

**3. 让 Cairo 直接写进 OSG 的缓冲区（零拷贝）**

```cpp
cairo_surface_t *cairo_surface = cairo_image_surface_create_for_data(
    image->data(),                 // 直接用 osg::Image 的内存！
    CAIRO_FORMAT_ARGB32, width, height,
    image->getRowSizeInBytes());   // 行 stride 交给 Cairo
cairo_t *cr = cairo_create(cairo_surface);
```

这是整个文件最巧妙的地方：它**不申请中间缓冲**，而是把 `osg::Image` 自己 `data()` 的指针直接包成一个 Cairo 图像 surface，librsvg 画的时候就直接写进这块内存，省掉一次整图拷贝。

**4. 缩放并渲染**

```cpp
cairo_scale(cr, (float)width / dimensionData.width,
                (float)height / dimensionData.height);
rsvg_handle_render_cairo(handle, cr);
```

因为 SVG 是矢量图，内在尺寸可能和你要的像素尺寸不一样，所以先 `cairo_scale` 把 SVG 的坐标系拉伸到目标像素尺寸，再调 `rsvg_handle_render_cairo` 让 librsvg 把矢量内容画进这个 Cairo 上下文（也就是写进 OSG 的图像缓冲）。

**5. 垂直翻转**

```cpp
image->flipVertical();
```

Cairo 的像素**第 0 行在顶部（top-down）**，而 OpenGL 纹理坐标**原点在左下**，所以必须上下翻转一次，否则贴到 OSG 里图会上下颠倒。

## 几个关键的技术细节 / 坑

1. **格式的精确匹配**：`CAIRO_FORMAT_ARGB32` 在内存里（小端机器）就是一个 32 位整数，字节序恰好是 `B,G,R,A`，所以它和 `setPixelFormat(GL_BGRA)` 严丝合缝。如果这里写成 `GL_RGBA`，红蓝通道会互换。
    
2. **alpha 是预乘的（未处理）**：Cairo 的 ARGB32 是 premultiplied alpha，这个插件**没有**做我们之前聊到的 `unpremultiply`。结果是纹理带着预乘 alpha，若 OSG 里用默认混合函数，边缘可能出现色边/光晕。这是这个老插件的已知不足。
    
3. **2 次幂取整没有保持宽高比**：`width`/`height` 分别独立向上取整到 2 的幂，会导致图片被拉伸变形（SVG 内容在非等比的目标尺寸里被拉伸）。现代实现一般会用 `GL_TEXTURE_2D` 的 NPOT 支持或维护 `setImage` 的原尺寸 + 纹理坐标。
    
4. **几乎没有错误检查**：`rsvg_handle_new_from_file` 失败会返回 `NULL`，紧接着 `rsvg_handle_get_dimensions(NULL, ...)` 会崩；`allocateImage`/cairo 创建也没判空。生产使用需要补全。
    
5. **API 已过时**：`rsvg_handle_new_from_file`、`rsvg_cleanup`（析构里 [rsvg_cleanup](file:///D:/download/SrcBuild/librsvg-2.47.2/_osg_svg_tmp.cpp#L118-L120)）在新版 librsvg 里都已被 `rsvg_handle_new_from_gfile_sync` / `rsvg_handle_read_stream_sync` 取代。你本地这个 2.47.2 版本对应的正是那套新 API。
    

## 与之前讨论的流水线对照

之前说的 `librsvg → Cairo → 像素缓冲 → OSG 纹理`，这个文件对应关系是：

- **librsvg** = `rsvg_handle_new_from_file` + `rsvg_handle_render_cairo`；
- **Cairo** = `cairo_image_surface_create_for_data` + `cairo_scale`（栅格化 + 缩放）；
- **Pixmap/像素缓冲** = `osg::Image` 的 `data()`（这里直接复用了，没有独立的 Pixmap 环节）；
- **OSG 纹理** = 返回的 `osg::Image`，之后由 OSG 内部上传成 `osg::Texture2D`。

**一句话总结**：这个插件把一个 SVG 文件解析后，用 Cairo 以零拷贝方式栅格化进一块 `osg::Image` 的像素内存（BGRA/预乘 alpha），翻转行序后交给 OSG 当纹理用。
# librsvg
librsvg 把 SVG 最终绘制成一个 Cairo 绘图上下文（`cairo::Context` / C 里的 `cairo_t`），也就是 Cairo 的 2D 矢量绘图表面。它本身不直接产生某种图片文件，而是"画进"你提供的 Cairo surface 里。最终产物是什么，取决于你给它的是哪种 Cairo surface。

## 渲染的入口与链路

核心渲染函数都接收 `&cairo::Context` 参数：

- [render_document](file:///D:/download/SrcBuild/librsvg-2.47.2/rsvg_internals/src/handle.rs#L435-L444)：渲染整个文档到给定 viewport 的 Cairo 上下文
- [render_layer](file:///D:/download/SrcBuild/librsvg-2.47.2/rsvg_internals/src/handle.rs#L445-L482)：渲染某个 `<g>` 图层
- [render_element](file:///D:/download/SrcBuild/librsvg-2.47.2/rsvg_internals/src/handle.rs#L527-L559)：渲染单个元素

在 [render_layer](file:///D:/download/SrcBuild/librsvg-2.47.2/rsvg_internals/src/handle.rs#L466-L482) 里可以看到，它 `cr.save()` 之后创建 [DrawingCtx](file:///D:/download/SrcBuild/librsvg-2.47.2/rsvg_internals/src/drawing_ctx.rs#L90-L94)（其中持有 `cr: cairo::Context`），然后调用 `draw_node_from_stack` 遍历节点树逐个绘制，最后 `cr.restore()`。

也就是说，整个 SVG 文档（形状、路径、渐变、滤镜、文字等）最终都会被翻译成 **Cairo 的绘图命令**（move_to / line_to / curve_to / fill / stroke / clip 等），画到那个 Cairo 上下文中。

## 最终"东西"随 Cairo surface 后端而变

Cairo 是一个多后端的矢量绘图库，所以同一个 librsvg 可以输出成：

1. **位图（像素）** —— `cairo::ImageSurface`（ARGB32 / RGB24）。例如 [get_bbox_for_element](file:///D:/download/SrcBuild/librsvg-2.47.2/rsvg_internals/src/handle.rs#L487-L490) 就临时建了一个 1×1 的 `ImageSurface` 来做测量。
2. **PNG / GdkPixbuf** —— librsvg 自带的高层接口 [pixbuf_utils.rs](file:///D:/download/SrcBuild/librsvg-2.47.2/librsvg/pixbuf_utils.rs#L27-L50) 会先渲染到 `SharedImageSurface`，再逐像素转成 `GdkPixbuf`（最终可存成 PNG）。
3. **PDF** —— 用 Cairo 的 PDF surface。注意 [handle.rs](file:///D:/download/SrcBuild/librsvg-2.47.2/rsvg_internals/src/handle.rs#L26-L27) 里 `keep_image_data` 选项的注释明确提到：保留原始压缩图片数据正是为了"嵌入 Cairo PDF surface"时能用压缩数据而不是解压后的 RGB 缓冲。
4. **PostScript / SVG（重新序列化）** 等任何 Cairo 支持的后端。

## C API 层

对外暴露的 C 接口 [rsvg_handle_render_cairo](file:///D:/download/SrcBuild/librsvg-2.47.2/librsvg/c_api.rs#L743-L747) 等，本质也是拿到 `cairo_t*` 后转成 `cairo::Context` 调用内部渲染。并且渲染前会先 [check_cairo_context](file:///D:/download/SrcBuild/librsvg-2.47.2/librsvg/c_api.rs#L1488-L1501) 检查这个 cairo 上下文是否处于可用状态。

**总结一句**：librsvg 是"SVG → Cairo 绘图命令"的转换器，最终画到一个 Cairo surface 上；要得到 PNG/PDF/位图等具体格式，是你（调用方）决定给它的 Cairo surface 类型来决定的。

# 编译librsvg
osg340需要librsvg大于2.35，按照时间接近2015-08-12，
librsvg
https://github.com/GNOME/librsvg/tags?after=2.40.17
2.40.16 是2016.6.9 有msvc的sln，比较方便，c函数接口
2.40.8  是2015.2.28

|                               |        |     |                         |
| ----------------------------- | ------ | --- | ----------------------- |
| **glib-2.0**                  | 2.12.0 | 必需  | 基础对象/内存/字符串             |
| **gio-2.0**                   | 2.24.0 | 必需  | IO/流（含 gio-windows-2.0） |
| **gmodule-2.0 / gthread-2.0** | —      | 必需  | 模块/线程                   |
| **libxml-2.0**                | 2.7.0  | 必需  | 解析 SVG XML              |
| **cairo**                     | 1.2.0  | 必需  | 渲染后端（含 cairo-png）       |
| **pangocairo**                | 1.32.6 | 必需  | 文本排版                    |
| **gdk-pixbuf-2.0**            | 2.20   | 必需  | 像素缓冲 / loader           |
| **libcroco-0.6**              | 0.6.1  | 必需  | CSS 解析                  |

librsvg
├─ GLib / GIO / GObject / GModule / GThread
│    ├─ libffi          （GObject 闭包调用）
│    ├─ PCRE            （正则，README 要求 8.12+）
│    ├─ zlib            （压缩流）
│    └─ gettext(intl)   （i18n，MSVC 下 libintl 需单独提供）
├─ libxml2
│    ├─ zlib
│    └─ libiconv        （字符集转换）
├─ libcroco
│    ├─ GLib
│    └─ libxml2
├─ Cairo
│    ├─ pixman          （像素/位图核心）
│    ├─ freetype + fontconfig（字体）
│    ├─ zlib
│    └─ libpng
├─ Pango / PangoCairo
│    ├─ Cairo, GLib
│    ├─ harfbuzz        （OpenType 整形）
│    ├─ fontconfig + freetype
└─ gdk-pixbuf
     ├─ GLib/GIO
     ├─ libpng
     ├─ libjpeg(-turbo)
     └─ libtiff


1. libiconv
2. libxml2
3. gettext
4. PCRE（可选，GLib 需要）
5. GLib（GIO/GObject 随 GLib 一起构建）
6. libcroco
7. Cairo（先 pixman → freetype → fontconfig → Cairo）
8. Pango（先 harfbuzz）
9. gdk-pixbuf
10. ATK + GTK+3（**仅当**要编译 `rsvg-view-3` 查看器）
11. librsvg 本身

cairo
https://www.cairographics.org/releases/?C=M;O=A
1.14.2 2015.3.11
pixman
0.32.6 2014.7.5
64 位 MSVC 编译debug,release,release_with_debug_info构建到独立目录 在vsx64命令行中
`make -C pixman -f Makefile.win32 CFG=debug MMX=off`
`make -C pixman -f Makefile.win32 CFG=release MMX=off`
`make -C pixman -f Makefile.win32 CFG=release CFG_VAR=relwithdbg MMX=off CFLAGS=/Zi`
分别构建三套静态库，文件名都是`pixman-1.lib`
如果需要清除旧的构建
```
make -C pixman -f Makefile.win32 clean CFG=debug 
make -C pixman -f Makefile.win32 clean CFG=release 
make -C pixman -f Makefile.win32 clean CFG=release CFG_VAR=relwithdbg
```

libiconv
https://ftp.gnu.org/pub/gnu/libiconv/?C=M;O=A
1.14 2011.8.7
1.15 2017.2.2
无法用ms或nmake编译，只能用minGW
**MSYS2 UCRT64 终端**（双击 `C:\msys64\ucrt64.exe`
```
# Release 
mkdir -p build-release && (cd build-release && ../configure --prefix=/d/libiconv-install/release CFLAGS="-O2" && make -j$(nproc) && make install) 
# RelWithDebInfo（带调试信息的发布版） 
mkdir -p build-relwithdebinfo && (cd build-relwithdebinfo && ../configure --prefix=/d/libiconv-install/relwithdebinfo CFLAGS="-O2 -g" && make -j$(nproc) && make install) 
# Debug 
mkdir -p build-debug && (cd build-debug && ../configure --prefix=/d/libiconv-install/debug CFLAGS="-O0 -g -DDEBUG" && make -j$(nproc) && make install)
```
用 `dumpbin`+`lib.exe` 从 DLL 重新生成 `.lib`（或 `gendef`+`dlltool`）

libxml2
https://github.com/GNOME/libxml2/tags?after=CVE-2016-1834
2.9.3 2015.11.20
2.9.2 2014.10.16
直接用msvc编译64位的即可，依赖libiconv

PCRE
https://sourceforge.net/projects/pcre/files/pcre/8.35/
8.35 2014.4.8
8.36 2015.4.28
8.37 2015.4.28

gettext
https://ftp.gnu.org/pub/gnu/gettext/?C=M;O=A
0.19.4 2014.12.24
0.19.5 2015.7.10

glib
https://download.gnome.org/sources/glib/
2.40.2 2014.9.22
2.44.1 2015.5.13

GIO，GModule，GOBJECT，GTHREAD
是不是已经整合在glib里了

ffi
https://github.com/libffi/libffi/tags?after=v3.4.2
https://sourceware.org/pub/libffi/?C=M;O=A
3.2.1 2014.11.12
3.3 2019.11.23

libcroco
https://download.gnome.org/sources/libcroco/0.5/
0.6.9 2015.10.31

harfbuzz
https://github.com/harfbuzz/harfbuzz/releases?page=17
0.9.34 2014.8.3
1.3.0 2017

fontconfig
https://www.freedesktop.org/software/fontconfig/release/?C=M;O=A
2.11.91 2014.12.25

gdk-pixbuf
https://download.gnome.org/sources/gdk-pixbuf/2.30/?C=M&O=A
2.30.8 2014.5.27 

pango
https://download.gnome.org/sources/pango/?C=M&O=A
1.37.5 2015.9.14
1.36.8 2014.9.22

安装工具
https://sourceforge.net/projects/mingw-w64/files/mingw-w64/mingw-w64-release/mingw-w64-v4.0.5.tar.bz2/download

我需要编译librsvg2.40.16的debug和release_with_debug_info版本，x64，windows系统，我有msvc和minGW，你核实一下minGW的版本，msvc不需要你核实。优选构建dll吧。我已经下载了各个依赖的源码，解压缩到对应名字的文件夹了。
你来确认编译顺序，能不能编译，版本是否合适，给出每个库的构建方法。
汇总在一个表格，或者你以为的最好方式。有什么需要我做的，先说话，不要上来就搞脚本，搞命令，先问清楚。