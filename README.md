# Steven Lab

用 GitHub Pages 和 Jekyll 发布的个人博客。`main` 分支根目录是发布源。

## 写一篇文章

1. 在 `_posts/` 下复制一篇现有文章，文件名用 `YYYY-MM-DD-英文标识.md`。
2. 更新文件头的 `title`、`description`、`slug`、`date` 和 `topic`。`slug` 用小写英文、数字和连字符，保持全站唯一。文章链接是 `/posts/<slug>/`，发布后保留原来的 `slug` 即可维持链接。
3. 在文件头下写 Markdown 正文。图片放到 `assets/`，正文通过 `relative_url` 引用站内文件。
4. 提交并推送到 `main`。首页、归档和 RSS 随构建自动更新。

站名和站点简介在 `_config.yml`，关于页在 `about/index.html`，版式在 `assets/site.css`。

## 本地预览

安装 Ruby 和 Bundler 后，在仓库根目录运行下面两条命令，再访问 `http://localhost:4000/`。

```sh
bundle install
bundle exec jekyll serve
```
