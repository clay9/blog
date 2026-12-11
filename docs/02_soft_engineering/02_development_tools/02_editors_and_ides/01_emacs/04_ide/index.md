+++
title = "C++ IDE"
date = 2026-12-11T09:58:00+00:00
draft = false
weight = 4
bookCollapseSection = false
+++

Emacs 构造C++ IDE <br/>

<!--more-->


## IDE 功能 {#ide-功能}

1.  编辑器 <br/>
    
    | 功能 | Emacs package       |
    |----|---------------------|
    | 语法高亮 | tree-sitter         |
    | LSP  | eglot               |
    | 代码补全 | completion-at-point |
    | 错误诊断 | flymake             |
    | 代码导航 | xref                |
    | 代码重构 | eglot code actions  |
2.  编译器 <br/>
    compile 调用外部程序 <br/>
3.  调试器 <br/>
    gud (TODO 后续使用dap-mode 代替) <br/>
4.  项目管理 <br/>
    -   project.el 管理项目 <br/>
    -   magit 版本管理 <br/>
5.  AI 辅助 <br/>
    TODO 后续补充 <br/>

---


## 工作流程 {#工作流程}

场景: <br/>
代码文件在host中, 编译环境在container. <br/>

工作流程: <br/>
Emacs在host中打开文件; <br/>
eglot连接container中的lsp server(clangd); <br/>
compile调用container中的编译命令; <br/>
magit, rg等运行在host <br/>

也就是说除了与编译环境有关的命令外, 都使用host中的. <br/>

