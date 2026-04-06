<a href="https://github.com/VoltAgent/voltagent">
     <img width="1500" height="801" alt="claude-skills" src="https://github.com/user-attachments/assets/d012a0d2-cec3-4630-ba5e-acc339dbe6cf" />
</a>


<br/>
<br/>

<div align="center">
    <strong>精选开发者导向网站启发的 DESIGN.md 文件集合</strong>
    <br />
    <br />

</div>

<div align="center">

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![DESIGN.md 数量](https://img.shields.io/badge/DESIGN.md%20count-55-10b981?style=classic)
[![最近更新](https://img.shields.io/github/last-commit/VoltAgent/awesome-design-md?label=Last%20update&style=classic)](https://github.com/VoltAgent/awesome-design-md)
[![Discord](https://img.shields.io/discord/1361559153780195478.svg?label=&logo=discord&logoColor=ffffff&color=7389D8&labelColor=6A7EC2)](https://s.voltagent.dev/discord)

</div>
</div>

# Awesome DESIGN.md 中文版

将 DESIGN.md 复制到您的项目中，告诉 AI 代理"帮我构建一个这样的页面"，即可获得像素级还原、风格一致的 UI。


## 什么是 DESIGN.md？

[DESIGN.md](https://stitch.withgoogle.com/docs/design-md/overview/) 是 Google Stitch 提出的新概念。它是一种纯文本的设计系统文档，AI 代理（agent）可以读取它来生成视觉一致的 UI。

它只是一个 Markdown 文件。无需 Figma 导出、无需 JSON 模式、无需特殊工具。将其放入项目根目录，任何 AI 编程代理或 Google Stitch 就能立即理解您的 UI 应该如何呈现。Markdown 是 LLM（大型语言模型）最容易读取的格式，因此无需解析或配置。

| 文件 | 谁读取它 | 它定义什么 |
|------|---------|-----------|
| `AGENTS.md` | 编程代理 | 如何构建项目 |
| `DESIGN.md` | 设计代理 | 项目的外观和感觉 |

**本仓库提供即用型的 DESIGN.md 文件**，提取自真实网站。



## 每个 DESIGN.md 包含什么

每个文件都遵循 [Stitch DESIGN.md 格式](https://stitch.withgoogle.com/docs/design-md/format/)，并包含扩展章节：

| # | 章节 | 内容说明 |
|---|------|---------|
| 1 | 视觉主题与氛围 | 情绪、密度、设计理念 |
| 2 | 调色板与角色 | 语义名称 + 十六进制色值 + 功能角色 |
| 3 | 排版规则 | 字体家族、完整的层级表格 |
| 4 | 组件样式 | 按钮、卡片、输入框、导航及状态 |
| 5 | 布局原则 | 间距比例、网格、留白理念 |
| 6 | 深度与层级 | 阴影系统、表面层级 |
| 7 | 该做与不该做 | 设计护栏和反模式 |
| 8 | 响应式行为 | 断点、触摸目标、折叠策略 |
| 9 | 代理提示指南 | 快速颜色参考、即用型提示词 |

每个网站包含：

| 文件 | 用途 |
|------|------|
| `DESIGN.md` | 设计系统（代理读取的内容） |
| `preview.html` | 视觉目录，展示色板、字体层级、按钮、卡片 |
| `preview-dark.html` | 深色表面的相同目录 |

### 如何使用


1. 将网站的 `DESIGN.md` 复制到您的项目根目录
2. 告诉您的 AI 代理使用它。


## 请求新的 DESIGN.md

[使用此模板打开 GitHub Issue](https://github.com/VoltAgent/awesome-design-md/issues/new?template=design-md-request.yml) 来请求为某个网站生成 DESIGN.md。


## 收录列表

### AI 与机器学习

- [**Claude**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/claude/) - Anthropic 的 AI 助手。温暖的陶土色点缀，干净的编辑式布局
- [**Cohere**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/cohere/) - 企业级 AI 平台。鲜艳的渐变，数据丰富的仪表板美学
- [**ElevenLabs**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/elevenlabs/) - AI 语音平台。深色电影感 UI，音频波形美学
- [**Minimax**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/minimax/) - AI 模型提供商。大胆的深色界面搭配霓虹点缀
- [**Mistral AI**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/mistral.ai/) - 开源权重 LLM 提供商。法式工程极简主义，紫色调
- [**Ollama**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/ollama/) - 本地运行 LLM。终端优先，单色简约
- [**OpenCode AI**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/opencode.ai/) - AI 编程平台。开发者为中心的深色主题
- [**Replicate**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/replicate/) - 通过 API 运行 ML 模型。干净的白色画布，代码优先
- [**RunwayML**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/runwayml/) - AI 视频生成。电影感深色 UI，媒体丰富的布局
- [**Together AI**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/together.ai/) - 开源 AI 基础设施。技术性、蓝图风格的设计
- [**VoltAgent**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/voltagent/) - AI 代理框架。虚空黑画布，翡翠绿点缀，终端原生
- [**xAI**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/x.ai/) - Elon Musk 的 AI 实验室。鲜明的单色，未来主义极简主义

### 开发者工具与平台

- [**Cursor**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/cursor/) - AI 优先代码编辑器。时尚的深色界面，渐变点缀
- [**Expo**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/expo/) - React Native 平台。深色主题，紧凑字间距，代码为中心
- [**Linear**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/linear.app/) - 工程师的项目管理。超极简，精准，紫色点缀
- [**Lovable**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/lovable/) - AI 全栈构建器。俏皮的渐变，友好的开发者美学
- [**Mintlify**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/mintlify/) - 文档平台。干净，绿色点缀，阅读优化
- [**PostHog**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/posthog/) - 产品分析。俏皮的刺猬品牌，开发者友好的深色 UI
- [**Raycast**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/raycast/) - 生产力启动器。时尚的深色 chrome，鲜艳的渐变点缀
- [**Resend**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/resend/) - 面向开发者的邮件 API。极简深色主题，等宽字体点缀
- [**Sentry**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/sentry/) - 错误监控。深色仪表板，数据密集，粉紫色点缀
- [**Supabase**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/supabase/) - 开源 Firebase 替代品。深色翡翠主题，代码优先
- [**Superhuman**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/superhuman/) - 快速邮件客户端。高级深色 UI，键盘优先，紫色光晕
- [**Vercel**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/vercel/) - 前端部署平台。黑白精准，Geist 字体
- [**Warp**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/warp/) - 现代终端。深色 IDE 式界面，块级命令 UI
- [**Zapier**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/zapier/) - 自动化平台。温暖的橙色，友好的插画驱动

### 基础设施与云

- [**ClickHouse**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/clickhouse/) - 快速分析数据库。黄色点缀，技术文档风格
- [**Composio**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/composio/) - 工具集成平台。现代深色搭配彩色集成图标
- [**HashiCorp**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/hashicorp/) - 基础设施自动化。企业级简洁，黑白风格
- [**MongoDB**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/mongodb/) - 文档数据库。绿叶品牌，开发者文档焦点
- [**Sanity**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/sanity/) - 无头 CMS。红色点缀，内容优先的编辑式布局
- [**Stripe**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/stripe/) - 支付基础设施。标志性的紫色渐变，font-weight-300 优雅

### 设计与生产力

- [**Airtable**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/airtable/) - 电子表格-数据库混合体。多彩、友好、结构化数据美学
- [**Cal.com**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/cal/) - 开源日程安排。干净的中性 UI，开发者导向的简约
- [**Clay**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/clay/) - 创意机构。有机形状，柔和渐变，艺术指导布局
- [**Figma**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/figma/) - 协作设计工具。鲜艳的多彩，俏皮而专业
- [**Framer**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/framer/) - 网站构建器。大胆的黑蓝搭配，动效优先，设计导向
- [**Intercom**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/intercom/) - 客户消息。友好的蓝色调色板，对话式 UI 模式
- [**Miro**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/miro/) - 视觉协作。明亮的黄色点缀，无限画布美学
- [**Notion**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/notion/) - 一体化工作空间。温暖的极简主义，衬线标题，柔和表面
- [**Pinterest**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/pinterest/) - 视觉发现平台。红色点缀，瀑布流网格，图片优先
- [**Webflow**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/webflow/) - 可视化网站构建器。蓝色点缀，精致的营销网站美学

### 金融科技与加密货币

- [**Coinbase**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/coinbase/) - 加密货币交易所。干净的蓝色识别，信任导向，机构感
- [**Kraken**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/kraken/) - 加密货币交易平台。紫色点缀的深色 UI，数据密集的仪表板
- [**Revolut**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/revolut/) - 数字银行。时尚的深色界面，渐变卡片，金融科技精准
- [**Wise**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/wise/) - 国际汇款。明亮的绿色点缀，友好清晰

### 企业与消费品牌

- [**Airbnb**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/airbnb/) - 旅游市场。温暖的珊瑚色点缀，摄影驱动，圆润的 UI
- [**Apple**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/apple/) - 消费电子。高级留白，SF Pro 字体，电影感图像
- [**BMW**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/bmw/) - 豪华汽车。深色高级表面，精准的德国工程美学
- [**IBM**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/ibm/) - 企业技术。Carbon 设计系统，结构化的蓝色调色板
- [**NVIDIA**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/nvidia/) - GPU 计算。绿黑能量，技术力量美学
- [**SpaceX**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/spacex/) - 太空技术。鲜明的黑白，全出血图像，未来主义
- [**Spotify**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/spotify/) - 音乐流媒体。深色背景上的鲜艳绿色，大胆的字体，专辑艺术驱动
- [**Uber**](https://github.com/VoltAgent/awesome-design-md/tree/main/design-md/uber/) - 出行平台。大胆的黑白色，紧凑字体，都市能量



## 如何贡献

查看 [CONTRIBUTING.md](CONTRIBUTING.md) 了解指南。

- **改进现有文件**：修正错误颜色、缺失的 token、薄弱的描述
- **报告问题**：让我们知道哪里看起来不对劲

在提交 PR 之前，请先[打开一个 Issue](https://github.com/VoltAgent/awesome-design-md/issues)讨论您的想法并获得维护者的反馈。


## 许可证

MIT 许可证 - 查看 [LICENSE](LICENSE)

本仓库是从公共网站提取的设计系统文档的精选集合。所有 DESIGN.md 文件均"按原样"提供，不附任何担保。提取的设计 token 代表公开可见的 CSS 值。我们不声称拥有任何网站的视觉识别权。这些文档的存在旨在帮助 AI 代理生成一致的 UI。
