# Project Seed

**把每天的小行动，种成一片森林。**

一个单文件、自带 AI 行动引擎的网页应用。不要求你先想清楚人生方向，只要求你今天做一个足够小的动作。

> Built in one day as a single HTML file — no build step, no dependencies, no backend.

## 它能做什么

- **每天给一个具体行动**：2–30 分钟、可验证，不需要你再想「第一步做什么」
- **完成后写一句真实记录**：AI 给你一段不空洞的反馈，而不是打分
- **记录会长成树**：成长树与转向树，9 棵同级树可以合成更高一阶
- **自主性模式**：不是永远被安排，而是偶尔邀请你自己设计下一步
- **长期方向 + 大事拆解**：把「想做一件大事」拆成能在几十分钟内完成的节点
- **营养值与森林图鉴**：长期进度看得见，但不会因为断更而枯萎

## 为什么做这个

大部分效率工具假设你已经知道要去哪，只差执行。但很多人卡住的不是执行，是方向。

Project Seed 反过来：先做一个足够小的动作，方向在做的过程中慢慢变清楚。走错也是信息，中断不算失败。

## 快速开始

克隆或下载后，直接双击 `index.html` 就能用；想用本地服务器：

```bash
python3 -m http.server 8080
# 打开 http://localhost:8080
```

然后点右上角 **Settings**，填入你自己的 API Key，支持：

- OpenAI 兼容接口（OpenAI / DeepSeek / Kimi / Qwen / OpenRouter 等）
- Anthropic（Claude）
- Google Gemini

## 数据与隐私

- 所有记录只存在浏览器的 `localStorage`，不上传到任何服务器
- API Key 也只存在本机，请求由浏览器**直连**你选择的服务商
- 设置页可以导出 / 导入 JSON 备份，换设备不会丢
- ⚠️ 这是个人自用原型：Key 明文存在 localStorage。公开部署请加一层代理，永远不要把 Key 写进代码

## 部署

纯静态，只有一个文件。GitHub Pages、Vercel、Cloudflare Pages 指向仓库根目录即可。

## 已知限制

- 单文件原型，没有账号、云同步、原生 App 打包
- 任务质量取决于你用的模型，换模型效果会变
- 营养值、稀有度等数字是体验设计，不是科学测量

## License

[MIT](LICENSE) © Lang lang
