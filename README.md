# 网络好资源收藏 · Awesome Web Finds

> 个人在网络上发现的优质网站、开源工具与 AI 设计 / 编码技能包，按用途分类收录，附直链与简介，持续更新。

## 目录

- [一、AI 编码 / 设计技能包](#一ai-编码--设计技能包)
- [二、端到端生成工具](#二端到端生成工具)
- [三、前端组件库与动画](#三前端组件库与动画)
- [四、灵感 · 提示词 · 榜单站点](#四灵感--提示词--榜单站点)

---

## 一、AI 编码 / 设计技能包

### 1. Matt Pocock Skills

汇集日常开发中高频复用的提示词与工作流。其中最受欢迎的是 **grill-me / grilling** 机制：正式编码开工前，让 AI 反过来对需求逐条质询与对齐，确保技术方案与业务目标完全吻合；支持通过 Codex 一行命令快速部署。

- GitHub：<https://github.com/mattpocock/skills>
- 一键安装（Codex / 其他兼容 agent）：

```bash
npx skills add mattpocock/skills
```

### 2. Impeccable

专治前端「AI 模板味」的设计规范技能。内置 **62 条确定性检测规则**，能精准识别 Inter 字体、紫蓝渐变、卡片套卡片、彩色侧边条等典型 AI 痕迹；检测器无需调用模型、不依赖 API Key。用自然语言指令即可调整风格，例如觉得页面过于花哨，直接输入 `quieter` 即可完成视觉减法；另有 `polish` / `bolder` / `audit` / `critique` 等 24 个设计命令。Apache-2.0 协议。

- GitHub：<https://github.com/pbakaus/impeccable>
- 官网：<https://impeccable.style>

### 3. Hallmark

由 Together AI 推出的设计主题系统，主打开箱即用的高保真视觉风格。

- **预设主题资产**：内置 50 套经过专业调校的设计主题，包含成套的字体、配色与纸张质感。
- **上下文排版与重渲染**：根据网页的具体用途智能布局，并在真实浏览器环境中逐页检查；支持对已有页面执行 `hallmark redesign`，在保持业务内容不变的前提下仅替换设计语言；另有只读的 `audit` 审计模式。

MIT 协议。

- GitHub：<https://github.com/Nutlope/hallmark>
- 官网：<https://usehallmark.com>

### 4. Taste Skill

专注提升 AI 审美水准的技能包。先读 brief 推断正确的视觉方向，在写代码前调整「变化度、动效、密度」三个旋钮，避免产出千篇一律的模板页；涵盖极简编辑风、高端视觉设计、工业粗野主义、改版审计等，另附为网页 / 移动端 / 品牌套件生成参考板的配图技能。MIT 协议。

- GitHub：<https://github.com/Leonxlnx/taste-skill>

### 5. Distinctive AI Design

为 Codex 编写的设计工作流 skill，帮助 AI 从常见模板中走出来，为网页、应用和游戏界面建立清晰、有辨识度的视觉方向。它把设计任务组织成 **探索 → 定义 → 交付**：先拓宽创意，再把方向落实到界面，最后通过实际截图和减法精修改善结果；视觉选择始终围绕目标用户和主要任务展开。

- GitHub：<https://github.com/houxin0010/distinctive-ai-design>

### 6. IP as Logo Skill

软件图标 / IP 形象生成技能。

- GitHub：<https://github.com/s1dashu/ip-as-logo-skill>

---

## 二、端到端生成工具

### 7. HyperFrames

由数字人平台 HeyGen 推出的开源工具，主打「写网页出视频」的端到端生成能力。安装对应技能后，只需用自然语言描述所需视频，AI 便会自动编写 HTML/CSS 页面、添加关键帧动画、匹配素材风格，并直接渲染导出为 MP4 视频文件；同时提供免费的桌面端应用，支持 CLI、agent 技能与桌面 Studio 三种使用方式。Apache-2.0 协议。

- GitHub：<https://github.com/heygen-com/hyperframes>
- 官网：<https://hyperframes.heygen.com>

---

## 三、前端组件库与动画

### 8. Aceternity UI

React & Tailwind CSS 组件库，提供 200+ 可直接复制粘贴的组件、区块、落地页模板与微交互，配合 Motion 动画；可用 shadcn CLI 安装，也可让支持 MCP 的 AI agent（Claude Code / Codex / Cursor 等）代为安装。

- 官网：<https://ui.aceternity.com>

### 9. Anime.js

轻量 JavaScript 动画引擎，用于 Web 交互动效。

- 官网：<https://animejs.com>
- GitHub：<https://github.com/juliangarnier/anime>

### 10. React Bits

大型开源动画 React 组件库，收录 165+ 可定制的文本动画、背景与 UI 组件；每个组件提供 JS / TS、CSS / Tailwind 变体，可复制源码或通过 agent 安装。

- 官网：<https://reactbits.dev>
- GitHub：<https://github.com/DavidHDev/react-bits>

### 11. Uiverse Cards: CSS & Tailwind

Uiverse 卡片组件分类页，汇集社区贡献的开源卡片，用 CSS 或 Tailwind 编写；可按 Tailwind / CSS 筛选，每个卡片可直接复制源码。

- 链接：<https://uiverse.io/cards>

---

## 四、灵感 · 提示词 · 榜单站点

### 12. MotionSites

高级 AI 网站提示词与模板库，收录 550+ 经艺术指导的网站 Prompt，覆盖落地页、SaaS、AI 产品、作品集、电商、3D 网站等；每条 Prompt 写明结构、字体、间距、配色、3D 对象、滚动行为与微交互，可直接粘贴到 Lovable、Bolt、Cursor、Claude、Codex 等工具，再替换成自己的文案与图片。

- 官网：<https://motionsites.org>

### 13. Awwwards

网站奖，全球最佳网页设计趋势与获奖作品参考榜单。

- 官网：<https://www.awwwards.com>

### 14. CC 米饭（十年之约成员）

十年之约成员个人博客，记录开发实践、AI IDE 使用、Flutter 应用与开源项目。

- 官网：<https://world.ccrice.com>
- 所属活动：[十年之约](https://foreverblog.cn) —— 独立博客公益长期活动，约定加入后博客十年不关站、保持更新与活力，成员博客之间互链。

### 15. Hubtown Careers

印度房地产企业招聘页面（作为落地页 / 招聘站设计案例参考）。

- 链接：<https://hubtown-live.netlify.app/careers/>

### 16. Framer Gallery

Framer 官方作品画廊，探索用 Framer 搭建的最佳网站。按机构、博客、电商、落地页、个人站、深色、大字体、极简、动画、配色、网格等分类浏览，获取排版与动效灵感，也可提交自己的 Framer 站点。

- 官网：<https://www.framer.com/gallery/>

### 17. Recent（recent.design）

前沿大胆的网页与动效设计灵感画廊（原 Godly），覆盖 Web、UI、动效、平面、3D、Logo 等；可像 Pinterest 一样把喜欢的作品收藏到自己的分类集合，登录后跨设备访问，另设设计师招聘板块。

- 官网：<https://recent.design>

### 18. Thrine — Free 3D Templates for Your Website

浏览器内运行的 3D 场景制作工具，无需 3D 或编程经验。上传 3D 模型（GLB / glTF / OBJ / FBX 等）、输入 3D 文字，或放入 SVG logo / 图标；从免费模板起步，在同一面板里调整材质、灯光、背景与动画；可导出高清图或视频，也可复制嵌入代码把可交互的 3D 场景放到自己的网站。免费起步，注册可保存项目（当前 BETA）。

- 官网：<https://thrine.app>

---

## 收录说明

- 各项目的星标数量、收录时间、版本与协议以其官方主页为准，本仓库不做固化标注。
- 若链接失效或有更好的同类资源，欢迎提 Issue 补充。
