# spec
https://docutils.sourceforge.io/docs/ref/rst/restructuredtext.html

# 编辑工具
vsCode ReText

# 发布工具
sphinx
https://www.sphinx-doc.org/zh-cn/master/usage/index.html

python下安装`pip install -U sphinx`

然后在希望工作的目录内，运行`sphinx-quickstart`，选择语言zh_CN，
这样将建立source和build两个目录，并在source下有一个index.rst文件
编辑index.rst，用文件名来插入顶级目录
然后在每个目录下新建那个文件名，并开始编辑即可。每个文件至少要有title，然后可以设置subtitle，section。可以交叉引用
然后运行`make html`就会在build文件夹下生成一个html文件夹，查看index.html即可

还没太看懂怎么从代码生成文档，估计是代码的注释要写的很好

[Sphinx + Read the Docs 从懵逼到入门 - 文章详情 (itpub.net)](https://z.itpub.net/article/detail/A330D3FEC5B63BEB1005AD0967DAA6D3)
[Sphinx和rst在科研笔记和学术博客中的高效用法 - 知乎 (zhihu.com)](https://zhuanlan.zhihu.com/p/143141024)

# spinx安装
[Installing Sphinx — Sphinx documentation (sphinx-doc.org)](https://www.sphinx-doc.org/en/master/usage/installation.html#installation-of-the-latest-development-release)
在powershell里面输入`pip install -U sphinx`
# 使用
包含`conf.py`的文件夹为源文件夹
在index.rst中添加目录的文件

```
usage/installation
usage/quickstart
```

然后新建文件夹usage，新建文件installation.rst和quickstart.rst，编辑两个文件的内容

在powershell中运行如下命令
`sphinx-build -M html "E:\work\testRestructedText\source" "E:\work\testRestructedText\build"`
即可生成html的帮助文档
中间有一些报错，

# 第三方编辑器
## vscode
python安装了linter的扩展`pip install doc8`，安装了docutils和spinx
vscode安装了reStructeredText的扩展，esbonio扩展，python扩展，
vscode打开spinx的folder，才能在rst文件的实时预览窗口中看到html效果

## ReText
### 安装
在命令行中`pip3 install ReText`
### 使用
在命令行中`python m ReText`
直接就可以预览rst，不需要spinx和docutils
但是这个只能编辑独立的一个rst文档，没办法做成带标签和导航的html网页
预览效果有限
编辑窗口和预览窗口不能同步拖动
选择编码为utf8时候导出html失败