+++
title = "字符编码"
date = 2026-12-11T10:01:00+00:00
draft = false
weight = 1
bookCollapseSection = false
+++

## 字符编码 {#字符编码}

写入内存过程: <br/>
符号  --&gt; 根据符号表(编码表), 找到符号的value  --&gt; 根据实现算法(utf-8等), 计算出在内存中的值  --&gt; 内存值 <br/>

解析过程: <br/>
内存值 --&gt; 根据算法, 计算出符号的value  --&gt; 根据符号表, 找到value对应的符号 --&gt; 符号 <br/>

---


### 编码小知识 {#编码小知识}

ISO-8859-1 为http上所使用的编码 <br/>

我在gitlab上面下载的代码虽然最原始是GBK编码（win下）， <br/>
下载到mac后 通过file -I 会被识别为iso-8859-1, 就是因为是http协议下载的。 <br/>
所以转换为mac下可以使用的时候，做法应该是： <br/>
iconv -f GBK -t UTF-8  file &gt; file2 <br/>

---


### ASCII &amp;&amp; Unicode {#ascii-and-and-unicode}

由来 <br/>
ASCII码 -- 保存英文以及一些特殊控制字符 byte即2^8=256个符号 <br/>

Unicode -- 1. ASCII符号表只能有256个符号, 不够其他国家使用, 比如汉字有10W+ <br/>

1.  各个国家符号表(key)对应的value不同, 导致web通信困难(乱码), 为了统一, unicode出现 <br/>

---


### Unicode &amp;&amp; utf-8 {#unicode-and-and-utf-8}

Unicod只是符号表, 其内部类似于这样 <br/>

| 符号 | Value |
|----|-------|
| 严 | 4E25  |

即我们的汉字"严" 对应的Unicode Value就是 4E25 <br/>
但Unicode只是规定了符号表的map(key, value), <br/>
并没有规定value在内存中的存储形式, <br/>
比如little endian中"严"是25 4E 第一个字节为25, 第二个字节为4E <br/>
而  big    endian中则是  4E 25 <br/>
除了大小字节序问题, 4E 25的如何实现也有非常多的方法 <br/>
常见的有utf-8  utf-16等等 <br/>

所以utf-8只是实现Unicode的一种方式 <br/>
比较重要的一点是, 为了兼容ASCII, <br/>
ASCII对应的符号value, 在ASCII与utf-8中一致(即英文与控制符号一致) <br/>

---


### ASCII &amp;&amp; Unicode转换 {#ascii-and-and-unicode转换}

这个转换确实纠结了我很久 <br/>

转换的复杂性在于 <br/>

1.  字节长度问题 <br/>
    ASCII码的value是一个BYTE, 其value在内存中的实现也是一个byte <br/>
    Unicode的value是二个byte, 其Value在内存中的实现(utf-8)有1-5个byte <br/>
    
    字节长度不同, 导致我们需要在char\* 和 wchar_t\*间转换 <br/>
2.  编码格式 <br/>
    注: 其实1应该也属于编码格式 <br/>
    
    因为ASCII 和 Unicode(自身)之间的实现方式差异很大, 在其中转换的时候要非常熟悉各种编码实现的原理 <br/>

为了解决2个问题, 可以考虑一下2个函数, 虽然是windows下的: <br/>
MultiByteToWideChar和WideCharToMultiByte <br/>

