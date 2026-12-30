# 星夜博客（Starry Night Blog）

与 `haole257.github.io` 并存的独立博客站点，采用透明玻璃 + WebGL 星夜导航界面，不合并进原博客的 `main` 分支。

- 线上地址：https://haole257.github.io/starry-night-blog/
- 仓库地址：https://github.com/haole257/starry-night-blog

## 特点

- 默认显示缩小的发光星星，点击后展开星夜导航与正文面板
- 首页、文章列表、文章详情、说说、关于五个页面统一为透明玻璃视觉
- 保留蓝 / 紫主题擦除切换、沉浸模式、收起成星、站内切换与背景音乐
- 去掉了旧版不透明面板、背景、飘动弹幕和大肥鱼 Live2D

## 目录结构

- `blog-static/`：可直接部署的静态站点（入口 `index.html`）
- `blog-src/`：文章 Markdown 源文件，位于 `source/_posts/`
- `scripts/build-posts.js`：从 Markdown 生成 `blog-static/posts-data.js`
- `.github/workflows/deploy.yml`：推送到 `main` 后自动发布到 GitHub Pages

## 更新文章

```powershell
cd blog-src
npm ci
cd ..
node scripts/build-posts.js
git add .
git commit -m "post: 更新文章"
git push origin main
```

推送到 `main` 后 GitHub Actions 会自动重新构建文章数据并部署。

## 本地预览

```powershell
python -m http.server 8789 -d blog-static
```

打开 <http://127.0.0.1:8789/index.html>，默认显示星星；加上 `?starry=open` 可直接展开界面。