# 项目维护说明 · 经络穴位速查

> 这份文档是项目的"交接底稿"。目的是：**无论以后用什么工具、什么环境接手，打开这个仓库就能拿到完整上下文**，不依赖任何一次对话的本地记忆。
> 任何人改动本项目前，请先读完这份文档并严格遵守其中的强制约定。

---

## 1. 项目是什么

一个中医经络穴位查询工具，纯静态网页，无后端、无数据库、无追踪。功能包括：110 个常用穴位的定位/取穴/主治/手法/禁忌、经络循行、真人取穴彩图、症状配穴、手指同身寸图解、本地收藏。支持 PWA（手机桌面图标 + 离线缓存）。

内容仅供日常保健参考，不能替代医生诊疗。穴位定位按国家标准《腧穴名称与定位》(GB/T 12346) 通行表述整理；孕妇禁按穴（合谷、三阴交、肩井、昆仑、至阴、次髎等）已在页面标红。

---

## 2. 在线地址（两个，内容相同）

| 用途 | 地址 | 说明 |
| --- | --- | --- |
| 主站 | https://mjphd66-alt.github.io/acupoint-guide/ | GitHub Pages，海外/有代理访问更稳 |
| 国内镜像 | https://acupoint-guide-cn.app.workbuddy.host/?sharecode=KEZEGQJMGK | 国内直连；**`?sharecode=...` 是访问凭证，发出去必须带整串**，否则静态资源 403 |

两个都是公开链接，任何人打开即用，无需登录。
国内若打不开主站，改用镜像；镜像的更多维护细节见第 5 节。

---

## 3. 本地文件布局与标准同步流程（强制）

三份文件必须保持一致：

| 位置 | 作用 |
| --- | --- |
| `C:\Users\86189\WorkBuddy\2026-12-14-09-30-10\经络穴位速查.html` | **工作区源文件**（改内容的源头） |
| `C:\Users\86189\WorkBuddy\2026-12-14-09-30-10\`（manifest / sw / icons / assets） | 工作区的 PWA 与图片原件 |
| `D:\AI\acupoint-guide\` | **发布目录**（`index.html` + `assets/` + `icons/` + `manifest.webmanifest` + `sw.js` + `README.md` + 本文档），git 仓库就在这里 |

**铁律：任何改动都必须同步到 GitHub 线上，绝不能只改本地。** 标准流程：

1. 编辑工作区源文件 `经络穴位速查.html`。
2. 复制到发布目录：`cp 工作区/经络穴位速查.html D:\AI\acupoint-guide\index.html`。
   （PWA/图片若有改动，同样同步到发布目录对应位置。）
3. 在 `D:\AI\acupoint-guide` 里 `git add -A` 并 `git commit`（身份 `phd6666 <v6orlcpes@mm.judylsgno.com>`）。
4. `git push origin main` → GitHub Pages 自动部署，约 1 分钟生效。
5. **校验**：用 `md5sum`（忽略 `\r`）比对工作区源文件、发布目录 `index.html`、线上 `index.html` 三者必须一致。
6. **同步国内镜像**（见第 5 节）——镜像不会自动跟随 GitHub，必须手动重新部署。
7. 把本次改动摘要追加到工作区记忆 `C:\Users\86189\WorkBuddy\2026-12-14-09-30-10\.workbuddy\memory\YYYY-MM-DD.md`。

> 注意：用户明确要求"写进项目记忆的内容也要在 GitHub 上"。因此凡是要长期记住的约定/信息，都应写进本仓库的文档（README 或本文件），而不是只写进本地日志。本地日志只是过程记录。

---

## 4. 本机 git 推送要点（换机器请按实际情况调整）

- 全局代理是 `127.0.0.1:7897`；另一个可用端口是 `127.0.0.1:49838`。两个端口都可能随机出现 `CONNECT tunnel failed 502` 或 `schannel: server closed abruptly`，**失败就换另一个端口重推**。
- 推送建议带参数，避免中途超时：
  ```
  git -c http.proxy=http://127.0.0.1:7897 -c http.postBuffer=524288000 -c http.lowSpeedLimit=1 -c http.lowSpeedTime=60 push origin main
  ```
- 凭据助手已通过 `gh auth setup-git` 配好（gh 账号 `mjphd66-alt`）。
- 分支 `main`，Pages 配置：source = main / 根目录，HTTPS 已强制。

---

## 5. 国内镜像的维护（重点坑）

- 用内置发布能力 `workbuddy_sites_deploy` 部署 `D:\AI\acupoint-guide`（static），得到的链接见第 2 节。
- **镜像不会自动跟随 GitHub 更新**：改完 GitHub 后，必须重新 deploy 同一目录才会更新；重新 deploy 会复用同一个应用，链接/sharecode 保持不变。
- **鉴权坑**：该平台静态资源（manifest / sw / 图片）必须带 `?sharecode=KEZEGQJMGK` 才返回 200，裸路径一律 403。页面内部用相对路径请求会自动继承 sharecode 上下文，所以页面和图片显示正常；但外部直接拼资源 URL 时必须带上分享码。
- 管理入口：WorkBuddy「设置 — 数据管理 — 应用」。
- Gitee Pages 已于 2024 年停服，不要再考虑；Vercel / Cloudflare 默认域名国内不稳定。

---

## 6. 网站结构与 PWA

- 页面 5 个标签：穴位查询 / 经络循行 / 穴位图谱 / 症状速查 / 取穴与手法。
  - 「穴位图谱」由原「体表图谱」「穴位图谱」「写实彩图」三板块合并而成。
  - 旧深链 `#body` / `#photo` 通过别名映射到 `#atlas`，不会失效。
