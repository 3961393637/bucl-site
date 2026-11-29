# 布CL 启动器 · 官网静态站（GitHub Pages 版）

预览页 `https://devfile.vip/preview/mf1fqz2k` 扒下来的独立静态站，已去掉平台依赖：
- 移除 `/devfile.js`、预览平台徽标、平台举报入口
- 页面里 8 个托管在 media.doubao.com 的图片/视频已下载到 `assets/`
- `base href` 去掉，改成纯相对路径，放哪个目录都能跑
- 现在整站零外链依赖（除 B 站播放器和网盘下载按钮）

## 目录

```
bucl-site/
├── index.html      官网单页（自包含，含内联样式与逻辑）
├── assets/         图片与演示视频（约 45MB，其中 asset_07.mp4 21MB）
├── .nojekyll       告诉 GitHub Pages 别走 Jekyll，保留 _ 开头文件
└── README.md
```

## 上线（3 步）

```bash
cd bucl-site
git init
git add -A
git commit -m "布CL 官网上线"
git branch -M main
git remote add origin https://github.com/<你的用户名>/bucl-site.git
git push -u origin main
```

然后仓库 → Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`，目录 `/ (root)` → Save。
约 1 分钟后访问：`https://<你的用户名>.github.io/bucl-site/`

> 想要短地址就建一个叫 `<你的用户名>.github.io` 的仓库，访问变成 `https://<你的用户名>.github.io/`。

## 绑自己的域名

1. 域名商加一条 CNAME：`bucl.top → <你的用户名>.github.io`
2. 仓库根目录新建 `CNAME` 文件，内容一行：`bucl.top`
3. Pages 设置里填 Custom domain，勾 Enforce HTTPS

## 下载链接怎么换

`index.html` 里搜 `夸克网盘` / `123 云盘`，把按钮的 `href` 换成自己的地址。
推荐放 GitHub Releases（单文件 2GB）：

```
https://github.com/<你的用户名>/bucl-site/releases/download/v4.30.1/bucl-setup.zip
```

## 注意

- 仓库越大克隆越慢，`assets/` 里 4 个 mp4 共 45MB。嫌重可以把视频挪到 Releases，`index.html` 里对应 `src` 改成 Release 直链。
- GitHub Pages 在中国大陆访问不稳定（`github.io` 常被墙或极慢）。玩家主要在国内的话，套 Cloudflare CDN，或改用 Gitee Pages / 国内对象存储。
- 大陆服务器必须 ICP 备案；GitHub Pages 属境外托管，不用备案。
- 不要把 B 站播放器换成自动播放，页面会很卡。
