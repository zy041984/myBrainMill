## 问题描述
c++的exe ──── 需要 protobuf v3.15 
├── A.dll ── 需要 protobuf v3.20 
└── B.dll ── 需要 protobuf v4.25 
三个组件，三个 protobuf 版本，如何让程序正常运行？
## 回答
### 不可行的做法
只在exe文件夹中放一个protobuf.dll不行
因为Windows DLL 加载器以 DLL 文件名为 key 做缓存，同名 DLL 一个进程只加载一次。先到先得。
exe 启动
│
├── 1. Windows 加载 exe，发现需要 protobuf.dll
│ → 找到你目录下的 protobuf.dll（v3.15），加载进进程
│
├── 2. 加载 A.dll，发现也需要 protobuf.dll 
│ → Windows: "进程里已经有了，直接用" 
│ → A 拿到的是 v3.15，不是自己要的 v3.20 → 炸了
│
└── 3. 加载 B.dll，同上 → B 拿到的是 v3.15，不是自己要的 v4.25 → 炸了
### 差办法
把三个版本的protobuf编译为不同名字的dll，即编译时候加上版本名，使得`protobuf***.lib`中记录的`protobuf***.dll`就是不同名的dll文件。（编译之后为dll和lib文件重命名是不行的哦）
编译A和B的时候也要链接各自使用的`protobuf***.lib`。
然后文件夹中有exe，a.dll，b.dll，三个不同名字的`protobuf***.dll`
exe运行时候，进程空间内加载了三个不同名字的`protobuf***.dll`，即使dll中的函数同名，也不影响。
### 好办法
把三个版本的protobuf都编译为静态库lib，名字可以相同，但是存放在不同的文件夹。
编译A和B的dll时候，各自使用所需版本的protobuf。由于protobuf是静态的，则编译dll时会把protobuf的代码嵌入dll，运行exe时加载dll时候不再需要去文件夹中找protobuf。
### 为什么好办法可行
因为
第一，Windows DLL 静态链接的符号默认为**内部可见**（不导出），每个 DLL 内部的 protobuf 符号自成体系，互为孤立宇宙。
`dumpbin /EXPORTS A.dll`看不到任何`google::protobuf::*`符号，只看到你自己定义的导出函数
第二，protobuf是**无状态库**：
- 输入 → 序列化/反序列化 → 输出
- 没有全局单例
- 没有信号处理器
- 没有文件句柄共享
- 没有跨调用状态残留
多个副本同时存在不会互相干扰，进程空间内不会留下互相干扰的对象。
例如A和B的dll中定义的未导出同名全局变量，在进程中保存在各自的dll的内存中，不会互相干扰
但A和B的dll中定义了导出的同名全局变量，链接器可能把这两个同名的导出全局变量合并在一起，所以dll中不要导出全局变量
### 仍然需要注意的问题
即使符号是隔离的，跨 DLL 边界通过 protobuf 传递数据时，要注意：
在dll之间传递序列化后的字节流是没问题的
在dll之间传递protobuf对象指针会有问题，因为不同版本的protobuf对象的vtable布局不同
## 总结
三个不同版本的protobuf均编译为静态库。exe，A和B，这三个组件均用自己所需的`.lib`（静态库）形式编译。protobuf 代码嵌入各组件内部，运行时无 protobuf.dll 存在于磁盘，符号隔离互不干扰。注意：跨dll或exe边界只传serialized bytes，不传protobuf对象指针。

### 一个反例glog
第一
InitGoogleLogging 设计要求全进程只调一次。 如果 A.dll 和 B.dll 各自调用，glog 内部状态被破坏，行为不可预测。
第二
glog需要使用信号处理器，但是**一个进程只能有一套信号处理器。** 这是 OS 级别的限制，即使三个组件中都使用glog的静态库，也会出现下面情况
```
// A.dll 内部 
google::InitGoogleLogging("A"); // → 注册了 SIGSEGV 处理器，出错时写堆栈到 A 的日志文件 

// B.dll 内部 
google::InitGoogleLogging("B"); // → 也注册了 SIGSEGV 处理器，覆盖了 A 的 // → 进程崩溃时，堆栈只写到 B 的日志文件，A 的丢失
```
所以dll中如果要做日志，最好做成函数指针，用户想用spdlog，glog都可以
```
// 你的 SDK 头文件 
class MySdkLogger { 
public: 
virtual void OnInfo(const char* msg) = 0; 
virtual void OnError(const char* msg) = 0; 
};
```