- PWA 组成：`manifest.webmanifest`（standalone，主题色 `#a8453a`）、`icons/icon-192.png` 与 `icons/icon-512.png`、`sw.js`（缓存名 `jlmx-v1`；核心页预缓存，图片按需缓存；导航网络优先、资源缓存优先）。
  - 页面 head 有 theme-color / apple-mobile-web-app / manifest 引用；header 有 `#installBtn`（Android 弹安装提示、iOS 提示分享添加、已安装则隐藏）。
  - 改了静态资源想要客户端立刻刷新缓存时，把 `sw.js` 里的 `CACHE` 版本号递增（如 `jlmx-v2`）。

---

## 7. 图片与数据说明（详见 README）

- 图片全部在 `assets/`（约 253 个 WebP + `credits.json`），来源与许可的完整清单见 `README.md` 第 7 节。
- 早期 Wikimedia Commons 黑白古图已按用户要求移除，署名保留在 `assets/credits.json` 备查。
- 现用彩图均为用户提供的中医资料，仅用于个人学习整理，已压缩为 WebP。

---

## 8. 已知坑与经验

- `<figure>` 元素浏览器默认 `margin: 1em 40px` 会把图谱卡片压窄、标题截断。已在 `.atlas-card` 上加 `margin:0` 修复。排查这类布局问题，用无头浏览器 dump DOM 量 `scrollWidth/clientWidth` 比看截图更可靠。
- 本机 Bash/curl 对 Wikimedia 的 TLS 握手失败，PowerShell `Invoke-WebRequest` 正常（历史经验，若需再下载图片可用）。
- 无头浏览器 dump-dom 下 Cache API 异步回调不稳定，属测试环境限制，不代表 PWA 有问题。

---

## 9. 安全与免责

本项目为个人学习整理的科普工具，不构成医疗建议。急症请就医；艾灸、针刺、放血请勿自行操作。支付/账号等敏感信息不要写进本仓库（本仓库是 public）。分享码属于访问凭证，等同于链接的一部分，公开仓库里保留是为了让接手者知道完整地址。

---

*最后更新：2026-12-19*
