+++
title = "Rime 输入法"
date = 2026-12-11T10:01:00+00:00
draft = false
weight = 91
bookCollapseSection = false
+++

## 为什么需要 {#为什么需要}

1.  emacs 中英文切换 <br/>

---


## macos安装rime {#macos安装rime}

<div class="hint">

可以不在macos安装rime, 只在emacs 安装 <br/>
两边都安装是为了方便同步词库 <br/>

</div>

1.  [官网下载](https://rime.im/) <br/>
2.  macos启用rime输入法 <br/>
    下载完成后, 点击mac的"系统-键盘-文字输入"旁边的"编辑", 添加"简体中文-鼠须管" <br/>
3.  配置rime输入法 <br/>
4.  部署 <br/>
    -   重新部署: 编译配置, 让修改的YAML生效 <br/>
    -   同步用户数据: 把词频,词库等生成到同步目录中 <br/>

---


## Emacs使用rime {#emacs使用rime}

1.  获取的librime版本 <br/>
    如果macos 也使用Rime, 查看~/Library/Rime/installation.yaml中的rime_version; <br/>
    否则会拉取最新版本 <br/>
2.  Emacs 会自动安装Rime (封装在sub-input-method.el) <br/>
3.  在emacs 中启动Rime 输入法 <br/>
    ```text
    M-x toggle-input-method
    ```
    
    <div class="hint">
    
    在macos 中, 第一次启动时, 需要在"隐私与安全" 中确认几个库是安全的 <br/>
    
    </div>

---


## Rime配置 {#rime配置}

```text
~/Library/Rime
├── default.yaml
├── default.custom.yaml        ← 全局设置
├── squirrel.yaml
├── squirrel.custom.yaml       ← 鼠须管设置
│
├── luna_pinyin.schema.yaml
├── luna_pinyin.custom.yaml    ← 拼音方案修改
│
├── luna_pinyin.dict.yaml      ← 词典
│
├── custom_phrase.txt          ← 自定义短语
├── installation.yaml
├── user.yaml
├── build/
└── *.userdb
```

