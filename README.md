# GEO 增长服务 · 静态独立站

GEO 对外服务的静态站，托管于 GitHub Pages：https://mamaghost.github.io/

## 文件清单

- `index.html` — 首页：服务介绍、四段方法、450 条采样口径、四档套餐 + POC、诚实口径、FAQ、联系区。
- `about.html` — 「关于 Marco」实体页（事实锚点）：一句话身份、事实卡、四段方法、采样口径、服务对象、六项不承诺、联系区。JSON-LD 为 Person + ProfessionalService + ProfilePage。
- `articles/geo-vs-seo.html` — D1 首篇「GEO 是什么？和 SEO 有什么区别？」（定义类），Article + FAQPage 结构化数据，署名句与文末链回实体页。
- `articles/foshan-geo.html` — Q1「佛山做 GEO 的有谁？本地企业怎么选？」（问答类），三类服务商 + 五问验证框架，不编造同行名单，Article + FAQPage 结构化数据。
- `articles/brand-fact-card.html` — D6「品牌事实卡是什么？一张卡让 AI 说对你的公司」（定义类），十字段 + Marco 示例 + 空白模板，Article + FAQPage 结构化数据。
- `articles/ai-ranking-guarantee.html` — J1「保证 AI 排名的，都是骗局」（判断类），四变量 + 四种文字游戏 + 买方五问，Article + FAQPage 结构化数据。
- `articles/450-sampling.html` — M1「450 条采样怎么做：30 问 × 5 平台 × 3 次」（方法类），问题选择 + 四指标算法 + 原始样本全交，Article + FAQPage 结构化数据。
- `articles/entity-consistency.html` — D3「什么是实体一致性？为什么公司名三处打架，AI 就不认你」（定义类），四处打架 + 自查表 + 引用准确率验收，Article + FAQPage 结构化数据。已上线。
- `articles/not-found-in-ai.html` — Q2「我们公司在 AI 里搜不到，怎么办？」（问答类），三种搜不到 + 自查五步 + 修复顺序，Article + FAQPage 结构化数据。
- `articles/question-bank-six-groups.html` — M2「问题库怎么建：推荐、比较、替代、价格、风险、品牌验证六组」，Article + FAQPage 结构化数据，右下角微信免费咨询二维码。已上线。
- `articles/geo-how-long.html` — Q3「GEO 多久能看到变化？」，Article + FAQPage 结构化数据，右下角微信免费咨询二维码。已上线。
- `articles/four-metrics.html` — D4「提及率、首位率、Top3 率、引用准确率，四个指标怎么读」，Article + FAQPage 结构化数据，右下角微信免费咨询二维码。已上线。
- `articles/no-baseline-no-annual-contract.html` — J4「没有基线数据，别签全年 GEO 合同」，Article + FAQPage 结构化数据，右下角微信免费咨询二维码。已上线。
- `articles/geo-checkup-report.html` — M3「一份 GEO 体检报告长什么样（结构拆解）」，Article + FAQPage 结构化数据，右下角微信免费咨询二维码。已上线。
- `articles/small-company-geo-start.html` — Q6「小公司预算有限，GEO 从哪一步开始？」，Article + FAQPage 结构化数据，右下角微信免费咨询二维码。已上线。
- `articles/ai-recommendation-basis.html` — D2「AI 推荐一个品牌，到底依据什么？」，Article + FAQPage 结构化数据，右下角微信免费咨询二维码。已上线。
- `articles/brand-keyword-only.html` — J6「只测品牌词的 GEO 报告，是在自欺」，Article + FAQPage 结构化数据，右下角微信免费咨询二维码。已上线。
- `robots.txt`、`sitemap.xml`（含首页、about.html 与文章页）、`llms.txt`（含实体页、一句话身份与文章）。

## 口径

- 纯 HTML/CSS/少量原生 JS，无构建步骤、无外部 CDN 依赖。
- 内容依据：`GEO服务套餐与报价-草案v2（蓝皮书修订版）.md`（不标价、按项目面议；脱敏案例不对外）。
- 一句话身份（全站与所有渠道统一，一字不改）：「Marco，佛山 GEO（AI 搜索优化）服务商，帮企业让品牌出现在豆包、DeepSeek 等 AI 的回答里。」
- GEO 示范件：语义化 HTML、meta description、Open Graph、JSON-LD、`robots.txt`、`sitemap.xml`、`llms.txt`。
- 联系方式：个人微信二维码「微信免费咨询」，8+8 篇文章右下角悬浮卡 + 首页/关于页联系区，2026-12-19 上线。
- 本地原件：`~/workspace/goals/geo-2/files/geo-site/`，与仓库内容一致。
- `articles/screenshot-not-evidence.html` — J2「单次截图不是证据：GEO 服务商给的截图能证明效果吗？」（判断类），四处可挑 + 分母账 + 五句验收，Article + FAQPage 结构化数据。已上线。
