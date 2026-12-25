---
title: "Hello World"
date: 2023-03-06T18:00:00+08:00
tags: ["2023-03"]
categories: []
# description: "关于 lisolaris 的个人博客：站点技术栈（Hugo + PaperMod、Cloudflare Pages/R2、giscus 评论）、建站历程与联系方式。"
toc: false
draft: false
---

你好，欢迎来到我的博客!

在拖延好几个星期后，我终于完成了个人页面的搭建（通过~~Github Pages~~ Cloudflare Pages托管）。今后应该会不定期更新一些感想和发现……也希望你能看得开心:D

## 关于我  

~~这个人很懒，什么都没有留下……~~  

## 关于本站  

本站基本已经将图片迁移到了自建的[Cloudflare R2](https://developers.cloudflare.com/r2/)上，少量早期文章仍保留在 [ImgURL](https://www.imgurl.org)；可能还有一部分图片使用了已无法访问的z4a图床。如果你发现看不到图片可能是网络问题，试试用一些魔法手段加速访问（

站点还使用了[giscus](https://giscus.app/)提供的基于Github Discussions的开源评论服务。你可以使用Github账号授权giscus并留下评论；请放心，本站为静态页面，不会保存你的用户信息。具体的信息请参见[giscus仓库](https://github.com/giscus/giscus)。

站点连接到了[萌国ICP备案](https://icp.gov.moe/)，备案号为20251096。为什么是[1096](https://zh.moegirl.org.cn/%E6%9C%9D%E6%AF%94%E5%A5%88%E5%AE%9E%E7%8E%96%E7%91%A0)呢？~~这是禁止事项~~

就像前面提到的，这里主要是分享我的感想和发现。对于我原创的内容，你可以随意转载、复制、修改后再发布，但请标明原作者和出处；若站点上使用了未授权的内容，请[发邮件](mailto:sorali@sorali.org)联系我，我会尽快处理。如果对文章中的内容有任何疑问，也可以通过邮件、[Github Issue](https://github.com/lisolaris/lisolaris.github.io/issues/new)或文章底部的评论（链接到对应帖子的Github Discussions）联系我。  

## 致谢  

由于我并没怎么去做SEO，这个博客的权重应当非常低，所以很感谢你能够点进来！  

本站使用 [Hugo](https://github.com/gohugoio/hugo) 搭建，并基于 [PaperMod](https://github.com/adityatelange/hugo-PaperMod) 主题定制了一部分样式与功能。感谢你们！

## 历程

本站的发展历程可以参见[Github仓库的提交记录](https://github.com/lisolaris/lisolaris.github.io/commits/main/)。

- 2023-01-24 创建站点并提交第一次commit
- 2023-03-06 换用[LoveIt主题](https://hugoloveit.com/zh-cn/)
- 2023-03-06 换回[PaperMod主题](https://github.com/adityatelange/hugo-PaperMod)并沿用至今
- 2025-02-18 自行魔改了PaperMod主题使其更适于PC宽屏观看
- 2025-03-17 改变站点文章组织结构，使用`/articles/:year/:month/:filename/`的URL结构
- 2025-03-19 增加站点内代码块主题自适应
- 2025-03-20 增加giscus评论区（基于Github Discussions）
- 2025-03-22 为旧的中文URL帖子增加兼容性适配
- 2025-09-04 换用Cloudflare R2存储站内的图片
- 2026-12-03 重构博客使用的主题自定义实现 不再通过fork调整样式
- 2026-12-23 调整站点架构 使用AI总结旧文章内容并修复大量影响SEO的bug 新增favicon
- 2026-12-24 参考[Chaos](https://github.com/delphij/chaos-theme)主题调整本站的样式
- 2026-12-25 正文字体切换到Harmony Sans 强调字切换为霞骛文楷 公式库换用MathJax并配合STIX2字体

其实作为第一篇博文应该写长一些，但我还没想到要写什么……就先这样吧 ;-)
