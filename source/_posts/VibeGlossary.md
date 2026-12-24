---
title: VibeGlossary：把技术黑话讲成人话
date: 2026-12-24 23:50:00
categories:
- Tools
- AI
tags:
- VibeCoding
- 术语手册
- 开源
---

## 前言

和 AI 结对编程、读文档、开会评审时，总有些词「眼熟但说不清」——幂等、层叠上下文、竞态、N+1、上下文窗口、提示注入。说不清的直接后果是：需求提不准，review 时抓不住重点，验收时也讲不出「到底哪里不对」。

术语解释网上并不缺，但常见两个问题：一是讲得太学术，看完还是不知道怎么用；二是没有回答「这句话到底该对 AI 怎么说」。同一件事，「注意一下并发问题」和「扣款请用一条条件更新语句完成：`WHERE balance >= ?`，并检查影响行数为 1」——AI 给出的实现质量天差地别。

于是我基于开源项目 [JargonBuster](https://github.com/Shrbuz/JargonBuster) 二次开发，做了自己的版本 **VibeGlossary**：保留上游 466 条词条与图解动画、补了 10 条 Vibe Coding 相关的原创词条，去掉服务端依赖改为纯静态部署，并加了给 AI Agent 直接读取的结构化词库与检索工具。

<!-- more -->

- 站点：<https://coldwave96.github.io/VibeGlossary/>
- 源码：[github.com/Coldwave96/VibeGlossary](https://github.com/Coldwave96/VibeGlossary)

## 每个词条长什么样

每个词条固定给六块内容：

- 一句话定义：40 字以内，先给结论
- 通俗讲解：2~3 段，讲清它是什么、为什么、怎么用
- 生活类比：一个生活场景里的比方
- 怎么对 AI 说：准确说法与含糊说法对照，并写清含糊说法会导致什么后果
- 常见误解：1~2 条，格式是「误解——正解」
- 相关词条：可跳转的关联词条

以「幂等性」为例，「怎么对 AI 说」一栏是这样的：

```text
这样说，AI 秒懂：
  支付回调按平台交易号做幂等唯一索引：首收到账记账，重复通知直接返回上次处理结果，
  不重复发放权益。

别这样说：
  网络抖动就加重试呗
  问题：无幂等保护的重试会把瞬时故障放大成资损事故；重试策略必须与幂等设计成对出现。
```

这类「可直接复制的句式」比定义本身更有用：定义帮你判断，句式帮你把需求说准。

<center>
    <img src="/img/VibeGlossary/vibeglossary-term.png" width="850" alt="VibeGlossary 词条页：怎么对 AI 说">
</center>

## 不止是文字：图解与三个图鉴

现在站里共有 **476 条术语 / 10 大分类 / 74 个前端元素图鉴 / 18 种 UI 风格 / 19 个 UI 组件库 / 27 张 SVG 图解 / 20 个循环动画**，三块图鉴和词条互相补充：

- **前端元素图鉴**：界面元素长什么样、规范名叫什么，按基础 / 表单 / 导航 / 数据展示 / 反馈 / 浮层 / 媒体 / 布局 / 视觉技法 / 动效分组；搜「走马灯」直达轮播、搜「毛玻璃」直达玻璃拟态
- **UI 风格图鉴**：同一套组件小样用多种风格渲染，对比着看特征与代码要点，再学一句让 AI 还原风格的句式
- **UI 库图鉴**：按生态与场景筛出候选组件库，附向 AI 声明技术栈的句式，避免选错库返工

除了查，日常真的会用到的一些交互也补上了：`Ctrl/Cmd + K` 全域分组搜索（词条、元素、风格、库一起搜）、分类组合筛选、三类收藏与 Prompt 组装台、风格与库的并排对比（最多 3 项）、学习进度 JSON 导入导出；详情页还有 `[` `]` 翻词条、`f` 收藏、`m` 标记已掌握的快捷键。

## 给 AI 直接读：JSON、CLI 与 Skill

站点是 hash 路由的单页应用（`#/t/idempotency`），词条页没有独立 URL，爬虫和 Agent 很难逐页抓取。所以我把词条和图鉴一并导出成机器可读的产物（随仓库提交，可直接用 GitHub 地址读取）：

- [terms.json](https://raw.githubusercontent.com/Coldwave96/VibeGlossary/main/terms.json)：476 条词条全量结构化数据，含 `talk.good`、`talk.bad`、`related` 等字段
- [galleries.json](https://raw.githubusercontent.com/Coldwave96/VibeGlossary/main/galleries.json)：74 个界面元素、18 种风格、19 个组件库的图鉴数据
- [llms.txt](https://raw.githubusercontent.com/Coldwave96/VibeGlossary/main/llms.txt)：词条索引与给 Agent 的使用约定
- [llms-full.txt](https://raw.githubusercontent.com/Coldwave96/VibeGlossary/main/llms-full.txt)：全量正文纯文本，适合整个塞进上下文

另外写了一个零依赖的按需检索 CLI，避免让 Agent 每次都吞下几百 KB 的 JSON：

```bash
node tools/lookup.js "毛玻璃"                              # 跨词条 / 元素 / 风格 / 库检索
node tools/lookup.js --id shadcn-ui --json                 # 精确取单条完整 JSON
node tools/lookup.js --prompt shadcn-ui,glassmorphism,modal  # 把多条组装成可直接粘贴给 AI 的上下文
```

仓库里还带了 `skills/vibeglossary/SKILL.md`，把这套约束（先查再答、优先复用 `talk.good` 句式、查不到就说没收录、不要编造）固化成编程智能体可直接加载的 Skill。改完数据跑四条命令，校验、冒烟、导出一次完成：

```bash
node tools/validate.js      # 字段 / id 唯一 / related 引用 / 文案规范
node tools/smoke.js         # 运行时冒烟：搜索、路由、图鉴挂载、品牌与署名断言
node tools/export-agent.js  # 重新生成 terms.json / galleries.json / llms.txt / llms-full.txt
node tools/lookup.js "幂等"  # 用 CLI 自检检索是否命中
```

## 为什么坚持零构建

整个站点没有框架、没有 npm 依赖、没有打包步骤：克隆下来双击 `index.html` 就能用，`git pull` 即更新，部署只靠 GitHub Actions（自动装配干净的发布目录 `_site/` 并补上 `robots.txt`，不暴露 `tools/` 等开发文件）。

- 列表、详情、搜索都在浏览器里完成，切页没有请求等待
- 任何静态托管都能放，GitHub Pages 免费额度完全够用
- 对编程智能体友好：加词条就是改一个 JS 数组，上游词条零改动，扩展词条与覆写补丁放在独立的 `custom.terms.js` / `custom.overrides.js` 里，方便以后同步上游

代价也要说清楚：hash 路由让词条没有独立 URL，对搜索引擎不友好（所以才有 JSON / llms 这一层补偿）；新增词条需要直接编辑数据文件，暂时没有后台编辑器。

## 使用与参与

直接用浏览器打开 <https://coldwave96.github.io/VibeGlossary/> 就能查；本地预览用 `node tools/serve.js`（默认端口 4173）。

词条数据在 `assets/js/data/` 下，字段规范写在仓库的 `AGENTS.md` 里，加词条的流程是：找对分类文件 → 按模板追加对象 → 跑 `validate` 和 `smoke` 两条命令 → 提 PR。上游新增的词条由每月一次的上游同步工作流提 PR 带回，自己的扩展不冲突。

## 边界与局限

- 定义以 MDN、RFC 与官方文档为准，本站是帮助理解与沟通的二手整理，不是权威词典；发现错误欢迎 issue 指正
- 476 条并不覆盖所有方向：前端、后端、AI 相关较多，运维、嵌入式、安全等相对少；其中 10 条原创扩展（Vibe Coding、上下文工程、Agent Skill、Spec-Driven Dev 等）仍较新，表述可能随实践变化
- 词条内容主要沿用上游，按 **CC BY-SA 4.0** 协议发布并署名 **Shrbuz (2026)**；站点代码为 MIT；衍生站点同样以 CC BY-SA 4.0 共享，引用或再分发时请保留署名

## 总结

如果只记一句话：把「听起来懂」变成「说得出来、写得清楚、验得了」，是与 AI 协作里性价比最高的功课之一。VibeGlossary 把这件事做成了一个一秒打开、离线可用、也能被 AI 直接读取的静态站。

下图是站点首页：左侧分类导航与学习进度，顶部分组搜索（`Ctrl/Cmd + K` 或 `/`），中间「今日一词」。如果你也在用 AI 写代码，欢迎从查第一个词开始。

<center>
    <img src="/img/VibeGlossary/vibeglossary-home.png" width="850" alt="VibeGlossary 首页">
</center>
