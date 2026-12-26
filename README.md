# Jevon Zhu · Power BI 站点入口

线上地址：<https://ipowerbi.icu/>

四个站点的统一首页：

- **人人都爱 Power BI** — <https://ipowerbi.mysxl.cn/>
- **Power BI 作品集** — <https://ipowerbi.icu/AIA-PowerBI-Portfolio/>
- **PBI 报表开发平台** — <https://ipowerbi.icu/L2-data-platform/>
- **智能问数** — <https://app.ipowerbi.icu/>（登录页公开，目前需要口令访问）

页面按「一屏一站」组织：首屏讲人，随后教学站、作品集、平台、智能问数各占一屏，接着是「做报表的方法」、关于和联系。首页「关于」只留一段自述和照片，完整介绍（经历、客户原话、能力与技术）在 `power-bi-consultant/#about`。亮色底、Power BI 黄作签名色、黑色胶囊按钮。

## 本地打开

直接双击 `index.html`（图片、样式、脚本均为相对路径）。字体不依赖任何 CDN：拉丁字形用 `assets/fonts/` 里自托管的 Manrope（单个 24KB woff2，SIL Open Font License 1.1），中日韩文字走系统字体（PingFang SC / 微软雅黑）。

`404.html` 用的是站点根路径（`/assets/...`），双击打开会丢样式，需要本地起一个静态服务器预览。

## 文件

