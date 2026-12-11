+++
title = "GCC"
date = 2026-12-11T10:01:00+00:00
draft = false
weight = 1
bookCollapseSection = false
+++

## gcc {#gcc}

1.  查看搜索路径 <br/>
    g++ | gcc -print-serach-dirs (可通过--help查看) <br/>
2.  头文件搜索路径 <br/>
    gcc  C_INCLUDE_PATH <br/>
    g++  CPLUS_INCLUDE_PATH <br/>
    
    ep: export CPLUS_INCLUDE_PATH=/usr/lib/ <br/>
    <span class="underline">扩展1</span> <br/>
    
    1.  输出 echo $C_INCLUDE_PATH <br/>
    2.  调用 $C_INCLUDE_PATH <br/>
    3.  赋值 export C_INCLUDE_PATH <br/>
    4.  删除变量 unset C_INCLUDE_PATH <br/>
    5.  C++调用 string strValue(getenv("C_INCLUDE_PATH") <br/>
3.  库文件搜索路径 <br/>
    1.  LIBRARY_PATH <br/>
        gcc编译时候需要 <br/>
    
    2.  LD_LIBRARY_PATH <br/>
        程序运行时候需要 <br/>

---


## g++ 编译参数 -rdynamic 与 -g {#g-plus-plus-编译参数-rdynamic-与-g}

---


### 总览 {#总览}

1.  g++ 编译的支持. -g可以增加调试信息(实际增加的为行号和函数符号等) <br/>
2.  g++ 编译的支持. -rdynamic. 增加符号信息(只有符号信息) <br/>
3.  g++ 中的-DDEBUG和-DNDEBUG只是增加了宏定义, 并不表示releas和debug版本. <br/>
    实际的优化还是-O0 -O3 <br/>

```text
g++ 实际没有release和debug. -g是增加调试信息, -O3是程序编译优化, -DDEBUG是宏定义
```

---


### 如果加了-rdynamic, 不增加-g {#如果加了-rdynamic-不增加-g}

那么崩溃信息中, 崩溃地址 会使用符号名称+偏移地址 <br/>

```text
E20220104 18:16:43.152771  1127 qysignal.cpp:38] ./qy_gate(main+0x235) [0x408c33]
```

可以看到是main函数崩溃的, 具体位置在main函数偏移0x235, 即0x408c33 <br/>
所以需要先计算main函数的位置, 然后加上+0x235 <br/>
nm qy_gate |grep main 得到main的位置 <br/>
假设偏移后的位置为0x1213, 那么通过下面的命令查看具体信息 <br/>
addr2line -e qy_gate 0x1213 -sfC <br/>

```text
实际上[0x408c33]中既是偏移后的地址, 不需要手动计算
```

会发现, 显示的信息为 <br/>

```text
main
??? : ?
```

???:? 是因为缺少调试信息,即g++编译时候无-g <br/>

---


### 如果不加-rdynamic {#如果不加-rdynamic}

日志会直接显示地址, 而不是符号+偏移地址 <br/>
E20220104 18:16:43.152771  1127 qysignal.cpp:38] ./qy_gate(0x235) [0x408c33] <br/>

---


### 如果加-g {#如果加-g}

通过addr2line -e qy_gate 0x1213 -sfC可以显示出具体的行号 <br/>
main <br/>
main.cpp : 12 <br/>

---


### 总结 {#总结}

建议去掉-rdynamic, 增加-g <br/>

---


## 指定静态库 {#指定静态库}

1.  -static 所有的-l都指定静态库, 找不到则报错 <br/>
2.  -Bstatic 对跟在后面的所有库执行静态链接 <br/>
3.  -l:&lt;filename&gt;  -l:libmylib.a 只针对于-l的参数 <br/>

