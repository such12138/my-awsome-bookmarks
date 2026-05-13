# 个人收藏簿 · My Little Web Atlas

一个复古怀旧风格的个人书签收藏页,纯 HTML/CSS/JS,无需构建,无需后端。

## 部署到 GitHub Pages

1. 在 GitHub 新建一个仓库,例如 `my-bookmarks`(公开仓库)。
2. 把 `index.html` 上传到仓库根目录。
3. 进入仓库 **Settings → Pages**:
   - **Source**: Deploy from a branch
   - **Branch**: `main` / `(root)`
4. 几十秒后,网站会发布在 `https://<你的用户名>.github.io/my-bookmarks/`。

如果想用 `https://<你的用户名>.github.io/` 作为根域名,把仓库命名为 `<你的用户名>.github.io` 即可。

## 添加新书签

打开 `index.html`,找到 `<!-- 書籤資料 -->` 那段。每个分类是一个 `<section>`,里面有若干 `<a class="bookmark">` 卡片。直接复制一张卡片,改内容即可:

```html
<a class="bookmark" href="https://example.com" target="_blank" rel="noopener"
   data-tags="标签1 标签2 标签3">
  <div class="bookmark-num">№ 013</div>
  <div class="bookmark-title">网站名称</div>
  <div class="bookmark-url">example.com</div>
  <div class="bookmark-note">一两句话的备注,会以斜体显示。</div>
  <div class="bookmark-tags">
    <span class="tag">标签1</span>
    <span class="tag">标签2</span>
  </div>
</a>
```

**小技巧:**
- 想给某张卡片盖上「★ FAV ★」邮戳,把 `class="bookmark"` 改成 `class="bookmark stamped"`。
- `data-tags` 里的内容会被搜索框抓到,但不会显示出来,可以塞额外的检索词。
- 想加新分类,复制整个 `<section class="category-section">`,改 `data-category` 和分类标题。导航栏会自动生成。

## 功能

- 🔍 搜索框:支持标题、网址、备注、标签全文检索
- 🏷️ 分类导航:点击切换,自动从 section 生成
- 🌓 深色模式:右上角切换,记忆选择
- 📌 卡片有微旋转和图钉装饰,悬停会立正
- 📜 纸张纹理 + 颗粒覆盖层,白天像旧书页,夜晚像深色木桌
