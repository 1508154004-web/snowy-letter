# 雪夜来信 · 互动圣诞贺卡

一个为手机屏幕做的单页互动圣诞贺卡。无第三方依赖，打开就能玩，适合直接发链接给朋友。

## 体验流程

1. **拆信**：轻触火漆信封，雪夜场景亮起，音乐盒版《Jingle Bells》开始。
2. **下雪**：轻触玻璃球，球里的暴风雪真的会下起来。
3. **点灯**：逐颗点亮树上的五颗星星，每颗星对应一句祝福。
4. **拆礼物**：五颗星全亮后，树下出现礼物；拆开是一封写给她/他的信。
5. **传递**：在信末写上朋友和你的名字，生成专属链接，调用系统分享或复制。

## 专属链接

页面支持两个 URL 参数：

```text
https://你的地址/?to=小鹿&from=阿澈
```

- `to`：收信人称呼，最多 12 个字符，留空显示“特别的你”
- `from`：落款，留空显示“一个惦记你的人”

名字只在前端显示，不会上传或保存。页面里也有“写一封给朋友”的表单，可以直接生成这种链接。

## 文件

```text
index.html                 完整页面（HTML + CSS + SVG + JS 全内联）
cover.jpg                  1200×630 社交分享封面
robots.txt                 抓取配置
_headers                   Netlify 用的安全/缓存响应头（GitHub Pages 会忽略）
发布到GitHub.cmd          双击后粘贴 token，自动发布 GitHub Pages
启动临时预览.ps1          重新开一条 Cloudflare 临时公网链接
deploy_github_christmas.py GitHub Pages 发布脚本（被上面的 cmd 调用）
preview/                   手机、桌面、分享封面验收图
```

`index.html` 也可以单独发给对方，用浏览器打开即可离线运行；雪景、圣诞树、信纸、音乐全部由代码生成。

## 本地预览

```bash
python -m http.server 8091 --directory christmas
```

打开 `http://127.0.0.1:8091/`。

## 发布到 GitHub Pages（固定链接，推荐）

1. 双击 `发布到GitHub.cmd`。
2. 按提示打开 token 创建页，生成一个 classic token，勾选 **public_repo**。
3. 把 token 粘贴到窗口里，脚本会自动：创建仓库 → 上传文件 → 开启 Pages → 打印固定地址。
4. 发布完成后建议到 GitHub 后台删除这个 token。

也可以手动把 `index.html`、`cover.jpg`、`robots.txt` 上传到任意 GitHub 仓库，在 Settings → Pages 里选 `main` 根目录。

## 临时公网链接

双击 `启动临时预览.ps1`，会启动本地服务并开一条 `https://....trycloudflare.com` 的链接。  
这条链接不依赖 GitHub，但依赖这台电脑开着窗口，关掉就失效，适合临时给朋友看效果。

## 已做过的检查

- 390×844、320×568 手机视口逐屏截图，无横向溢出
- 1200×630 分享封面、1440×900 桌面布局
- 自动化点击链路：拆信 → 点 5 颗星 → 礼物 → 信纸 → 分享表单
- 支持 `prefers-reduced-motion`、键盘操作、弹层焦点管理与 `aria-live` 提示
- 无外部请求、无第三方脚本、无统计代码

## 上线后建议

部署脚本会自动把 `og:image` / `twitter:image` 改成完整网址。若手动上传，记得改成：

```html
<meta property="og:image" content="https://你的地址/cover.jpg">
```

这样微信、X、Telegram 等平台抓取链接时，才会显示那张圣诞树封面。
