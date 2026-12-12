+++
title = "RAII"
draft = false
weight = 1
bookCollapseSection = false
+++

## 概念解释 {#概念解释}

_Resource Acquisition Is Initialization_ <br/>

Resource 是广义的计算机资源, 不仅包括内存、文件描述符(FD), 还包括锁、网络连接、数据库连接等需要 `显式获取和释放、具有生命周期的资源`. <br/>
Initialization 是指 `对象` 的初始化过程. <br/>

---


## 核心思想 {#核心思想}

RAII 的本质是将 `资源的生命周期` 与 `对象的生命周期` 绑定: <br/>

-   对象构造时获取资源, 并由对象持有和管理资源 <br/>
-   对象销毁时释放资源 <br/>

---


## 设计目的 {#设计目的}

将资源管理交给对象的生命周期, 避免手动管理资源时可能出现的资源泄漏. <br/>

比如, 下面的例子中, 如果 _do_something()_ 抛出异常, 会导致资源无法释放. <br/>

```C++
int main(int argc, char *argv[]) {
  // 获取资源
  auto resource = get_resource();

  do_something();

  // 释放资源
  resource.release();
  return 0;
}
```

---


## 吐槽 {#吐槽}

> [!NOTE] <br/>
> 为什么翻译为中文后就变成了 _资源获取即初始化_. <br/>
> 完全的直译, 没有明确体现对象这个概念 <br/>

