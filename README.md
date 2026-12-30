# 恒贝仓 · hengbeicang

一个托管在 GitHub Pages 上的纯静态站点。

- **在线地址**：https://hengmeinuo6688.github.io/hengbeicang/
- **仓库地址**：https://github.com/hengmeinuo6688/hengbeicang
- **所属账号**：`hengmeinuo6688`（公开仓库，默认分支 `main`）
- **用途**：个人资料入口页 —— 把自己做好的文件放进来，用同一个网址在手机或电脑上随时打开查看

## 目录结构

```text
.
├── README.md                          # 本说明文件（不会发布到站点）
├── site/                              # 站点源码与发布产物目录（只发布这里的内容）
│   ├── index.html                     # 资料页首页，文件列表入口
│   ├── files/                         # 放 PDF、Word、PPT 等可下载/查看的资料（按需新建）
│   └── images/                        # 放图片（按需新建）
└── .github/
    └── workflows/
        └── deploy-pages.yml           # GitHub Actions 自动发布配置
```

发布时只上传 `site/` 目录，仓库根目录的 `README.md` 等文件不会出现在站点上。

## 技术栈与发布机制

- 纯静态 HTML，无构建步骤、无第三方依赖
- 仓库 **Settings → Pages → Source** 设为 **GitHub Actions**（不是 `Deploy from a branch`）
- 向 `main` 分支 push 时，`.github/workflows/deploy-pages.yml` 自动执行：
  `checkout@v7` → `configure-pages@v6` → `upload-pages-artifact@v5`（`path: site`）→ `deploy-pages@v5`
- 也支持在 Actions 页面手动点 `Run workflow` 触发

## 本地预览

在仓库根目录执行：

```bash
python -m http.server 8000 --directory site
```

浏览器打开 http://localhost:8000 查看效果。

## 更新站点

1. 修改 `site/index.html`（可自行增加 CSS / JS / 图片，全部放在 `site/` 内，资源用相对路径）
2. 本地预览确认无误
3. 提交并推送：

```bash
git add site
git commit -m "update site"
git push
```

push 后约十几秒，Actions 自动发布，刷新在线地址即可看到更新。

## 回滚

- **恢复线上版本**：在 Actions 页面重跑上一个成功的 workflow run；或 `git revert <commit>` 后 push
- **停用站点**：仓库 Settings → Pages，把 Source 停用

## 访问速度说明

国内直连 `*.github.io` 首字节通常在 5–7 秒。如需加速，可为仓库绑定自定义域名并前置 CDN 回源（SSL 设为 Full/Strict）。注意：Gitee Pages 已下线，不能作为替代托管。