```
index.html            页面结构（文案、链接都在这里）
power-bi-consultant/  通用服务页：个人经历（#about）、客户原话（#voices）、能力与技术（#stack），以及 Power BI 顾问 / 专家 / 开发者分别指什么、服务清单、方法、可核验作品、FAQ（全国可远程）
power-bi-report-development/  报表制作页：能做哪些报表、流程与周期、报价三档、交付物、FAQ
chengdu-power-bi-consultant/  面向「成都 Power BI 顾问」搜索词的落地页（服务、合作方式、FAQ、结构化数据）
llms.txt              给大模型 / AI 搜索的站点摘要（llmstxt.org 格式），含关键事实、主要页面与联系方式
llms-full.txt         完整站点文本（身份、服务、方法、FAQ、全部文章清单），供 AI 直接引用
long-chain/           长链任务分析演示汇报（54 页可翻页、自包含 HTML；由智能问数实测输出脱敏生成）
blog/                 博客：索引页与每篇文章（由公众号工作流同步生成）
blog/index.html       文章列表，按标签筛选
blog/<slug>/          单篇文章，图片已转 WebP
404.html              GitHub Pages 的 404 页，与首页同一套视觉
robots.txt            允许所有搜索引擎与 AI 爬虫抓取（显式列出 OpenAI / Anthropic / Perplexity / 豆包 / 百度等），并指向 sitemap
sitemap.xml           站点地图（首页 + 三个落地页 + 作品集 + 博客全部文章）
ca8fb82aa608eb6566678430c4a768a8.txt   IndexNow 密钥，Bing 主动推送验证用
scripts/indexnow.ps1  上线后把 URL 推给 Bing / Yandex
assets/site.css       全部样式
assets/lp.css         三个落地页共用的结构样式（.lp-*，依赖 site.css 的变量与导航/联系区）
assets/blog.css       博客与首页「最近写的」样式
assets/site.js        入场动画、导航高亮、移动端菜单、宣传片播放
assets/blog.js        博客的标签筛选、目录跟随、阅读进度
assets/analytics.js   GA4 / 百度统计 / Clarity 加载器（ID 在 index.html 底部）
_content/             内容营销计划与案例研究模板（下划线开头，GitHub Pages 不会发布）
assets/fonts/         自托管 Manrope 可变字体
assets/og-cover.jpg   社交分享卡片（1200×630）
assets/wechat-qr.webp 微信二维码（从名片图裁切，联系区使用）
assets/portfolio-promo.mp4   作品集宣传片（960×540 / 50 秒 / 1.8MB，无音轨）
assets/downloads/ChatBI-Android-0.7.1.apk  智能问数 Android 手机 App（3.1MB，Capacitor 壳，加载的就是 https://app.ipowerbi.icu）
```
assets/shots/*.webp   截图（WebP 为主，jpg 仅作旧浏览器兜底）
assets/shots/promo-poster.webp  宣传片封面帧
```

三张大图（`ip-home`、`pf-overview`、`platform-login`）有 `-1600` / `-800` 两档，靠 `srcset` + `sizes` 按屏幕挑；小图（`ip-factory`、`ip-sales`、`report-*`）只有一档 WebP。截图是 2026-11-05 从线上站点按 1600px 宽重截的。

## 长链任务分析演示（long-chain/）

首页「长链任务分析」板块链到的 54 页可翻页汇报，来自智能问数的一次真实输出。**不要手改 `long-chain/index.html`**，它由 `_content/long-chain/redact_deck.py` 从导出的原始 HTML 脱敏生成：

```powershell
cd _content\long-chain
python redact_deck.py <智能问数导出的原始汇报.html>
```

- `redact_deck.py`：品牌名、数据集名与 ID、经销商公司名、品牌型号统一换成代号，去掉导出环境自带的统计脚本，再补上站点导航与 SEO 元信息；脚本会做残留检查，命中敏感词直接报错
- 金额、页数、口径、DAX 查询原样保留，页与页之间的数字关系不变；原始导出 HTML 不入库（见 `.gitignore`）
- `gen_deck.py` / `gen_pages.py`：早先的合成数据版生成器，线上页面已不再使用，保留作模板参考
- `deck-style.css`：版式取自智能问数的汇报模板，页面自包含、不引外部资源

要换一份新汇报，重新导出后跑一遍 `redact_deck.py` 即可。

## 博客（公众号同步）

`blog/` 下所有页面由公众号工作流自动生成，不要手改：

- 源：`公众号工作流/drafts/<日期>/article.md`（frontmatter + Markdown）和同目录的 `cover.jpg`、`imgs/`。
- 生成器：`公众号工作流/scripts/sync_site.py`。
- 自动：`render.py` 排完版（封面与正文图就绪）就同步一次；`run_daily.ps1` 第 9 步再兜底一次。同步会生成页面、提交并推送到本仓库，GitHub Pages 收到推送后上线。
- 手动补跑（在公众号工作流目录）：

```powershell
& "$env:LOCALAPPDATA\pbi-wechat-venv\Scripts\python.exe" scripts\sync_site.py --all
& "$env:LOCALAPPDATA\pbi-wechat-venv\Scripts\python.exe" scripts\sync_site.py --all --push
```

每次同步会做这些事：

1. 每篇文章生成 `blog/<slug>/index.html`，Markdown 转 HTML，代码块、表格、图片、目录都排好。
2. 正文图片和封面转 WebP（宽 ≤1280，质量 82/85），放进 `blog/<slug>/img/`；源图没变就跳过。
3. 生成标签聚合页 `blog/tag/<slug>/index.html`：篇数 ≥ 2 的标签才单独成页（`TAG_MIN_POSTS`），slug 与导语在 `sync_site.py` 的 `TAG_SLUGS` / `TAG_INTROS` 里维护；新标签先在 `TAG_SLUGS` 登记英文 slug。文章头部的标签、博客索引底部的「按标签浏览」和标签页的「相关标签」都链到这些聚合页。
4. 重建 `blog/index.html` 和 `sitemap.xml`（含标签页与 `chengdu-power-bi-consultant/` 落地页），并更新首页 `BLOG:START` / `BLOG:END` 之间的「最近写的」三张卡。
   同时刷新 `llms-full.txt` 里 `BLOG_LIST:START` / `BLOG_LIST:END` 之间的文章清单，以及 `llms.txt` / `llms-full.txt` 里的篇数；博客页脚统一带「成都 Power BI 顾问」内链。
5. 文章被删掉时，清掉 `blog/` 下对应的旧目录（清单记在 `blog/.manifest.json`）；标签篇数跌破门槛时清掉对应标签页。

文章地址：`https://ipowerbi.icu/blog/<slug>/`，标签页地址：`https://ipowerbi.icu/blog/tag/<slug>/`。slug 优先用 frontmatter 的 `slug`，其次 `plan_topic`，老文章在脚本的 `SLUG_MAP` 里写死。不想让某篇上站时，删掉或改名它的 `article.md` 再跑一次即可。

文章页的内链会做一次映射：正文里的 `/services/`、`/contact/` 等栏目路径改到首页对应锚点，避免生成死链。

## 部署

放到任意静态站点即可，无需构建：

- GitHub Pages：把整个目录推到仓库根目录，或 `docs/` 并在仓库设置里指定。
- `404.html`、`robots.txt`、`sitemap.xml` 必须放在站点根目录才会生效。
- 仓库根目录的 `CNAME` 已绑定 `ipowerbi.icu`，GitHub Pages 会把旧地址 `jevonzhu2008-star.github.io` 301 到新域名。各站点的绝对链接统一用 `https://ipowerbi.icu/`。

## 访问统计

三个后台都用同一套代码接：ID 填在 `index.html` 底部的 `window.SITE_ANALYTICS`，留空就不加载、不发请求。

```js
window.SITE_ANALYTICS = {
  ga4: '',     // Google Analytics 4 衡量 ID，形如 G-XXXXXXXXXX
  baidu: '',   // 百度统计 hm.js? 后面那串，通常 32 位
  clarity: ''  // Microsoft Clarity 项目 ID，十位左右的字母数字
};
```

- 脚本在页面 `load` 之后空闲时才注入，不影响首屏；本地预览和开了 Do Not Track 的访问直接跳过。
- Meta Pixel 没接：它是给 Facebook / Instagram 广告投放做转化归因的，站点不投 Meta 广告，装了只是多一个追踪器。
- 三个后台都在国内可访问；Clarity 有会话录制和热力图，敏感页面（如智能问数工作台）不要复用这段代码。

已埋的转化事件（GA4 事件名 / 百度统计事件）：

| 动作 | GA4 | 百度统计 | Clarity |
| --- | --- | --- | --- |
| 点「复制」微信号 | `wechat_copy` | `wechat_copy` | `wechat_copy` |
| 点开微信二维码 | `wechat_qr_open` | `wechat_qr_open` | `wechat_qr_open` |
| 点去外部站点（作品集、平台、智能问数等） | `outbound_click`（带域名） | `outbound_click` | `outbound_click` |
| 点「下载 Android App」（`index.html` 里 `#site-finance-app` 那一屏） | `app_download` | `app_download` | `app_download` |

内容里带链接时统一加 UTM，GA4 里就能按来源看转化，规范见 `_content/内容营销计划.md`。

### 自建 IP 访问统计（stats.ipowerbi.icu）

GitHub Pages 是纯静态托管，拿不到访客 IP；GA4、百度统计、Clarity 也都按隐私规范抹掉 IP。所以另起一个 Cloudflare Worker 自己收日志，后台能看 IP 明细、地区、运营商、页面和来源，也能看 PV/UV 汇总。

- 上报脚本：`assets/stats.js`，所有页面在 `</body>` 前引用一次；本地预览和 Do Not Track 不上报。
- 服务端：`_content/analytics-worker/`（下划线开头，GitHub Pages 不发布）。Worker + D1 数据库，代码见 `src/`。
- 后台：`https://stats.ipowerbi.icu/admin`，口令登录，数据存 Cloudflare D1。
- 同 IP 同页面 60 秒内只记一次，另有每分钟频率上限，防刷新和脚本刷量。
- IP 属个人信息：后台默认打码，只有本人口令能看原始值；明细和导出文件不要外传。

首次部署：
```powershell
cd _content\analytics-worker
npx wrangler login
npx wrangler d1 create ipowerbi_stats          # 把输出的 database_id 填进 wrangler.toml
npx wrangler d1 execute ipowerbi_stats --remote --file=schema.sql
npx wrangler secret put ADMIN_PASSWORD          # 后台口令
npx wrangler secret put SESSION_SECRET          # 随机长串，给登录 Cookie 签名
npx wrangler deploy
```
改代码后只需重新 `npx wrangler deploy`；页面侧不用动。

## 搜索引擎收录

页面本身已经做了：唯一 H1（首页含「成都 · Power BI 顾问」、落地页 H1 直接是「成都 Power BI 顾问」、博客索引含「Power BI 实战笔记」关键词）、canonical、OG / Twitter 卡片、`geo.*` 地理标记；`Person` / `WebSite` / `ProfilePage` / `Service` / `ProfessionalService` / `WebPage` / `BreadcrumbList` / `FAQPage` 结构化数据；博客每篇带 `BlogPosting` + `BreadcrumbList`，索引页带 `CollectionPage` + `ItemList` + `BreadcrumbList`；长链演示页补齐了 OG / Twitter / `WebPage` + `BreadcrumbList`。sitemap 收录首页、成都 Power BI 顾问落地页、作品集、平台、长链页、博客索引与全部文章（含每篇封面图），robots.txt、IndexNow 密钥，以及「服务」和「常见问题」两块正文内容。

### 面向 AI 搜索（GEO）

- `robots.txt` 用 `*` 放行全部抓取，并显式列出 OpenAI（OAI-SearchBot / ChatGPT-User / GPTBot）、Anthropic（ClaudeBot / Claude-SearchBot / Claude-User）、Perplexity、Google/Bing、Apple、字节（Bytespider）、百度、搜狗、神马、360 等爬虫，统一 `Allow: /`。
- `llms.txt` 是站点摘要（关键事实、主要页面、服务、联系方式）；`llms-full.txt` 是完整文本，适合被整段引用。文章清单和篇数由 `sync_site.py` 自动同步。
- 三个落地页共用 `assets/lp.css`，各自带 `FAQPage` + `BreadcrumbList` + `Service`/`ProfessionalService`：
  - `power-bi-consultant/` — 通用词「Power BI 顾问 / 专家 / 开发者」，也是完整的个人介绍页（关于、客户原话、能力与技术）；含四个角色的区别解释、服务清单、可核验作品与 FAQ；首页首屏、首页「关于」与所有博客页脚链到它。
  - `power-bi-report-development/` — 「Power BI 报表制作 / 报表开发 / 外包」，含六类报表、流程周期、三档报价区间、交付物清单。
  - `chengdu-power-bi-consultant/` — 「成都 Power BI 顾问」，含本地合作方式与地址坐标。
- 首页标题用「Power BI 顾问 · 报表制作专家 Jevon Zhu｜成都 · 全国可远程」，覆盖不带城市的模糊词；服务区的 6 项在不同页面用同一套口径描述。
- 首页与博客里的事实（电话、微信、地址、年限、作品数）要和落地页保持一致；改一处时一起改。博客正文里的 `/portfolio/` 链接统一改写到作品集地址，不再产生 404。

剩下的是在各站长平台登记，都要用你自己的账号，做一次即可：

| 平台 | 入口 | 要做的 |
| --- | --- | --- |
| Google | Search Console | 添加「网址前缀」资源 → 用 HTML 标记验证（值填进 `index.html` 里 `google-site-verification` 的注释）→ 提交 `sitemap.xml` |
| 必应 | Bing Webmaster Tools | 可从 Search Console 直接导入；也可以添加站点后 HTML 验证 → 提交 sitemap |
| 百度 | 百度搜索资源平台 | 添加站点 → HTML 标签验证（`baidu-site-verification`）→ 提交 sitemap → 在「链接提交」里配主动推送 |

验证用的 `<meta>` 已经在 `index.html` 的 head 里留了注释位，拿到值后取消注释填进去。

每次改版推上线后，可以主动推一次 Bing：

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\indexnow.ps1
```

百度同样有主动推送，配额每天 10 条左右：

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\baidu-push.ps1
```

推送 token 属于敏感信息，不写进仓库：放在项目根目录的 `.baidu-token` 文件里（已加进 `.gitignore`），或者设置环境变量 `BAIDU_PUSH_TOKEN`。

### 关于百度

站点已绑定自有域名 `ipowerbi.icu`，百度不再受 `github.io` 主域站点数限制，按上面的清单添加站点、验证、提交 sitemap 即可。

百度对国内访问速度敏感；如果以后希望排名更稳，可以把站点迁到国内托管（域名备案 + 阿里云 OSS / 腾讯云 COS + CDN）。

必应和谷歌按上面的清单提交，通常几天到两周内收录。

## 域名与四站统一

`https://ipowerbi.icu/` 是四个站点的统一入口（其中教学站托管在第三方平台 `ipowerbi.mysxl.cn`）：

- 本站：`https://ipowerbi.icu/`
- 作品集：`https://ipowerbi.icu/AIA-PowerBI-Portfolio/`
- 平台：`https://ipowerbi.icu/L2-data-platform/`

根站绑定自定义域名后，同在 `jevonzhu2008-star.github.io` 下的项目站点会自动跟随到新域名，旧地址由 GitHub 301 过去。

仍待办：教学站 `ipowerbi.mysxl.cn` 还在第三方平台，内容不在本仓库，视觉和加载方式由平台决定。把教学站迁进本仓库的子路径（如 `/ipowerbi/`），复用 `assets/site.css`，四站才算真正同一套视觉。需要 mysxl 站点的导出或原稿。

## 修改

- **换截图**：重截 16:10 的 1600×1000 原图，导出 `-1600.webp`、`-800.webp` 两档（小图单档）；jpg 兜底保持同名同比例。`<img>` 上的 `width`/`height` 只是占位比例，跟着改成 1600×1000 即可。
- **改文案**：首屏在 `.hero`，四个站点在 `.panel`，工作方法在 `.steps`，关于（首页精简自述）在 `.about`，完整介绍在 `power-bi-consultant/index.html` 的 `#about` / `#voices` / `#stack`。
- **换链接**：按钮和帧的 `<a href>` 指向对应页面；公开报表用的是 `app.powerbi.com/view` 的公开地址。
- **换 App 版本**：新 APK 放进 `assets/downloads/`，改 `index.html` 里 `#site-finance-app` 那一屏的下载链接、版本号、大小，以及 JSON-LD 里 `MobileApplication` 的 `softwareVersion` / `downloadUrl` / `installUrl`，再同步 `llms.txt`、`llms-full.txt` 与 README 里的 APK 路径；旧 APK 删掉，避免仓库越攒越大。
- **换分享卡片**：`assets/og-cover.jpg` 固定 1200×630，改文案后重出一张，并同步 `index.html` 里的 `og:image` / `twitter:image`。

## 已知取舍

- 截图是 2026 年 11 月抓取的真实页面，站点改版后需要重截。
- 平台登录页公开可见，工作台需要账号；首页只展示登录页并注明「账号授权后访问」。
- 作品集区块放的是宣传片：静音、循环、`preload="none"`，滚到附近才开始下载播放；开了减少动效或省流量模式时只显示封面帧。
- 原始素材 `promo.mp4`（47MB / 1080p）不进仓库，已写进 `.gitignore`；改片后重新压一版 `assets/portfolio-promo.mp4` 并重出 `promo-poster.webp` 即可。
