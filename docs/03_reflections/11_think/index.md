+++
title = "TODO 思想"
date = 2026-12-11T09:58:00+00:00
draft = false
weight = 11
bookCollapseSection = false
+++

1.  RAII <br/>
2.  异常处理 <br/>

<!--more-->


## RAII {#raii}

全称(Resource Acquisition Is Initialization), 中文翻译:资源获取即初始化. <br/>

实际意义: 把资源的生命周期绑定到对象的生命周期上 <br/>

---


## 异常处理 {#异常处理}

1.  C++ 早期(1979～1980年代): 没有异常 <br/>
    最初的 C++(当时叫“C with Classes”) 沿用C的错误处理方式, 通过返回值来表示错误: <br/>
    ```C++
    int ret = open_file("a.txt");
    
    if (ret != 0)
    {
      // error
    }
    ```
    缺点: <br/>
    
    1.  错误必须层层传递 <br/>
    2.  容易忘记检查返回值 <br/>
    3.  正常逻辑错误处理被异常错误污染 <br/>
2.  1980年代中后期: C++开始设计异常机制 <br/>
    C++ 使用对象, 而对象在构造之后, 无法像之前一样返回错误码. <br/>
    同时综合考虑RAII, C++ 引入了异常 <br/>
    ```C++
    File::File()
    {
      if(error)
        throw FileError();
    }
    ```
    缺点: <br/>
    
    1.  隐式控制流 <br/>
    2.  复杂异常安全规则 <br/>
    3.  调试困难 <br/>
    4.  性能问题 <br/>
3.  C++23 : 引入std::expected <br/>
    std::expected 把错误当作返回值的一部分处理 <br/>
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
    问题: <br/>
    
    1.  std::expected 不是用来代替异常的. 两者使用场景不一样. <br/>
        异常表示发生了意外情况; <br/>
        std::expected 表示的是正常可预期的失败; <br/>
        ```C++
        expected<User, NotFound> find_user(id);
        ```
        用户不存在不是异常, 而是一种结果 <br/>
    2.  std::expected 没有直接解决File file 失败的问题. <br/>
        在C++ 中对象File file 是确定的, 要么成功, 要么失败(抛出throw) <br/>
        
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

