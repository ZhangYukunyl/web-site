# TIANMEI Filtration — 天津天美滤材工厂英文独立站

天津天美环保科技有限公司（制造商）＋义乌丰龙贸易（出口窗口）的多页英文企业站（B2B、无收费功能）：首页 + 产品中心 + 行业应用 + 关于我们 + 质量与服务 + 资讯洞察 + 联系我们。
纯静态、零依赖、零框架，部署在 Cloudflare Pages（免费）。

## 文件结构

```
web-site/
├── index.html          首页（Hero + 信任条 + 优势 + 精选产品 + 行业应用预览 + Insights 预览 + 关于摘要 + CTA）
├── products.html       产品中心（5 大分类、29 个产品，含行业典型值参数表）
├── applications.html   行业应用（7 大行业区块，每区块配场景/产品图）
├── about.html          关于我们（工厂主体 + 资质 + 出口流程 5 步 + 选择理由 + 产线实拍）
├── quality.html        质量与服务（质控 3 步 + 检验内容 + 出口支持）
├── insights.html       资讯洞察列表页（4 篇买家指南）
├── insights-*.html     4 篇指南文章页
├── dust-collection-filter-bag.html        产品详情页（8 个高频产品，均含规格表/FAQ/询盘）
├── air-filter-media.html
├── fiberglass-filter-media.html
├── replacement-filter-pad.html
├── flat-bed-filter-cloth.html
├── coffee-filter-paper.html
├── tea-bag-filter-paper.html
├── air-slide-fabric.html
├── functions/api/inquiry.js   询盘表单后端（Cloudflare Pages Function + Resend 发信）
├── js/site.js          流量统计加载器（填 token 后全站生效）
├── contact.html        联系我们（询盘表单：自动发信 + 邮件/WhatsApp 兜底 + FAQ 8 条）
├── css/style.css       全站共享样式（改一处，全站生效）
├── img/                17 张配图 + og-image.jpg（已压缩，共约 0.9 MB）
├── favicon.ico         网站图标（多尺寸）
├── apple-touch-icon.png  iOS 图标
├── favicon-512.png     高清图标源文件
├── sitemap.xml         站点地图（19 条 URL，提交 Google Search Console 用）
├── robots.txt          搜索引擎抓取规则
└── README.md
```

> 产品名与品类为行业通用分类；参数表为行业典型值（页面已标注 "typical values"），不虚构认证编号或实测承诺。产品图为 AI 生成示意图（已去水印）；行业场景图与产线图来源：天美官网公开素材，通用无品牌（如需替换为实拍图，直接覆盖 img/ 同名文件即可）。

## 上线前必须做的一件事

## 站点域名

正式域名：**https://www.filcloth.com**
Cloudflare Pages 默认域名：`filtercloth.pages.dev`（可保留作备用入口）

代码中的 canonical / og:url / og:image、`sitemap.xml`、`robots.txt` 均已指向 `https://www.filcloth.com`（共 31 处）。
若将来更换域名，搜索 `filcloth.com` 全局替换即可（6 个 html + sitemap.xml + robots.txt + 本 README）。

## 更新步骤（已部署过，后续照此操作）

1. 改完代码后，把修改的文件上传/推送到 GitHub 仓库**根目录**（注意保持 `css/`、`img/` 的目录结构）
2. Cloudflare Pages 检测到推送后自动重新部署，约 1 分钟生效
3. 若访问 404：确认文件在仓库根目录、Deployments 状态为 Success

## 询盘自动发邮件（已内置，激活需 2 步）

代码已就绪：`functions/api/inquiry.js`（Cloudflare Pages Function），表单提交后通过 Resend 直接把询盘发进邮箱；发信失败时表单自动降级为「邮件 / WhatsApp」兜底通道。

激活步骤（约 5 分钟）：
1. 注册 https://resend.com （免费 3,000 封/月）→ **API Keys → Create** 复制 `re_` 开头的 key
2. Cloudflare 控制台 → Workers & Pages → 本项目 → **Settings → Environment variables → Add**：
   - `RESEND_API_KEY` = 你的 key（Production）
   - `INQUIRY_FROM`（可选）= 如 `inquiry@filcloth.com`（需先在 Resend 验证 filcloth.com 域名，加 2 条 DNS 记录即可；不填则用测试发件人，只能发给你自己的注册邮箱）
3. 重新部署一次（Settings → Deployments → Retry 或随便推一个文件）

注意：默认发件人 `onboarding@resend.dev` **只能发给 Resend 账号注册邮箱**。若要发到其他邮箱（如 `zhangyukunyl@gmail.com`），要么让 Resend 注册邮箱就是收件邮箱，要么在 Resend 验证 `filcloth.com` 域名后把 `INQUIRY_FROM` 设为 `inquiry@filcloth.com`。

测试：打开 https://www.filcloth.com/contact 提交一条 → 邮箱收到即为成功；未配置 key 时应返回 503 并由前端降级到邮件/WhatsApp 兜底。完整操作卡见 `..\filcloth-optimization\遗留项激活清单.md`。

## 流量统计（已内置，填一个 token 即可）

