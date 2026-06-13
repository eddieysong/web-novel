# 清河县纪事 · 站点

这是小说《清河县纪事》的静态网站，纯 HTML，无需任何构建工具。
`index.html` 是目录页，`chapter-01.html` ~ `chapter-19.html` 是各章。

## 发布到 GitHub Pages（约 3 分钟）

### 方法 A：网页操作，最简单
1. 登录 GitHub，点右上角 **+ → New repository**，建一个仓库（比如 `qinghe`），设为 Public。
2. 进入新仓库，点 **Add file → Upload files**，把这个 `site` 文件夹里的所有 `.html` 文件（连同这个 README）全部拖进去，**Commit**。
3. 仓库顶部 **Settings → Pages**。
4. 在 "Build and deployment" 下，**Source** 选 `Deploy from a branch`，**Branch** 选 `main`，文件夹选 `/ (root)`，**Save**。
5. 等 1–2 分钟，刷新这个 Pages 页面，顶部会出现网址，形如：
   `https://你的用户名.github.io/qinghe/`
   打开就是目录页。

### 方法 B：命令行
```bash
cd site
git init
git add .
git commit -m "publish novel"
git branch -M main
git remote add origin https://github.com/你的用户名/qinghe.git
git push -u origin main
```
然后同样去 **Settings → Pages** 把 Source 设成 `main` / `root`。

## 加新章节
1. 把新的 `.md` 章节丢回去，让我重新生成一遍 `site`；或
2. 自己复制一个 `chapter-XX.html` 改内容，并在 `index.html` 的目录列表里加一行链接。

第一种省事，直接找我重建即可。
