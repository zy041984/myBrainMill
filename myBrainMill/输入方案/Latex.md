# 基础概念
TeX：是一个由美国计算机科学家唐纳德（Donald Ervin Knuth）编写的排版软件，它提供了一种基本的排版机制。TeX本身只能生成DVI文件（Device Independent File），这是一种与设备无关的排版描述文件，通常需要借助其它软件将其转换为PDF格式以便查看。
同时也是该引擎使用的标记语言（Markup Lang）的名称

LaTeX：它是基于TeX的一个宏包，提供了一整套的宏定义，使作者可以排版更复杂的文档，如论文、报告和书籍等。LaTeX基于TeX，每一个LaTeX命令最终都会被解释成一个或多个TeX命令。LaTeX提供了不同于TeX的格式，称为LaTeX格式。使用LaTeX，作者只需关心文章的内容结构，而格式则由LaTeX自动处理。

TeX系统生成的文件是dvi格式，虽然可以用其他程序将其转换为例如pdf等更为常见的格式，但是毕竟不方便。为了解决这个问题，Hàn Thế Thành 博士在他的博士论文中提出了pdfTeX这个对TeX引擎的扩展。二者最主要的差别就是pdfTeX直接输出pdf格式文档，而TeX引擎则输出dvi格式的文档。

pdfLaTeX：它是LaTeX的一个实现，它集成LaTeX的排版引擎，并将LaTeX格式转换为PDF文件。

xeLaTeX：它是LaTeX的另一个实现，它同样可以将LaTeX代码转换为PDF文件。xeLaTeX的主要优势在于它能更好地支持Unicode字符和现代字体。它允许直接使用操作系统中的字体，而不仅仅是TeX标准字体。它非常适合处理中文、日文和韩文等非拉丁字符的文档。

**总结：**  
●TeX：最初的排版程序，只能生成DVI文件。  
●LaTeX：建立在TeX之上的一个宏包，提供了一套方便的排版命令。  
●pdfLaTeX：是LaTeX一个实现，可直接生成PDF文件。  
●xeLaTeX：是LaTeX另一个实现，但提供更好的Unicode支持和现代字体支持。  
●LuaTeX：TeX 语言的一个完整的有扩展的实现。LuaTeX支持Unicode、系统字体和内嵌语言扩展，能直接输出PDF格式文件，也可以仍然输出 DVI 格式。

## 核心宏包极其稳定，基本「冻结」，不用担心

