+++
title = "AI"
date = 2026-12-11T10:01:00+00:00
draft = false
weight = 7
bookCollapseSection = false
+++

## 简述 {#简述}

之前的IDE大多是基于语法的分析, AI代码助手提供了基于自然语义的分析. <br/>
效果非常的惊艳, 能更好的帮助编写文档与程序 <br/>

当下流行的(2023-6)主要有: <br/>
Github Copilot, Tabnine, Replit Ghostwriter, Amazon CodeWhisperer 和 Codeium <br/>
具体可以参考 [测评文章](https://codeium.com/blog/code-assistant-comparison-copilot-tabnine-ghostwriter-codeium) <br/>

基于以下原因, 暂时使用了github copilot: <br/>

1.  配置方便, emacs使用体验良好 <br/>

---


## github copilot {#github-copilot}

---


### 使用 {#使用}

github copilot 没有emacs的官方插件, 使用的是第三方package [copilot](https://github.com/zerolfx/copilot.el). <br/>
安装与配置均比较简单, 可以参考copilot官方文档 <br/>

```text
其中需要开通github copilot, 建议在某宝购买github学生包, 便宜又方便, 但是容易被封, 千万不要使用自己的github账号
```

```lisp
;;国内可能无法访问github copilot, 可以配置一下代理
(setq copilot-network-proxy '(:host "127.0.0.1" :port "10887"))
```

---


### 快捷键配置 {#快捷键配置}

copilot 与company-mode的一些快捷键容易冲突, 可以参考[init-local-shortkey.el](https://github.com/clay9/emacs.d/blob/master/lisp/init-local-shortkey.el) <br/>

---


### 使用体验 {#使用体验}

1.  github copilot自身还好, 但是github学生包账号非常容易被封, 略微影响使用体验 <br/>

