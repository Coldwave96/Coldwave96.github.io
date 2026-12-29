---
title: Library
date: 2020-08-26 15:58:48
comments: false
---
<style>
.nh-intro{background:linear-gradient(135deg,#f0f9ff 0%,#f2fffb 100%);border:1px solid #d6efff;border-left:4px solid #49B1F5;border-radius:8px;padding:18px 22px;margin-bottom:20px}
.nh-intro p{margin:6px 0;color:#1F2D3D;line-height:1.75;font-size:14px}
.nh-meta{font-size:12px;color:#858585}
.nh-meta a{color:#1B9EF3;text-decoration:none}
.nh-nav{display:flex;flex-wrap:wrap;gap:8px;margin:16px 0 24px}
.nh-nav a{display:inline-block;padding:5px 13px;border-radius:999px;background:#eef7fe;color:#1B9EF3;font-size:13px;text-decoration:none!important;border:1px solid #d6efff;transition:all .2s}
.nh-nav a:hover{background:#49B1F5;color:#fff!important}
.nh-sec{margin-top:30px;scroll-margin-top:20px}
.nh-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(245px,1fr));gap:11px;margin:12px 0 22px}
.nh-card{display:block;padding:12px 14px;border:1px solid #e8eef2;border-radius:8px;background:#fff;text-decoration:none!important;color:#1F2D3D!important;transition:all .18s ease}
.nh-card:hover{border-color:#49B1F5;box-shadow:0 4px 14px rgba(73,181,245,.14);transform:translateY(-2px)}
.nh-featured{background:#fbfffe;border-color:#bceee8}
.nh-title{font-weight:600;font-size:14px;color:#1F2D3D;margin-bottom:5px;line-height:1.45;word-break:break-word}
.nh-card:hover .nh-title{color:#1B9EF3}
.nh-desc{font-size:12px;color:#858585;line-height:1.6}
.nh-badge{display:inline-block;font-size:11px;line-height:1.4;padding:1px 6px;border-radius:4px;margin-left:4px;background:#e8f6ff;color:#1B9EF3;font-weight:normal;white-space:nowrap}
.nh-badge.own{background:#e6fbf8;color:#00a693}
.nh-badge.x{background:#f3f4f6;color:#374151}
.nh-note{font-size:12px;color:#858585;margin:0 0 8px;line-height:1.6}
.nh-related{font-size:13px;margin:0 0 10px;line-height:1.8}
.nh-related a{color:#1B9EF3;text-decoration:none}
</style>

<div class="nh-intro">
  <p><strong>AI 与大模型时代 · 安全研究资料库</strong>——把 2019 年收藏的拼凑教程换成了现在真正会反复打开的东西：一手 Agent 工程方法论、可动手的大模型课程、AI 安全与红队体系，再保留经久不衰的二进制与渗透底层框架。</p>
  <p class="nh-meta">最近整理：2026-12-29（链接与仓库状态经实时核验）｜ 配套工具请见 <a href="/Tools/">Tools 工具箱 →</a> ｜ 按主题浏览全站文章：<a href="/tags/">标签云</a> · <a href="/categories/">分类目录</a></p>
</div>

<div class="nh-nav">
  <a href="#lib-ai-reads">AI 精读与方法论</a>
  <a href="#lib-ai-course">系统课程与动手</a>
  <a href="#lib-agent">Agent 与工程生态</a>
  <a href="#lib-ai-sec">AI 安全与红队</a>
  <a href="#lib-own-ai">本站 AI 笔记</a>
  <a href="#lib-sec">安全底层与靶场</a>
  <a href="#lib-people">值得关注的作者</a>
</div>

<div class="nh-sec" id="lib-ai-reads">

## 01 · AI 精读：工程方法论与经典长文
<p class="nh-note">少看二手焦虑文，多读一线团队复盘。这几篇基本定义了这两年 LLM 应用与 Agent 工程的主流共识。</p>

<div class="nh-grid">
  <a class="nh-card nh-featured" href="https://www.anthropic.com/engineering/building-effective-agents" target="_blank" rel="noopener noreferrer"><div class="nh-title">Building Effective Agents<span class="nh-badge">必读</span></div><div class="nh-desc">Anthropic 官方经典：Workflow 与 Agent 的边界、何时别上复杂 Agent</div></a>
  <a class="nh-card nh-featured" href="https://www.anthropic.com/engineering/claude-code-best-practices" target="_blank" rel="noopener noreferrer"><div class="nh-title">Claude Code Best Practices<span class="nh-badge">必读</span></div><div class="nh-desc">Anthropic 官方总结：CLAUDE.md、上下文管理与高效 Agentic Coding 工作流</div></a>
  <a class="nh-card" href="https://www.anthropic.com/engineering" target="_blank" rel="noopener noreferrer"><div class="nh-title">Anthropic Engineering Blog</div><div class="nh-desc">一线大模型团队的工程博客（Agent、Evals、基础设施深度复盘）</div></a>
  <a class="nh-card" href="https://lilianweng.github.io/posts/2023-06-23-agent/" target="_blank" rel="noopener noreferrer"><div class="nh-title">LLM Powered Autonomous Agents</div><div class="nh-desc">Lilian Weng 经典综述：规划、记忆与工具调用三大组件的系统梳理</div></a>
  <a class="nh-card" href="https://lilianweng.github.io/" target="_blank" rel="noopener noreferrer"><div class="nh-title">Lil'Log（Lilian Weng 博客）</div><div class="nh-desc">强化学习、对齐与 Agent 方向深度长文，质量极稳</div></a>
  <a class="nh-card" href="https://eugeneyan.com/writing/llm-patterns/" target="_blank" rel="noopener noreferrer"><div class="nh-title">Patterns for Building LLM Systems</div><div class="nh-desc">Eugene Yan：落地 LLM 产品的 7 个核心设计模式（评估、RAG、护栏等）</div></a>
  <a class="nh-card" href="https://hamel.dev/" target="_blank" rel="noopener noreferrer"><div class="nh-title">Hamel Husain's Blog<span class="nh-badge">Evals</span></div><div class="nh-desc">「Your AI Product Needs Evals」作者，LLM 评测与数据迭代方法论首选</div></a>
  <a class="nh-card" href="https://www.promptingguide.ai/" target="_blank" rel="noopener noreferrer"><div class="nh-title">Prompt Engineering Guide</div><div class="nh-desc">提示词工程系统指南（含论文索引，多语言含中文）</div></a>
</div>
</div>

<div class="nh-sec" id="lib-ai-course">

## 02 · 系统入门与动手课程
<p class="nh-note">从「手搓一个 GPT」到「看懂现代 Transformer」，按顺序啃下来比刷短视频有效得多。</p>

<div class="nh-grid">
  <a class="nh-card" href="https://github.com/rasbt/LLMs-from-scratch" target="_blank" rel="noopener noreferrer"><div class="nh-title">LLMs-from-scratch<span class="nh-badge">111k★</span></div><div class="nh-desc">Sebastian Raschka 名作：纯 PyTorch 从零实现 GPT，附预训练与微调代码</div></a>
  <a class="nh-card" href="https://github.com/datawhalechina/happy-llm" target="_blank" rel="noopener noreferrer"><div class="nh-title">Happy-LLM（Datawhale）<span class="nh-badge">中文</span></div><div class="nh-desc">社区口碑很高的中文开源大模型教程：从 NLP 基础到手搓 LLaMA 与训练</div></a>
  <a class="nh-card" href="https://karpathy.ai/zero-to-hero.html" target="_blank" rel="noopener noreferrer"><div class="nh-title">Neural Networks: Zero to Hero</div><div class="nh-desc">Andrej Karpathy 神课：从反向传播手写到 GPT 与分词器（视频 + Notebook）</div></a>
  <a class="nh-card" href="https://github.com/openai/openai-cookbook" target="_blank" rel="noopener noreferrer"><div class="nh-title">OpenAI Cookbook<span class="nh-badge">官方</span></div><div class="nh-desc">官方示例菜谱库：RAG、函数调用、结构化输出与微调的可运行 Notebook</div></a>
  <a class="nh-card" href="https://github.com/simonw/llm" target="_blank" rel="noopener noreferrer"><div class="nh-title">Simon Willison's LLM<span class="nh-badge">工具+教程</span></div><div class="nh-desc">命令行与 Python 调用多家模型的瑞士军刀，README 本身就是极好的实践指南</div></a>
</div>
</div>

<div class="nh-sec" id="lib-agent">

## 03 · Agent、MCP 与 Context 工程规范
<p class="nh-note">2025–2026 年 AI 工程的主线：从写 Prompt 转向设计上下文、工具接口与可复用技能包。</p>

<div class="nh-grid">
  <a class="nh-card" href="https://modelcontextprotocol.io/" target="_blank" rel="noopener noreferrer"><div class="nh-title">Model Context Protocol (MCP) 官网</div><div class="nh-desc">Anthropic 发起的开放协议标准：让模型统一连接数据源、工具与上下文</div></a>
  <a class="nh-card" href="https://github.com/modelcontextprotocol/servers" target="_blank" rel="noopener noreferrer"><div class="nh-title">MCP 官方 Servers 仓库<span class="nh-badge">93k★</span></div><div class="nh-desc">官方参考实现与生态服务器索引（文件系统、数据库、搜索、浏览器等）</div></a>
  <a class="nh-card" href="https://github.com/anthropics/skills" target="_blank" rel="noopener noreferrer"><div class="nh-title">Anthropic Agent Skills<span class="nh-badge">213k★</span></div><div class="nh-desc">Agent Skills 规范与官方示例库：用文件夹 + SKILL.md 封装可复用专业能力</div></a>
  <a class="nh-card" href="https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents" target="_blank" rel="noopener noreferrer"><div class="nh-title">Effective Context Engineering<span class="nh-badge">Context</span></div><div class="nh-desc">Anthropic：从 Prompt Engineering 走向 Context Engineering 的官方深度指南</div></a>
  <a class="nh-card" href="https://www.anthropic.com/engineering/built-multi-agent-research-system" target="_blank" rel="noopener noreferrer"><div class="nh-title">Multi-Agent Research System 复盘</div><div class="nh-desc">Anthropic 多智能体研究系统的架构取舍与踩坑记录（何时多 Agent 才真正划算）</div></a>
</div>
</div>

<div class="nh-sec" id="lib-ai-sec">

## 04 · AI 安全、提示注入与红队体系
<p class="nh-note">当应用从「聊天框」变成「能调工具的 Agent」，提示注入、越权工具调用与供应链风险就成了真正的攻击面。</p>

<div class="nh-grid">
  <a class="nh-card nh-featured" href="https://genai.owasp.org/" target="_blank" rel="noopener noreferrer"><div class="nh-title">OWASP GenAI Security Project<span class="nh-badge">标准</span></div><div class="nh-desc">OWASP LLM Top 10 与 Agentic AI 安全威胁建模的权威入口</div></a>
  <a class="nh-card" href="https://gandalf.lakera.ai/" target="_blank" rel="noopener noreferrer"><div class="nh-title">Lakera Gandalf<span class="nh-badge">闯关游戏</span></div><div class="nh-desc">最直观的提示注入对抗练习：用话术让守卫交出密码，理解防御有多难</div></a>
  <a class="nh-card" href="https://github.com/Tencent/AI-Infra-Guard" target="_blank" rel="noopener noreferrer"><div class="nh-title">AI-Infra-Guard（腾讯朱雀）<span class="nh-badge">8.1k★</span></div><div class="nh-desc">Agent 红队评测、MCP Server / Skills 安全扫描与 AI 组件漏洞库</div></a>
  <a class="nh-card" href="https://github.com/promptfoo/promptfoo" target="_blank" rel="noopener noreferrer"><div class="nh-title">promptfoo<span class="nh-badge">29k★</span></div><div class="nh-desc">开源 LLM 评测与红队测试框架，可用 YAML 批量做回归测试与攻击验证</div></a>
  <a class="nh-card" href="https://github.com/NVIDIA/garak" target="_blank" rel="noopener noreferrer"><div class="nh-title">NVIDIA garak<span class="nh-badge">13.7k★</span></div><div class="nh-desc">「大模型的 Nmap」：系统性探测幻觉、越狱、数据泄露等脆弱点</div></a>
  <a class="nh-card" href="https://github.com/microsoft/PyRIT" target="_blank" rel="noopener noreferrer"><div class="nh-title">Microsoft PyRIT<span class="nh-badge">5.5k★</span></div><div class="nh-desc">微软开源的生成式 AI 风险识别与自动化红队工具包（Python）</div></a>
</div>
</div>

<div class="nh-sec" id="lib-own-ai">

## 05 · 站内 AI 与安全研究笔记精选
<p class="nh-related">标签入口：<a href="/tags/AI/">AI</a> ｜ <a href="/tags/LLM/">LLM</a> ｜ 分类入口：<a href="/categories/AI/">AI 与大模型</a></p>

<div class="nh-grid">
  <a class="nh-card nh-featured" href="/2026/12/29/BarPilot/"><div class="nh-title">BarPilot：给 Touch Bar 装上 AI<span class="nh-badge own">原创</span></div><div class="nh-desc">自研 macOS Touch Bar AI 面板与像素宠物的实践记录</div></a>
  <a class="nh-card nh-featured" href="/2026/12/24/VibeGlossary/"><div class="nh-title">VibeGlossary：把技术黑话讲成人话<span class="nh-badge own">原创</span></div><div class="nh-desc">Vibe Coding 时代高频术语的通俗解释项目</div></a>
  <a class="nh-card" href="/2025/10/28/ASGF/"><div class="nh-title">智能体安全治理实战框架<span class="nh-badge own">原创</span></div><div class="nh-desc">Agent 时代的安全治理思路（加密全文，含密码保护）</div></a>
  <a class="nh-card" href="/2024/03/31/SecLLM/"><div class="nh-title">Framework of building SecLLM<span class="nh-badge own">原创</span></div><div class="nh-desc">安全垂直领域大模型的构建框架梳理</div></a>
  <a class="nh-card" href="/2024/10/08/SecGPT1/"><div class="nh-title">SecGPT 基础知识（一）<span class="nh-badge own">原创</span></div><div class="nh-desc">网络安全大模型 SecGPT 系列学习笔记</div></a>
  <a class="nh-card" href="/2024/03/08/FastGPT/"><div class="nh-title">本地大模型 + FastGPT 部署<span class="nh-badge own">原创</span></div><div class="nh-desc">基于本地模型搭建知识库问答框架的实操记录</div></a>
  <a class="nh-card" href="/2025/01/15/MOE/"><div class="nh-title">混合专家模型（MoE）详解<span class="nh-badge own">原创</span></div><div class="nh-desc">MoE 架构原理与代表性工作解读</div></a>
  <a class="nh-card" href="/2023/06/28/LLM/"><div class="nh-title">Large Language Model 漫谈<span class="nh-badge own">原创</span></div><div class="nh-desc">大语言模型基础概念与演进脉络</div></a>
  <a class="nh-card" href="/2023/10/19/IntelligenceDefence/"><div class="nh-title">AI 驱动的网络空间防御体系<span class="nh-badge own">原创</span></div><div class="nh-desc">AI 在自动化网络防御中的应用思考</div></a>
</div>
</div>

<div class="nh-sec" id="lib-sec">

## 06 · 安全底层、靶场与长期有效的经典资料
<p class="nh-note">只保留体系框架与原理型材料；2019 年的入门拼凑帖、过期 CS 教程与实验性脚本已不再收录。</p>
<p class="nh-related">站内复盘：<a href="/categories/WriteUPs/JarvisOJ/">Jarvis OJ</a> ｜ <a href="/categories/WriteUPs/Vulnhub/">Vulnhub</a> ｜ <a href="/categories/WriteUPs/ROP-Emporium/">ROP Emporium</a> ｜ <a href="/tags/PWN/">PWN</a> ｜ <a href="/tags/Heap/">Heap</a></p>

<div class="nh-grid">
  <a class="nh-card" href="https://attack.mitre.org/" target="_blank" rel="noopener noreferrer"><div class="nh-title">MITRE ATT&CK</div><div class="nh-desc">全球通用的攻击战术与技术知识库矩阵</div></a>
  <a class="nh-card" href="https://ctf-wiki.org/" target="_blank" rel="noopener noreferrer"><div class="nh-title">CTF Wiki</div><div class="nh-desc">持续维护的 CTF 综合知识库（PWN / Crypto / Web / Reverse）</div></a>
  <a class="nh-card" href="https://docs.pwntools.com/" target="_blank" rel="noopener noreferrer"><div class="nh-title">pwntools 官方文档</div><div class="nh-desc">二进制利用脚本编写查 API 的一手来源</div></a>
  <a class="nh-card" href="https://www.exploit-db.com/" target="_blank" rel="noopener noreferrer"><div class="nh-title">Exploit Database</div><div class="nh-desc">OffSec 维护的公开 PoC / Exploit 归档库</div></a>
  <a class="nh-card" href="https://ropemporium.com/" target="_blank" rel="noopener noreferrer"><div class="nh-title">ROP Emporium</div><div class="nh-desc">专项练习 ROP 构造与栈利用的经典靶场</div></a>
  <a class="nh-card" href="https://pwnable.tw/" target="_blank" rel="noopener noreferrer"><div class="nh-title">pwnable.tw</div><div class="nh-desc">高质量二进制 PWN 闯关平台</div></a>
  <a class="nh-card" href="https://www.hackthebox.com/" target="_blank" rel="noopener noreferrer"><div class="nh-title">Hack The Box</div><div class="nh-desc">综合渗透演练平台</div></a>
  <a class="nh-card" href="https://pentesterlab.com/" target="_blank" rel="noopener noreferrer"><div class="nh-title">PentesterLab</div><div class="nh-desc">重原理的 Web 漏洞动手实验</div></a>
  <a class="nh-card" href="https://www.leavesongs.com/PENETRATION/webshell-without-alphanum.html" target="_blank" rel="noopener noreferrer"><div class="nh-title">无字母数字 Webshell</div><div class="nh-desc">Phithon 经典文章：编码构造与绕过原理，不过时</div></a>
  <a class="nh-card" href="https://blog.g0tmi1k.com/2011/08/basic-linux-privilege-escalation/" target="_blank" rel="noopener noreferrer"><div class="nh-title">Basic Linux Privilege Escalation</div><div class="nh-desc">g0tmi1k 经典 Linux 提权枚举清单</div></a>
</div>
</div>

<div class="nh-sec" id="lib-people">

## 07 · 值得长期关注的作者与社区
<p class="nh-note">信息源质量决定认知上限：少看算法投喂，主动订阅一手作者。</p>

<div class="nh-grid">
  <a class="nh-card" href="https://x.com/karpathy" target="_blank" rel="noopener noreferrer"><div class="nh-title">Andrej Karpathy<span class="nh-badge x">X</span></div><div class="nh-desc">前 OpenAI / Tesla AI 负责人，「Vibe Coding」提出者，技术判断力风向标</div></a>
  <a class="nh-card" href="https://x.com/swyx" target="_blank" rel="noopener noreferrer"><div class="nh-title">swyx（Latent.Space 主理人）<span class="nh-badge x">X</span></div><div class="nh-desc">AI 工程与 Agent 生态最活跃的观察者与播客作者</div></a>
  <a class="nh-card" href="https://x.com/dotey" target="_blank" rel="noopener noreferrer"><div class="nh-title">宝玉（@dotey）<span class="nh-badge x">X · 中文</span></div><div class="nh-desc">中文 AI 圈高质量的提示词、Claude Code 与工程实践分享</div></a>
  <a class="nh-card" href="https://x.com/op7418" target="_blank" rel="noopener noreferrer"><div class="nh-title">歸藏（@op7418）<span class="nh-badge x">X · 中文</span></div><div class="nh-desc">AI 新产品、多模态与实用工具的一线实测与资讯速递</div></a>
  <a class="nh-card" href="https://simonwillison.net/" target="_blank" rel="noopener noreferrer"><div class="nh-title">Simon Willison's Weblog</div><div class="nh-desc">「提示注入（Prompt Injection）」命名者，几乎每天更新的一线 LLM 观察</div></a>
  <a class="nh-card" href="https://xz.aliyun.com/" target="_blank" rel="noopener noreferrer"><div class="nh-title">先知社区</div><div class="nh-desc">高质量漏洞原理与安全研究长文</div></a>
  <a class="nh-card" href="https://paper.seebug.org/" target="_blank" rel="noopener noreferrer"><div class="nh-title">Seebug Paper</div><div class="nh-desc">知道创宇旗下安全技术深度文章</div></a>
  <a class="nh-card" href="https://bbs.pediy.com/" target="_blank" rel="noopener noreferrer"><div class="nh-title">看雪安全论坛</div><div class="nh-desc">二进制安全、逆向与系统底层老牌社区</div></a>
</div>
</div>
