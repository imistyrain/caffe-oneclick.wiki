## 一、安装依赖库
### 1.源码编译安装boost
boost1.67以后改了命名规则, brew里移除了boost-python@1.59，之前用brew install boost@1.59 boost-python@1.59已经无法安装。
首先下载boost1.59的源码，解压后命令行切换到解压后的目录下。
```
./bootstrap.sh
./b2
./b2 install
```
清理编译目录./b2 clean
如果以后需要换版本卸载的话./b2 install clean
python3.6的话需要传入python路径
```
export CPLUS_INCLUDE_PATH="$CPLUS_INCLUDE_PATH:/usr/local/Cellar/python@3.6/3.6.10/Frameworks/Python.framework/Versions/3.6/include/python3.6m"
./bootstrap.sh --with-python=/usr/local/bin/python3 --with-python-version=3.6 --with-python-root=/usr/local/Cellar/python@3.6/3.6.10
```
### 2.首先安装必须的依赖库
```
brew install -vd snappy leveldb gflags glog szip lmdb openblas
brew install hdf5 opencv@3
```
### 3.安装opencv并设置OpenCV路径: export OpenCV_DIR=/usr/local/Cellar/opencv@3/3.4.5_6
为了让pkg-config能找到opencv
```
ln -s /usr/local/Cellar/opencv@3/3.4.5/lib/pkgconfig/opencv.pc ./
```
### 4.安装python3.6
当前最新版python为3.7，但是很多还是用python3.6
```
brew install sashkab/python/python36
pip3.6 install -U pip setuptools
brew link python36 --force
```
Mac安装leveldb库
```
brew uninstall leveldb
brew install https://raw.githubusercontent.com/Homebrew/homebrew-core/86c8b39428a4e485e8afcc02f2e31da9d53007a0/Formula/leveldb.rb
pip install leveldb
```
## 二、克隆仓库
```
git clone https://github.com/BVLC/caffe.git
cd caffe
```
## 三、Makefile方式编译
```
cp Makefile.config.example Makefile.config
```
需要在Makefile.config里做一些调整
1.取消CPU_ONLY := 1前面的注释
2.取消OPENCV_VERSION := 3前面的注释
3.取消WITH_PYTHON_LAYER := 1
4.将BLAS改成open
BLAS := open
BLAS_INCLUDE := $(shell brew --prefix openblas)/include
BLAS_LIB := $(shell brew --prefix openblas)/lib
5.更改python解释器路径
```
PYTHON_LIB := /usr/lib改为
PYTHON_LIB := /usr/local/Cellar/python/2.7.9/Frameworks/Python.framework/Versions/2.7/lib/
PYTHON_INCLUDE +=/usr/local/Cellar/python@2/2.7.16/Frameworks/Python.framework/Headers \
    /usr/local/lib/python2.7/site-packages/numpy/core/include
PYTHON_LIB =/usr/local/Cellar/python@2/2.7.16/Frameworks/Python.framework/Versions/2.7/lib/
```
### 6.需要编译matlab版本的话
MATLAB_DIR := /Applications/MATLAB_R2017b.app
### 7.如果遇到找不到copytrainedlayers 符号之类的，可能是系统中已经安装了某个版本的caffe，将其卸载就好
### 8.如果遇到找不到VecLib的错误，在cmake/Moudles/FindvecLib.cmake里更改PATHS路径
```
find_path(vecLib_INCLUDE_DIR vecLib.h
DOC "vecLib include directory"
PATHS /System/Library/Frameworks/Accelerate.framework/Versions/Current/${__veclib_include_suffix}
/System/Library/${__veclib_include_suffix}
${CMAKE_XCODE_DEVELOPER_DIR}/Platforms/MacOSX.platform/Developer/SDKs/MacOSX.sdk/System/Library/Frameworks/Accelerate.framework/Versions/Current/Frameworks/vecLib.framework/Headers/
/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.14.sdk/System/Library/Frameworks/Accelerate.framework/Versions/Current/Frameworks/vecLib.framework/Headers/
NO_DEFAULT_PATH)
```
### 9.接下来make -j4, make install
```
make pycaffe
make install
```
四、CMake方式编译
将CMakelists.txt里的改成USE_LEVELDBOFF:  caffe_option(USE_LEVELDB "Build with levelDB" OFF)
不然在用python版预测时会报src/tcmalloc.cc:332] Attempt to free invalid pointer 0x7ffbdbe01bd0
Mac自带了一个python解释器，但是并没有安装numpy等必须的库，也不建议大家对它进行修改，但是CMake找的还是它，所以需要我们传入自己安装的python路径
```
cmake -DCMAKE_INSTALL_PREFIX=/usr/local/ -DPYTHON_LIBRARY=$(python-config --prefix)/lib/libpython2.7.dylib -DPYTHON_INCLUDE_DIR=$(python-config --prefix)/include/python2.7 ..
```
python3.6则用
```
cmake -DCMAKE_INSTALL_PREFIX=/usr/local/ -DPYTHON_LIBRARY=$(python3-config --prefix)/lib/libpython3.6.dylib -DPYTHON_INCLUDE_DIR=$(python3-config --prefix)/include/python3.6m ..
```
还会报"Undefined symbols for architecture x86_64: boost::python::detail::init_module(PyModuleDef&, void (*)())"的错，需重新编译boost-python
或者cmake .. 然后修改build里的CMakeCache.txt
PYTHON_LIBRARY:FILEPATH=/usr/local/Cellar/python@2/2.7.15_3/Frameworks/Python.framework/Versions/2.7/lib/libpython2.7.dylib
将matlab编译开关打开时
FindMatlabMex.cmake中在2014b 前加入 2017b
```
CMake Error at cmake/Utils.cmake:357 (message):
Logic error. Need to update cmake script
Call Stack (most recent call first):
matlab/CMakeLists.txt:38 (caffe_parse_linker_libs)
```
将 message(FATAL_ERROR "Logic error. Need to update cmake script")
改为 message(WARNING "Logic error. Need to update cmake script")
出现错误提示：Building with 'Xcode with Clang'.xcrun: error: SDK "macosx10.14.1" cannot be located，在Terminal中输入：
```
> sudo xcode-select --switch /Applications/Xcode.app/
```
附:
matlab2017b 下载安装教程, 百度网盘:https://pan.baidu.com/s/1EvYmj1lIZkV0bPCI0ZQHdA 密码:yn3x
## 参考
- [Mac10.13安装Caffe（众多坑解决版）](https://www.jianshu.com/p/0e5c4944f50c)
- [Caffe 安装错误记录及解决办法](https://gist.github.com/Coldmooon/1c81bfddb59a7a9e3c84)