全站页面已加载 `js/site.js`。推荐用 **Cloudflare Web Analytics**（免费、无 Cookie 弹窗）：
1. Cloudflare 控制台 → **Analytics & Logs → Web Analytics → Add a site** → 选 `www.filcloth.com` → 复制 token
2. 编辑仓库里的 **`js/site.js`**（GitHub 网页上直接点文件 → 铅笔编辑），把 token 粘到 `CF_ANALYTICS_TOKEN = ""` 引号里 → Commit
3. 约 1 分钟后全站开始记录访问

如需 GA4，把 `G-XXXXXXXXXX` 填进同文件的 `GA4_MEASUREMENT_ID` 即可。

## 修改站点内容

- 联系方式 / 公司名：搜索 `zhangyukunyl@gmail.com`、`152259`、`TIANJIN TIANMEI` 全局定位
- WhatsApp 号码：搜索 `wa.me/8615225911240`（浮动按钮 + 联系页），号码变更需同步修改
- 导航栏：每个页面的 `<nav class="main">`，增删链接后同步修改所有页面
- 产品增删：编辑 `products.html` 中对应 `.card`；参数表行也在此文件
- 图片：替换 `img/` 下同名 jpg 即可，建议 1000px 宽左右、jpg 格式
- 新增页面：复制任一页面骨架，改 title/meta 与内容，并在所有页面导航和页脚加链接

## 上线检查清单

- [ ] 浏览器打开 `index.html`，逐个点击导航测试 11 个页面互链
- [ ] 测试询盘表单（Send Inquiry → 出现感谢提示；或降级到邮件/WhatsApp 兜底按钮）
- [ ] 手机端浏览首页与产品页（响应式已适配）
- [x] 域名已绑定并替换：www.filcloth.com
- [ ] Google Search Console 提交 https://www.filcloth.com/sitemap.xml

## 可选升级（需要时再说）

- 询盘表单自动发邮件到 Gmail：Cloudflare Pages Functions + Resend（免费 3,000 封/月）
- WhatsApp 直达按钮已有（右下角浮动）；可再加 Google Analytics 统计

## 2026-11-20 SEO 优化（重要：URL 体系已改）

- **线上最终 URL 不带 `.html`**：Cloudflare Pages 的 Pretty URLs 会把 `/about.html` 308 到 `/about`。全站 canonical / og:url / sitemap / JSON-LD / 内链已统一写成无扩展名 URL；源文件仍保留 `.html` 文件名。
- **新增 `_redirects`**：19 条 `.html → 无扩展名` 的 301，不再依赖 Cloudflare 的 Pretty URLs 开关。部署时务必一起上传。
- **新增 `404.html`**（`noindex`）：2026-11-26 线上复核已生效——不存在的路径返回 HTTP 404 并显示天美版 404 页，无需再调整 Cloudflare SPA fallback。
- **本地预览必须用服务，不要双击打开文件**：内链已改为绝对路径（如 `/about`），直接 `file://` 打开会跳错。用 `python C:\Users\Administrator\WorkBuddy\2026-10-21-14-53-45\_tools\serve_pretty.py 8900`，然后访问 `http://127.0.0.1:8900/`；该脚本会把无扩展名 URL 映射回 `.html` 文件。
- **维护提醒**：以后新增页面，除了改导航/页脚/sitemap，还要在 `_redirects` 补一条 301，并把 canonical / og:url 写成无扩展名 URL。
- 审计证据与完整改动说明：`C:\Users\Administrator\WorkBuddy\2026-10-21-14-53-45\filcloth-optimization\优化报告.md`。
- 回滚：改动前完整备份在 `..\_backup_before_seo_20261120\`，或用 `git checkout -- .`。

## 2026-11-29 SEO 微调（收录诊断后）

- 线上复核：19 个 sitemap URL 全部 200、canonical 自指、robots 允许、404 正确返回 404、`*.html` 301 规范化；抓取无障碍。
- 本次改动：404 页删除指向首页的 canonical；9 个 FAQ 页补 FAQPage JSON-LD；精简 14 个过长 title / 15 个过长 description；products 页 5 个分类标题 h3→h2；sitemap lastmod 更新；**新增 `_headers` 给 `*.pages.dev` 加 noindex**。
- **`_headers` 说明**：Cloudflare 只自动给「预览部署」加 noindex，生产别名 `filtercloth.pages.dev` 默认可被索引（实测 200 且无 X-Robots-Tag），会与正式域名形成重复内容。该文件只对 `*.pages.dev` 生效，正式域名不受影响；**绝不要把规则改成 `/*`**，那会让全站被 noindex。上传部署后用 `curl -sSI https://filtercloth.pages.dev/` 确认出现 `x-robots-tag: noindex`。
- 备份：`_backup_before_seo_20261129/`；更新包：`web-site-SEO更新包-20261129.zip`。
- 校验：`python _tools/verify_site.py` 应为 0 错误；`python _tools/audit_local_seo.py` 复查长度。
- **注意**：这些页面级微调不会直接带来收录，收录动作见 `SEO收录诊断与优化清单-filcloth.md`（GSC 提交 + Bing/IndexNow + 外链）。
