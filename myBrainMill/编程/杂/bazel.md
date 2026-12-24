# 下载
https://github.com/bazelbuild/bazel/releases
# 安装
把重命名为bazel.exe，并把路径添加到PATH环境变量中
在cmd中输入`bazel version`就会输出bazel的版本号
有时候用9.x版本，有时候用7.x版本
# 使用
编译openfst的时候要下载一堆东西，
手动下载好，放在文件夹
编译openfst的一些exe和库和扩展，不编译test相关的
```
# 第1步：把 query 结果存到变量 
$targets = bazel query --noenable_bzlmod "kind('cc_library|cc_binary', //...)" 
# 第2步：用该变量去build 
bazel -c dbg build --noenable_bzlmod $targets
bazel -c opt build --noenable_bzlmod $targets
```
中途出了错误找不到libgen.h，这是unix的头文件，因此按照如下修改两个头文件
```
#ifdef _WIN32 
#include <cstring>
#ifndef OPENFST_WIN32_BASENAME_DEFINED 
#define OPENFST_WIN32_BASENAME_DEFINED 
static inline const char* basename(const char* path) 
{
 if (!path || !*path) 
  return "."; 
 const char* last_slash = strrchr(path, '/'); 
 const char* last_backslash = strrchr(path, '\\'); 
 const char* last = last_slash > last_backslash ? last_slash : last_backslash; 
 return last ? last + 1 : path; 
}
#endif
#else
 #include <libgen.h> 
#endif
```
修改nthbit.h
```
#include <fst/log.h> 
#ifdef _MSC_VER // ← 从这里开始加 
#include <intrin.h> 
#define __builtin_popcountll(x) __popcnt64(x) 
inline int __builtin_ctzll(uint64_t x) { 
 unsigned long index; 
 _BitScanForward64(&index, x); 
 return (int)index; 
} 
#endif // ← 加到这里 
#if defined(__BMI2__) // ← 原有代码继续
```
修改BUILD.bazel 大约第 761 行，`far` 的 `cc_library` 里加上 `srcs`
```
cc_library( 
name = "far", 
srcs = [ prefix_dir + "extensions/far/far.cc", ], 
hdrs = [ prefix_dir + "include/fst/extensions/far/compile-strings.h", ... ], 
includes = [prefix_dir + "include"], 
deps = [ ":far_base", ":fst", ], 
)
```