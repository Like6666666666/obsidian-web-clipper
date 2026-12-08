## Installation & Usage

1. Copy `main.js` and `manifest.json` into `<vault>/.obsidian/plugins/ob-web-clipper/`.
2. Restart Obsidian and enable **Page Clipper** in Settings → Community plugins.
3. Run `Clip URL` from the command palette, paste a link, and the cleaned Markdown lands in `剪藏/` with frontmatter (title, author, date, source URL). Images are downloaded into the vault when enabled.

Site rules cover Zhihu, WeChat, CSDN, Juejin, V2EX, Discourse forums, Medium and others; anything else falls back to Mozilla Readability. Nothing is fetched until you start a clip.

# 网页剪藏 Web Clipper

把文章、博客、知乎、公众号、论坛的正文抓下来，转成干净的 Markdown 存进库，图片可选本地化，支持批量队列。

Obsidian plugin: clip articles, Zhihu, forums and blogs into Markdown with site-specific rules, Readability fallback, local image download, batch queue, optional AI summary.

## 支持站点

知乎、微信公众号、CSDN、掘金、V2EX、贴吧、简书、博客园、少数派、B 站专栏、豆瓣、GitHub、Reddit、Hacker News、Discourse 论坛、Medium、Substack，其余站点走通用规则（Readability 提取正文）。

## 抓取策略

1. 站点规则表命中（`SITE_RULES`）→ 用该站的标题/作者/时间/正文选择器
2. 没命中 → Mozilla Readability 提取正文
3. 正文过短或被判为拦截页（验证码/登录/404）→ 可选走 Jina 兜底
4. HTML → Markdown：保留标题层级、列表、表格、代码块、图片；块之间不留多余空行

## 命令

剪藏网址（弹窗输入）/ 剪藏剪贴板链接 / 批量剪藏 / 重新剪藏当前来源

## 设置

剪藏目录、附件目录、模板路径、文件名格式、是否下载图片与上限（默认 40）、是否用 Jina、跳过已存在、是否加来源页脚、AI 摘要开关（默认关，可指向本地 Ollama）。

## 安装

手动：把 `main.js`、`manifest.json` 放进 `<仓库>/.obsidian/plugins/ob-web-clipper/`，重启 Obsidian 后启用。`main.js` 已打进 Readability，无需额外依赖。

## 配套

- `ob-office-hub`：面板顶部粘贴网址即可剪藏
- `ob-fixed-templates`：剪藏模板与 frontmatter
- `ob-code-assist`：代码块工具

完整仓库：https://github.com/Like6666666666/obsidian-office-toolkit

## 许可

MIT
