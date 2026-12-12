+++
title = "错误与异常处理"
draft = false
weight = 2
bookCollapseSection = false
+++

## 错误处理演进 {#错误处理演进}

{{% steps %}}
从 C++ 角度看错误处理机制的演进 <br/>

1.  早期 C++ (1979~1980年代): 错误码 <br/>
    通过函数返回值表示操作是否成功 <br/>
    ```C++
    int ret = open_file("a.txt");
    if (ret != 0) {
      // error
    }
    ```
    优点: 简单、显式、开销低 <br/>
    缺点: <br/>
    
    1.  错误码需要由调用者逐层检查和传播 <br/>
    2.  依靠开发者手动检查返回值, 容易遗漏 <br/>
    3.  正常业务逻辑容易被错误检查代码打断 <br/>
2.  1980年代中后期: 异常处理 <br/>
    C++ 引入了异常机制, 用于处理无法通过函数返回值直接表达的错误. <br/>
    ```C++
    File::File() {
      if(error)
        throw FileError();
    }
    ```
    优点: <br/>
    
    1.  错误可以沿调用栈自动传播 <br/>
    2.  正常业务逻辑与错误处理逻辑相对分离 <br/>
    3.  配合 RAII, 可以在异常发生时自动释放资源 <br/>
    
    缺点: <br/>
    
    1.  隐式控制流 <br/>
    2.  异常安全复杂 <br/>
3.  C++23: std::expected&lt;T, E&gt; <br/>
    使用和类型 (Sum Type) 的思想, 将操作结果建模为成功状态或错误状态. <br/>
    ```C++
    std::expected<int, FileError> read_file() {
      if (error)
        return std::unexpected(FileError{});
      return 100;
    }
    
    auto result = read_file();
    if (!result) {
      // 处理错误
    } else {
      int value = *result;
    }
    ```
    优点: 错误显式处理 <br/>
    缺点: 需要显式传播错误 (缺少类似 Rust `?` 语法支持) <br/>
{{% /steps %}}

---


## 吐槽 {#吐槽}

C++ `借鉴/拿/偷` 东西, 只拿了一半 <br/>

1.  虽然有了 _std::expected&lt;T, E&gt;_, 却没有提供类似 Rust `?` 的语言级错误传播方法 <br/>
    跨函数传播错误时, 通常需要显式检查错误状态, 并将错误返回给上层调用者 <br/>

