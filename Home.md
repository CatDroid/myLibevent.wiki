Welcome to the myLibevent wiki!
1. 在ubuntu上使用 
2. libevent版本是 libevent-2.0.22-stable
3. g++和clang++都可以编译通过
4. 编译前设置好环境变量 gcc/clang/g++/clang++找到头文件的路径 运行时和编译时库路径
```
  export LD_LIBRARY_PATH=/home/cat/libevent-2.0.22-stable/install/lib
  export LIBRARY_PATH=/home/cat/libevent-2.0.22-stable/install/lib
  export C_INCLUDE_PATH=/home/cat/libevent-2.0.22-stable/install/include
  export CPLUS_INCLUDE_PATH=/cat/libevent-2.0.22-stable/install/include
```