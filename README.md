# 飞映图库

黑色主题的静态图库，纯 HTML/CSS/JS，无需构建、无依赖，直接放仓库即可由 GitHub Pages 托管。

访问地址：<https://flyboxs.github.io/flybox/>

## 仓库结构

```
flybox/
├── index.html     页面本体（无需改动）
├── photos.js      照片清单（加照片就改这里）
├── README.md
└── photos/        照片放这里
    ├── 001.jpg
    └── 002.jpg
```

## 首次部署

1. 新建仓库，名字必须是 `flybox`（公开仓库）。
2. 把 `index.html`、`photos.js`、`README.md` 传到仓库根目录，新建 `photos/` 文件夹。
3. 仓库 **Settings → Pages → Build and deployment**：Source 选 `Deploy from a branch`，Branch 选 `main`、目录选 `/ (root)`，Save。
4. 等 1～2 分钟，打开 <https://flyboxs.github.io/flybox/>。

## 加一张照片

1. 进仓库 `photos/` 目录 → **Add file → Upload files**，拖入照片，Commit。
2. 打开 `photos.js`，在数组里加一行：

```js
window.PHOTOS = [
  'photos/001.jpg',
];
```

3. Commit，等一分钟刷新页面。

想加标题和分类，用对象写法：

```js
window.PHOTOS = [
  'photos/001.jpg',
  { src: 'photos/002.jpg', title: '雨后的天台', tags: ['城市'] },
];
```

标了 `tags` 的照片，页面顶部会自动出现分类按钮，点一下即可筛选。

## 页面功能

- 响应式瀑布流：桌面 4 列、平板 3 列、手机 1 列
- 点击照片看大图，`←` `→` 切换、`Esc` 关闭，手机可左右滑动
- 图片懒加载；照片加载失败会自动隐藏，不留空框
- 未填照片时显示操作提示，不会是一片空白

## 注意事项

- **文件名**建议只用英文、数字、横杠，不要空格；GitHub 路径区分大小写。
- **体积**：浏览器上传单文件上限 25 MiB；照片进仓库前先压到长边 1600～2000px、单张 200～400KB。
- **配额**：仓库建议 <1GB，Pages 站点 ≤1GB，月流量软限 100GB。
- 换图床/对象存储时，只改 `photos.js` 里的链接，页面不用动。

[DuMate AI生成]