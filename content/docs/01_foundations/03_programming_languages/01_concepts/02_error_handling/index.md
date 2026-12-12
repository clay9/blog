+++
title = "错误与异常处理"
draft = false
weight = 2
bookCollapseSection = false
+++

## 错误处理演进 {#错误处理演进}

{{% steps %}}
C++ 角度去看错误处理的演进 <br/>

1.  C++ 早期(1979~1980年代): 错误码 <br/>
    通过返回值表示操作是否成功 <br/>
    ```C++
    int ret = open_file("a.txt");
    if (ret != 0)
      {
        // error
      }
    ```
    优点: 简单、显示、开销低 <br/>
    缺点: <br/>
    
    1.  错误必须层层传递 <br/>
    2.  依靠人工检查返回值 <br/>
    3.  正常逻辑错误处理被异常错误污染 <br/>
2.  1980年代中后期: 异常处理 <br/>
    C++ 使用对象, 而对象在构造之后, 无法像之前一样返回错误码. <br/>
    C++ 引入了异常机制, 将错误处理与正常控制流程分离 <br/>
    ```C++
    File::File()
    {
      if(error)
        throw FileError();
    }
    ```
    优点: 错误传播方便 <br/>
    缺点: <br/>
    
    1.  隐式控制流 <br/>
    2.  异常安全复杂 <br/>
    3.  调试困难 <br/>
    4.  性能问题 <br/>
3.  C++23: 代数数据类型 Result&lt;T, E&gt; <br/>
    将成功和失败建模为不同的数据类型. C++ 引入std::expected&lt;T, E&gt; <br/>
    ```C++
    std::expected<int, FileError> read_file()
    {
      if (error)
        return std::unexpected(FileError{});
    
      return 100;
    }
    
    auto result = read_file();
    if (!result)
      {
        // 处理错误
      }
    else
      {
        int value = *result;
      }
    ```
    优点: 错误显式处理 <br/>
    缺点: 需要显式传播错误 <br/>
{{% /steps %}}

---


## C++ 问题 {#c-plus-plus-问题}

1.  std::expected 不是用来代替异常的. 两者使用场景不一样. <br/>
    异常表示发生了意外情况; <br/>
    std::expected 表示的是正常可预期的失败; <br/>
    ```C++
    expected<User, NotFound> find_user(id);
    ```
    用户不存在不是异常, 而是一种结果 <br/>
2.  std::expected 没有直接解决File file 失败的问题. <br/>
    在C++ 中对象File file 是确定的, 要么成功, 要么失败(抛出异常) <br/>
    std::expected 通过对象工厂来间接解决File file 失败问题 <br/>
    ```C++
    class File
      {
       private:
        File(int fd);
    
       public:
        static std::expected<File, Error>
        create(std::string_view path);
      };
    
    
    
    std::expected<File, FileError>
    File::open(std::string path)
    {
      int fd = ::open(path.c_str());
    
      if(fd < 0)
        {
          return std::unexpected(FileError{});
        }
      return File(fd);
    }
    ```
    所以std::expected不解决这个语法形式的问题，而是改变 API 设计 <br/>
    从File file 变为 auto file = <:open()>; //返回std::expected <br/>

