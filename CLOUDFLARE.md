# Cloudflare Pages 部署说明

这个项目是纯静态前端：`index.html`、`styles.css`、`js/` 和 `assets/` 都可以直接由 Cloudflare Pages 托管。

## 需要使用的 Cloudflare 产品

- Pages：需要，用来托管网页。
- Workers：不需要。当前游戏逻辑、抽卡和存档都在浏览器内完成。
- R2：不需要。图片资源已经在仓库的 `assets/` 目录内，Pages 会直接分发。

只有在之后想做账号系统、排行榜、云端存档、素材后台上传时，才需要再加 Workers、D1、KV 或 R2。

## Pages 连接 GitHub 仓库

1. 将本项目推送到你的空仓库 `keithhegit/Anime-Gacha`。
2. 在 Cloudflare 控制台进入 `Workers & Pages`。
3. 选择 `Create application` -> `Pages` -> `Connect to Git`。
4. 选择仓库 `keithhegit/Anime-Gacha`。
5. 构建设置填写：
   - Framework preset: `None`
   - Build command: 留空
   - Build output directory: `/`
   - Root directory: `/`
6. 保存并部署。

部署完成后，Cloudflare Pages 会直接提供首页、脚本和图片资源。

## 本地或命令行预览

如果你安装了 Wrangler，可以在项目根目录运行：

```bash
npx wrangler pages dev .
```

也可以不用 Wrangler，直接用任意静态服务器：

```bash
python -m http.server 8080
```

然后访问 `http://localhost:8080`。

## 可选：命令行直接发布到 Pages

如果不通过 Git 监听，也可以手动上传：

```bash
npx wrangler pages deploy . --project-name anime-gacha
```

但你已经计划让 Pages 监听 GitHub 仓库，所以推荐使用 Git 集成。
