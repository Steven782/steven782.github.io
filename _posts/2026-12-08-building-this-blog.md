---
title: 这个博客是怎么上线的
description: 从 GitHub 仓库到自动部署，记录这个博客的最小发布流程。
slug: building-this-blog
date: 2026-12-08 00:00:00 +0800
topic: 建站
---
这个博客的源码放在 GitHub。文章是 Markdown 文件，GitHub Pages 在 `main` 分支收到更新后，用 Jekyll 把它们渲染成网页。

## 从占位页开始

最初，仓库里只有一个 `index.html`。把它推送到 `main` 后，GitHub Pages 从仓库根目录发布。再修改首页并推送一次，就能确认之后的更新会自动上线。

## 给文章一个固定位置

文章统一写在 `_posts/` 目录。文件名用 `YYYY-MM-DD-文章标识.md`，文件顶部填标题、摘要、日期和主题，下面写正文。首页自动展示近期文章，归档页按年份列出全部文章。

一篇项目笔记可以从下面的内容开始。

```markdown
---
title: 一篇项目笔记
description: 这一篇解决了什么问题。
slug: project-notes
date: YYYY-MM-DD 09:00:00 +0800
topic: 实践
---
先记下要解决的问题，再写验证过程和结果。
```

## 发布后去哪里看

把文章提交并推送后，可以到仓库的 [Actions](https://github.com/Steven782/steven782.github.io/actions) 查看部署结果。构建成功后，在[文章归档]({{ '/archive/' | relative_url }})打开文章，检查日期、图片和代码块。
