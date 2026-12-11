+++
title = "CMake"
date = 2026-12-11T09:58:00+00:00
draft = false
weight = 1
bookCollapseSection = false
+++

## 参数 {#参数}

-S path_to_source <br/>
-B path_to_build <br/>
-G generator-name <br/>

cmake . -LH <br/>

---


## F&amp;Q {#f-and-q}

1.  err: <br/>
    ```text
    Tell CMake where to find the compiler by setting either the environment
    variable "CXX" or the CMake cache entry CMAKE_CXX_COMPILER to the full path
    to the compiler, or to the compiler name if it is in the PATH.
    ```
    sln: <br/>
    
    -   sudo apt install gcc <br/>
    -   sudo apt install g++ <br/>

