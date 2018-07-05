Welcome to the leveldb wiki!


1.把port/win/stdint.h文件删除 或改名。

参考网址：http://www.itkeyword.com/doc/3195429001885199205/WINDOWS-Windows-levleDBwindowsboostWIndowsBoost

2.把port/port_win.h文件34行 #define snprintf _snprintf 注释掉

参考网址：https://blog.csdn.net/A1367297309/article/details/52997312

编译环境：vs2015 + win7