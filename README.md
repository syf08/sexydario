# Sexydario

一个可交互的 Live2D 软体对象展示页面。

线上地址：[sexydario.pages.dev](https://sexydario.pages.dev)

![页面预览](preview.png)

## 项目特点

- 单文件 HTML，可直接在浏览器中打开
- 支持跟随视线、拖动挤压和点击回弹
- 支持标准、流汗和吐舌三种状态
- 适配桌面、平板和手机屏幕

## 本地预览

最简便的方式是直接打开 `index.html`。也可以在当前目录启动本地服务器：

```bash
python -m http.server 8000
```

然后访问 <http://localhost:8000>。

## 参与贡献

欢迎提交 Pull Request。提交前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 部署

本项目通过 Cloudflare Pages 的 GitHub 集成部署：

- Production branch: `main`
- Build command: 留空或填写 `exit 0`
- Build output directory: `/`

合并到 `main` 后，Cloudflare Pages 会自动更新线上页面。

## 目录

```text
.
├── index.html
├── preview.png
├── README.md
├── CONTRIBUTING.md
└── .github/
    └── PULL_REQUEST_TEMPLATE.md
```
