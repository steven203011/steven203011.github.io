# 曾路 · Steven Zeng 个人网站

极简杂志风（Editorial Minimalist）静态个人主页，支持 **中 / 英双语切换**、**浅色 / 深色主题**、响应式移动端布局，零构建依赖，可直接本地预览或一键上线公网。

## 目录结构

```text
personal-website/
├── index.html          # 自包含单文件主页（已内嵌样式、Base64 头像、双语内容与交互，支持软件内嵌预览与直接双击打开）
├── assets/
│   └── avatar.jpg      # 个人头像原图备份
└── README.md
```

## 本地预览

- **在任意应用内嵌预览或双击打开**：直接打开 `index.html` 即可完整渲染（零外部文件依赖）。
- **本地静态服务**：
  ```powershell
  python -m http.server 8080
  # 浏览器访问 http://localhost:8080
  ```

## 自定义内容

1. **修改文案 / 补充社交链接**：在 `index.html` 底部搜索 `window.SITE_CONTENT` 修改中英文文案或 `contactConfig`（可补充 `linkedinUrl`、`xUrl`）。
2. **更换头像**：可将新照片转为 Base64 或直接替换为 `assets/avatar.jpg`（部署到网页服务器时可使用相对路径）。

## 一键上线到公网（免费）

### 方式 A：GitHub Pages（推荐，`https://steven203011.github.io`）

```powershell
cd C:\Users\zenglu\personal-website
git init
git add .
git commit -m "Launch personal website"
gh repo create steven203011.github.io --public --source=. --remote=origin --push
```

推送后等待约 1 分钟，访问 `https://steven203011.github.io` 即可对全世界公开访问。

### 方式 B：Vercel / Cloudflare Pages

将本目录直接拖拽或通过 Git 导入 Vercel / Cloudflare Pages，框架选择 `Other / Static`，输出目录留空（根目录）即可自动部署并绑定自定义域名。
