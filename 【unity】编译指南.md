Puerts采用`BSD 3-Clause`协议，允许开发者在自己的游戏或程序中魔改Puerts代码。

Puerts的核心源码包含C#和C++两部分。其中：
1. C#部分代码在Unity中可以很轻松地修改并生效。
2. 但C++部分如果要修改，就需要对C++代码进行重新编译，再将产物动态库/静态库重新放入Plugins目录下。

本篇指南将会描述如何修改Puerts Unity版本的C++源码。

### Puerts本身是怎么编译C++ Unity plugin的

Puerts采用`github action`进行自动化构建。因此，你可以很容易地在 .github/workflows/build_unity_plugins.yml 中找到编译 plugins 的步骤。

以 macos 为例。你可以在 build_unity_plugins.yml 中找到构建的几大步骤:
1. 下载v8/quickjs产物
```
- name: Download artifact
  uses: dawidd6/action-download-artifact@v2
    with:
      workflow: build_v8.yml
      name: v8_bin
      path: unity/native_src/
```
这个步骤会把另一条 github action workflow `build_v8` 的产物下载到`native_src`目录下。后续步骤将会用到它们。

2. 执行构建
```
- name: Build
  run: |
    cd unity/native_src
    sh ./make_osx.sh
```
这个`make_osx.sh`在执行的时候会调用`cmake`启动c++编译，最终在 `unity/native_src` 目录下生成build_osx_v8目录。里面包含着我们需要的构建产物：puerts.bundle。

### 本地构建
如果要本地构建puerts，你需要先准备好相关的构建编译工具，比如XCode、VisualStudio、CMake等，这部分内容在互联网上很容易能搜到，就不多表述了。

然后，只需要按照上述github action workflow的流程跑一遍即可。

其中，build_v8或者build_quickjs等js引擎后端可以在github项目首页的Actions tab里找到。（其中需要注意的是，因为github action页面的编排的问题，鼠标滚动的时候需要将鼠标放在页面比较边缘的位置）