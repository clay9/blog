+++
title = "基础概念"
date = 2026-12-11T09:58:00+00:00
draft = false
weight = 2
bookCollapseSection = false
+++

## 左值, 右值, 左值引用, 右值引用 {#左值-右值-左值引用-右值引用}

左值 lvalue(locator value)  -- 地址 <br/>
右值 rvalue(read value) -- value <br/>

```text
lvalue 是“locator value”的缩写，可意为存储在内存中、有明确存储地址（可寻址）的数
rvalue 译为 "read value"，指的是那些可以提供数据值的数据（不一定可以寻址，例如存储于寄存器中的数据）
有名称的, 可以获取到存储地址的 变量或表达式为左值, 其余为右值
```

引用 <br/>
&amp; -- 只能操作左值, 称为左值引用 <br/>
&amp;&amp; -- 只能操作右值,称为右值引用 <br/>

std::move(arg) -- 可以把左值引用转换为右值引用 <br/>
左值引用, 对于类来说, 会使用copy 构造函数 <br/>
右值引用, 对于类来说, 会使用移动构造函数 <br/>

