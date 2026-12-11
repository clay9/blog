+++
title = "Shell"
date = 2026-12-11T10:01:00+00:00
draft = false
weight = 3
bookCollapseSection = false
+++

## 记录 {#记录}

1.  exit 与 return <br/>
    return 退出函数; 在非函数地方, 无效 <br/>
    exit 在任何地方, 都代表退出sh <br/>

2.  $# 代表入参 <br/>
    sh脚本的入参在非函数地方调用 <br/>
    函数的入参在调用函数的地方传递 <br/>

3.  $@ 可以传递所有的参数到下一层 <br/>

4.  数组使用echo打印的话 只会显示第一个 <br/>

5.  [ ] 与 区别 <br/>
    更高级, 识别与或非等; 而[ ] 不识别 <br/>

6.  ' ' 与 " "区别 <br/>
    在 ' '中的变量不会被展开; '$a'显示出来是字面值$a <br/>

7.  空语句 是 : <br/>

8.  数组 <br/>
    ${name[@]} <br/>
    ${name[\*]} <br/>

9.  获取函数返回值 <br/>
    1.  return的返回值 可以通过 $?获取 <br/>
        但是该返回值返回的只能是0-255的数字 <br/>
        ```shell
        fun_check
        $? # 获取fun_check的返回值
        ```
    2.  echo的返回值 可以通过$()调用获取 <br/>
        ```shell
        ret=$(fun_check)
        ```
10. 获取文件名 和 扩展名 <br/>
    ```shell
    file="1.2.3.4.5"
    ${file%%.*} # =>1
    ${file%.*}  # =>1.2.3.4
    
    ${file#*.}  # =>2.3.4.5
    ${file##*.} # =>5
    ```