LaTeX 生态有个跟普通软件完全不同的原则：**「一旦发布的接口，就不再改变」**。为了让你十年前写的文档今天重新编译结果一致，核心宏包的语法和默认行为常年不动，新功能只通过「新增命令」加入，从不改老命令。
不要用那些很依赖外部程序的宏包，比如svg宏包，它还依赖别的。
不要换引擎，XeLaTex不要换为其他pdfLaTex之类的就可以
Tex发行版不要从MikTex换来换去
就能保证tex文件生成的pdf基本稳定
# 下载
在镜像网站https://mirrors.ustc.edu.cn/下载了mikTex
# 安装
安装路径不要用空格
# 程序
MikTex console是配置管理程序
# vscode
## 插件latex workshop
https://github.com/James-Yu/LaTeX-Workshop
这里有说明
https://zhuanlan.zhihu.com/p/108095566  vscode+latex
https://zhuanlan.zhihu.com/p/521649367  latex简介，给了些模板，beamer
https://zhuanlan.zhihu.com/p/2019347434095006007  VS Code + LaTex + SumatraPDF
[关于 · 一份其实很短的 LaTeX 入门文档 · 看云](https://www.kancloud.cn/thinkphp/latex/41802)

宏包 graph用，tikz还有wysiwyg编辑器 qtikz，ktikz挺不错，很多复杂的图 用inkscape或者geogebra 输出成tikz latex文件，再用tikzmark改改很舒服
[https://github.com/haiiliin/PGFManual-zh-cn](https://github.com/haiiliin/PGFManual-zh-cn)  PGF/TikZ官方手册的中文翻译

对程序进行屏幕截图，希望在上面加一些箭头，文字，红框。再把这个图片放到latex里面。

## vscode的插件设置
在vscode中输入`ctrl+逗号`，打开设置菜单，用json形式打开，添加以下json
```
	"latex-workshop.latex.autoBuild.run":"never",
    "latex-workshop.showContextMenu":true,
    "latex-workshop.intellisense.package.enabled": true,
    "latex-workshop.message.error.show":false,
    "latex-workshop.message.warning.show":false,
    "latex-workshop.latex.tools":[
        {
            "name":"xelatex",
            "command":"xelatex",
            "args":["-synctex=1","-interaction=nonstopmode","-file-line-error","%DOCFILE%"]
        },
        {
            "name":"pdflatex",
            "command":"pdflatex",
            "args":["-synctex=1","-interaction=nonstopmode","-file-line-error","%DOCFILE%"]
        },
        {
            "name": "latexmk",
            "command": "latexmk",
            "args": [
                "-synctex=1",
                "-interaction=nonstopmode",
                "-file-line-error",
                "-pdf",
                "-outdir=%OUTDIR%",
                "%DOCFILE%"
            ]
        },
        {
            "name": "bibtex",
            "command": "bibtex",
            "args": [
                "%DOCFILE%"
            ]
        }
    ],
    "latex-workshop.latex.recipes":[
        {
            "name": "XeLaTex",
            "tools": [
                "xelatex"
            ]
        },
        {
            "name": "PDFLaTex",
            "tools": [
                "pdflatex"
            ]
        },
        {
            "name": "latexmk",
            "tools": [
                "latexmk"
            ]
        },
        {
            "name": "latexmk (latexmkrc)",
            "tools": [
                "latexmk_rconly"
            ]
        },
        {
            "name": "latexmk (lualatex)",
            "tools": [
                "lualatexmk"
            ]
        },
        {
            "name": "latexmk (xelatex)",
            "tools": [
                "xelatexmk"
            ]
        },
        {
            "name": "pdflatex -> bibtex -> pdflatex * 2",
            "tools": [
                "pdflatex",
                "bibtex",
                "pdflatex",
                "pdflatex"
            ]
        },
        {
            "name": "Compile Rnw files",
            "tools": [
                "rnw2tex",
                "latexmk"
            ]
        },
        {
            "name": "Compile Jnw files",
            "tools": [
                "jnw2tex",
                "latexmk"
            ]
        },
        {
            "name": "Compile Pnw files",
            "tools": [
                "pnw2tex",
                "latexmk"
            ]
        },
        {
            "name": "tectonic",
            "tools": [
                "tectonic"
            ]
        }
    ],
    "latex-workshop.latex.clean.fileTypes": [
        "*.aux",
        "*.bbl",
        "*.blg",
        "*.idx",
        "*.ind",
        "*.lof",
        "*.lot",
        "*.out",
        "*.toc",
        "*.acn",
        "*.acr",
        "*.alg",
        "*.glg",
        "*.glo",
        "*.gls",
        "*.ist",
        "*.fls",
        "*.log",
        "*.fdb_latexmk"
    ],
    "latex-workshop.latex.autoClean.run": "onFailed",
    "latex-workshop.latex.recipe.default": "lastUsed",
    "latex-workshop.view.pdf.internal.synctex.keybinding": "double-click",
    "latex-workshop.view.pdf.viewer": "external",
    "latex-workshop.view.pdf.ref.viewer":"auto",
    "latex-workshop.view.pdf.external.viewer.command": "D:/SumatraPDF-3.4.6-64.exe", // 注意修改路径
    "latex-workshop.view.pdf.external.viewer.args": [
        "%PDF%"
    ],
    "latex-workshop.view.pdf.external.synctex.command": "D:/SumatraPDF-3.4.6-64.exe", // 注意修改路径
    "latex-workshop.view.pdf.external.synctex.args": [
        "-forward-search",
        "%TEX%",
        "%LINE%",
        "-reuse-instance",
        "-inverse-search",
        "\"C:/Program Files/Microsoft VS Code/Code.exe\" \"C:/Program Files/Microsoft VS Code/5264f2156c/resources/app/out/cli.js\" -r -g \"%f:%l\"", // 注意修改路径
        "%PDF%"
    ]
```
大概作用就是编译时的参数，使用外部的SumatraPDF来预览
## SumatraPDF的设置
反向跳转，即在pdf中点击文本，vscode中就能跳转到对应文本，需要在sumatraPDF中设置反向跳转的命令行
`"C:\Program Files\Microsoft VS Code\bin\code.cmd" -r -g "%f:%l"`
## 开始latex
可以下载一个模板，或者新建一个文件夹，在其中新建一个tex源文件。
在vscode中点击ctrl+alt+B编译，过程中可能会下载宏包
在插件中编译为pdf，在外部工具sumatraPDF预览，预览pdf时候，双击pdf的某个位置可以跳回vscode
# 语法
觉得不用学了，trae都能搞定
# 工作流
latex终于搞得文本差不多了，各种页眉页脚目录标题正文都搞好了。还没有搞过公式和引用。但是觉得依赖宏包是吧，宏包不能变来变去

图片分析来去，还是把大的图先统一在inkscape中缩放到宽度13厘米，A4能放得下，不用再缩小。然后添加文字画箭头，在inkscape中导出为300dpi的png或pdf。最终图片的宽度尺寸保证13厘米，在latex和docx中不用再缩放图片，这样图片中的文字就是你想要的字号。
latex直接外链png或pdf文件，编译的pdf包含图片内容，不再需要源png文件了。如果编译时使用inkscape导出的pdf图片，在构建的pdf中图片仍然是矢量的，文字可选。latex中导入pdf的选项是scale=1.0即无缩放
docx最好插入png图片，不再需要源png文件了。如果搞外链，某个文件改名改地址，那docx中就显示红叉了。而且docx插入png图片按固定尺寸13厘米，不要让docx自动根据dpi计算厘米，inkscape导出的dpi信息不准

rst里面直接写png文件，固定宽度13厘米

md里面直接写png文件，但宽度不好控制

主要是inkscape导出的png的dpi不对，这个不好弄。后来发现eddx也能导出pdf矢量和png，而且png的dpi是对的，在eddx里面写文字画箭头更简单一些

所以在eddx里面，把软件的截图大小按照厘米设置为宽度13厘米，然后绘制箭头和文本，把文本框缩到最小，把全部内容移到最左上。然后导出矢量pdf和png，导出png的时候设置dpi为300