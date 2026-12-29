---
title: Tools
date: 2021-05-25 11:22:56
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
.nh-badge.new{background:#fff3e0;color:#ef6c00}
.nh-note{font-size:12px;color:#858585;margin:0 0 8px;line-height:1.6}
.nh-related{font-size:13px;margin:0 0 10px;line-height:1.8}
.nh-related a{color:#1B9EF3;text-decoration:none}
.nh-warn{background:#fff8f0;border:1px solid #ffe4c4;border-left:4px solid #ff9f43;border-radius:6px;padding:12px 16px;font-size:13px;color:#8a5a19;margin:0 0 22px;line-height:1.7}
</style>

<div class="nh-intro">
  <p><strong>AI 生产力 × 安全研究工具箱</strong>——2026 版把最常用的 AI 编程 Agent、本地推理、MCP/Skills 生态与 AI 安全评测放到了前半页；安全部分只保留维护活跃、经得起实战检验的工具。</p>
  <p class="nh-meta">最近整理：2026-12-29 ｜ ★ 星标为当日 GitHub 官方 API 实测快照（非实时变动）｜ 方法论与阅读材料见 <a href="/Library/">Library 资料库 →</a></p>
</div>

<div class="nh-warn">
  <strong>合规说明</strong>：安全测试类工具仅用于<strong>授权范围内的渗透测试、CTF 竞赛与安全防御研究</strong>。使用前请取得明确授权；带 Web 管理界面的 AI/安全平台（如 AI-Infra-Guard）默认可能无鉴权，请勿直接暴露公网。
</div>

<div class="nh-nav">
  <a href="#tool-own">我的开源作品</a>
  <a href="#tool-coding">AI 编程 Agent</a>
  <a href="#tool-local">本地模型与推理</a>
  <a href="#tool-mcp">MCP 与 AI 应用</a>
  <a href="#tool-aisec">AI 安全与红队</a>
  <a href="#tool-sec">渗透与扫描</a>
  <a href="#tool-re">逆向与二进制</a>
  <a href="#tool-net">隧道与流量</a>
</div>

<div class="nh-sec" id="tool-own">

## 00 · 我的开源作品
<p class="nh-related">相关博文：<a href="/2026/12/29/BarPilot/">BarPilot 介绍</a> ｜ <a href="/2026/12/24/VibeGlossary/">VibeGlossary 介绍</a> ｜ <a href="/2020/08/20/HackINonE/">HackINonE</a> ｜ <a href="/2020/08/24/PocLibrary/">PocLibrary</a> ｜ <a href="/2019/11/08/MaliciousURLs/">MaliciousURLs</a></p>

<div class="nh-grid">
  <a class="nh-card nh-featured" href="https://github.com/Coldwave96/BarPilot" target="_blank" rel="noopener noreferrer"><div class="nh-title">BarPilot<span class="nh-badge own">自研</span><span class="nh-badge new">近期活跃</span></div><div class="nh-desc">Touch Bar 上的终端风 AI 面板与像素宠物（适配 Intel 末代 16 寸 MBP）</div></a>
  <a class="nh-card nh-featured" href="https://github.com/Coldwave96/VibeGlossary" target="_blank" rel="noopener noreferrer"><div class="nh-title">VibeGlossary<span class="nh-badge own">自研</span><span class="nh-badge new">近期活跃</span></div><div class="nh-desc">Vibe Coding 高频黑话的通俗术语手册</div></a>
  <a class="nh-card nh-featured" href="https://github.com/Coldwave96/MaliciousURLs" target="_blank" rel="noopener noreferrer"><div class="nh-title">MaliciousURLs<span class="nh-badge own">自研</span></div><div class="nh-desc">基于机器学习的恶意 URL 检测实践</div></a>
  <a class="nh-card nh-featured" href="https://github.com/Coldwave96/WebShell-AIHunter" target="_blank" rel="noopener noreferrer"><div class="nh-title">WebShell-AIHunter<span class="nh-badge own">自研</span></div><div class="nh-desc">基于朴素贝叶斯算法的文本 WebShell 检测</div></a>
  <a class="nh-card nh-featured" href="https://github.com/Coldwave96/LibcOffset" target="_blank" rel="noopener noreferrer"><div class="nh-title">LibcOffset<span class="nh-badge own">自研</span></div><div class="nh-desc">查询 libc 中 main_arena 偏移的小工具</div></a>
  <a class="nh-card nh-featured" href="https://github.com/Coldwave96/HackINonE" target="_blank" rel="noopener noreferrer"><div class="nh-title">HackINonE<span class="nh-badge own">自研</span></div><div class="nh-desc">个人定制版 Hacker 工具集（早期作品）</div></a>
  <a class="nh-card nh-featured" href="https://github.com/Coldwave96/PocLibrary" target="_blank" rel="noopener noreferrer"><div class="nh-title">PocLibrary<span class="nh-badge own">自研</span></div><div class="nh-desc">带界面的 POC/EXP 脚本管理仓库（早期作品）</div></a>
</div>
</div>

<div class="nh-sec" id="tool-coding">

## 01 · AI 编程 Agent 与 Skills
<p class="nh-note">从补全代码进化到「给目标、自己读仓库改代码跑测试」的 Agent。四款主流终端编程 Agent 全部开源且高频更新。</p>

<div class="nh-grid">
  <a class="nh-card nh-featured" href="https://github.com/anomalyco/opencode" target="_blank" rel="noopener noreferrer"><div class="nh-title">OpenCode<span class="nh-badge new">237k★</span></div><div class="nh-desc">开源终端编程 Agent 头部项目（原 sst/opencode，MIT，支持多模型供应商）</div></a>
  <a class="nh-card nh-featured" href="https://github.com/anthropics/claude-code" target="_blank" rel="noopener noreferrer"><div class="nh-title">Claude Code<span class="nh-badge">161k★</span></div><div class="nh-desc">Anthropic 官方终端 Agent，生态与工程实践最成熟（含 Skills / Hooks / Subagents）</div></a>
  <a class="nh-card" href="https://github.com/openai/codex" target="_blank" rel="noopener noreferrer"><div class="nh-title">OpenAI Codex CLI<span class="nh-badge">141k★</span></div><div class="nh-desc">OpenAI 官方开源终端编程 Agent，默认沙箱隔离执行</div></a>
  <a class="nh-card" href="https://github.com/google-gemini/gemini-cli" target="_blank" rel="noopener noreferrer"><div class="nh-title">Gemini CLI<span class="nh-badge">110k★</span></div><div class="nh-desc">Google 官方开源终端 Agent（Apache-2.0），大上下文窗口与免费额度友好</div></a>
  <a class="nh-card" href="https://github.com/anthropics/skills" target="_blank" rel="noopener noreferrer"><div class="nh-title">Agent Skills 官方库<span class="nh-badge">213k★</span></div><div class="nh-desc">给编程 Agent 装「技能包」的官方规范与示例集合</div></a>
  <a class="nh-card" href="https://github.com/simonw/llm" target="_blank" rel="noopener noreferrer"><div class="nh-title">llm（Simon Willison）<span class="nh-badge">13k★</span></div><div class="nh-desc">命令行里直接调用各家大模型，适合写脚本串联日常自动化</div></a>
</div>
</div>

<div class="nh-sec" id="tool-local">

## 02 · 本地模型与推理
<p class="nh-note">老 Intel Mac 现实提示：无 CUDA、无统一内存，本地大模型建议走 CPU / 小参数量化模型（GGUF），图个隐私与离线。</p>

<div class="nh-grid">
  <a class="nh-card" href="https://github.com/ollama/ollama" target="_blank" rel="noopener noreferrer"><div class="nh-title">Ollama<span class="nh-badge">192k★</span></div><div class="nh-desc">一行命令在本地跑开源大模型（Intel Mac 走 CPU 推理，小模型可玩）</div></a>
  <a class="nh-card" href="https://github.com/ggml-org/llama.cpp" target="_blank" rel="noopener noreferrer"><div class="nh-title">llama.cpp<span class="nh-badge">141k★</span></div><div class="nh-desc">纯 C/C++ 高性能推理底座（已迁入 ggml-org 组织，旧 ggerganov 地址请更新）</div></a>
  <a class="nh-card" href="https://github.com/open-webui/open-webui" target="_blank" rel="noopener noreferrer"><div class="nh-title">Open WebUI<span class="nh-badge">162k★</span></div><div class="nh-desc">功能最完整的自托管大模型 Web 聊天界面，兼容 Ollama 与 OpenAI API</div></a>
  <a class="nh-card" href="https://ollama.com/library" target="_blank" rel="noopener noreferrer"><div class="nh-title">Ollama Model Library</div><div class="nh-desc">官方模型库：Llama / Qwen / DeepSeek 等开源模型的量化版本与运行指令速查</div></a>
</div>
</div>

<div class="nh-sec" id="tool-mcp">

## 03 · MCP 与 AI 应用工作流
<div class="nh-grid">
  <a class="nh-card" href="https://github.com/modelcontextprotocol/servers" target="_blank" rel="noopener noreferrer"><div class="nh-title">MCP Servers 官方仓库<span class="nh-badge">93k★</span></div><div class="nh-desc">给任意兼容 MCP 的客户端接文件系统、Git、浏览器、数据库等工具</div></a>
  <a class="nh-card" href="https://github.com/langgenius/dify" target="_blank" rel="noopener noreferrer"><div class="nh-title">Dify<span class="nh-badge">164k★</span></div><div class="nh-desc">开源 Agentic 工作流与 RAG 应用平台，可视化编排 LLM 应用</div></a>
  <a class="nh-card" href="https://modelcontextprotocol.io/" target="_blank" rel="noopener noreferrer"><div class="nh-title">MCP 官方文档</div><div class="nh-desc">自己写 MCP Server / Client 之前先读协议规范与 SDK 文档</div></a>
</div>
</div>

<div class="nh-sec" id="tool-aisec">

## 04 · AI 安全评测与红队工具
<p class="nh-note">安全工程师切入 AI 时代最顺手的切入点：把传统渗透的「验证与证据」思路搬到模型、Agent 和 MCP 供应链上。</p>

<div class="nh-grid">
  <a class="nh-card nh-featured" href="https://github.com/promptfoo/promptfoo" target="_blank" rel="noopener noreferrer"><div class="nh-title">promptfoo<span class="nh-badge new">29k★</span></div><div class="nh-desc">提示词/模型回归评测 + 自动化红队插件，适合接入 CI（核心保持 MIT 开源）</div></a>
  <a class="nh-card" href="https://github.com/NVIDIA/garak" target="_blank" rel="noopener noreferrer"><div class="nh-title">garak（NVIDIA）<span class="nh-badge">13.7k★</span></div><div class="nh-desc">大模型漏洞扫描器，覆盖越狱、注入、毒性、信息泄露（已迁至 NVIDIA 组织）</div></a>
  <a class="nh-card" href="https://github.com/microsoft/PyRIT" target="_blank" rel="noopener noreferrer"><div class="nh-title">PyRIT（Microsoft）<span class="nh-badge">5.5k★</span></div><div class="nh-desc">Python 编写的自动化 GenAI 红队框架（已迁至 microsoft 组织）</div></a>
  <a class="nh-card" href="https://github.com/Tencent/AI-Infra-Guard" target="_blank" rel="noopener noreferrer"><div class="nh-title">AI-Infra-Guard<span class="nh-badge new">国产实用</span></div><div class="nh-desc">腾讯朱雀实验室：MCP/Skills 供应链扫描 + Agent 红队 + AI 组件 CVE 检测</div></a>
  <a class="nh-card" href="https://github.com/UKGovernmentBEIS/inspect_ai" target="_blank" rel="noopener noreferrer"><div class="nh-title">Inspect AI（英国 AISI）<span class="nh-badge">3.7k★</span></div><div class="nh-desc">英国 AI 安全研究所官方评测框架，适合严谨复现模型能力与安全基准</div></a>
</div>
</div>

<div class="nh-sec" id="tool-sec">

## 05 · 渗透、扫描与资产测绘（精选活跃项）
<div class="nh-grid">
  <a class="nh-card" href="https://github.com/projectdiscovery/nuclei" target="_blank" rel="noopener noreferrer"><div class="nh-title">nuclei<span class="nh-badge">活跃</span></div><div class="nh-desc">基于 YAML 模板的高速漏洞扫描器</div></a>
  <a class="nh-card" href="https://github.com/projectdiscovery/nuclei-templates" target="_blank" rel="noopener noreferrer"><div class="nh-title">nuclei-templates</div><div class="nh-desc">nuclei 官方社区模板库（持续每日更新 CVE 检测）</div></a>
  <a class="nh-card" href="https://github.com/shadow1ng/fscan" target="_blank" rel="noopener noreferrer"><div class="nh-title">fscan<span class="nh-badge">活跃</span></div><div class="nh-desc">内网综合扫描（服务识别、弱口令与常见漏洞验证）</div></a>
  <a class="nh-card" href="https://github.com/maurosoria/dirsearch" target="_blank" rel="noopener noreferrer"><div class="nh-title">dirsearch<span class="nh-badge">活跃</span></div><div class="nh-desc">Web 目录与敏感路径扫描</div></a>
  <a class="nh-card" href="https://github.com/shmilylty/OneForAll" target="_blank" rel="noopener noreferrer"><div class="nh-title">OneForAll</div><div class="nh-desc">子域名收集工具，数据源丰富</div></a>
  <a class="nh-card" href="https://github.com/EnableSecurity/wafw00f" target="_blank" rel="noopener noreferrer"><div class="nh-title">wafw00f<span class="nh-badge">活跃</span></div><div class="nh-desc">识别目标站点 WAF 产品与指纹</div></a>
  <a class="nh-card" href="https://github.com/MobSF/Mobile-Security-Framework-MobSF" target="_blank" rel="noopener noreferrer"><div class="nh-title">MobSF<span class="nh-badge">活跃</span></div><div class="nh-desc">Android / iOS 移动应用自动化安全测试框架</div></a>
  <a class="nh-card" href="https://github.com/danielmiessler/SecLists" target="_blank" rel="noopener noreferrer"><div class="nh-title">SecLists<span class="nh-badge">76k★</span></div><div class="nh-desc">最经典的安全字典与 Payload 合集（替代原多个分散小字典）</div></a>
  <a class="nh-card" href="https://github.com/TheKingOfDuck/fuzzDicts" target="_blank" rel="noopener noreferrer"><div class="nh-title">fuzzDicts</div><div class="nh-desc">中文 Web 场景参数与目录 Fuzz 字典补充</div></a>
</div>
</div>

<div class="nh-sec" id="tool-re">

## 06 · 逆向与二进制利用
<div class="nh-grid">
  <a class="nh-card" href="https://github.com/NationalSecurityAgency/ghidra" target="_blank" rel="noopener noreferrer"><div class="nh-title">Ghidra<span class="nh-badge">活跃</span></div><div class="nh-desc">NSA 开源反汇编/反编译框架</div></a>
  <a class="nh-card" href="https://github.com/Gallopsled/pwntools" target="_blank" rel="noopener noreferrer"><div class="nh-title">pwntools<span class="nh-badge">14k★</span></div><div class="nh-desc">CTF PWN 与二进制利用脚本编写标准库</div></a>
  <a class="nh-card" href="https://github.com/avast/retdec" target="_blank" rel="noopener noreferrer"><div class="nh-title">RetDec<span class="nh-badge">活跃</span></div><div class="nh-desc">基于 LLVM 的机器码反编译器</div></a>
  <a class="nh-card" href="https://github.com/rohanpadhye/JQF" target="_blank" rel="noopener noreferrer"><div class="nh-title">JQF + Zest</div><div class="nh-desc">Java 覆盖率引导的语义级 Fuzzing 框架</div></a>
</div>
</div>

<div class="nh-sec" id="tool-net">

## 07 · 内网穿透与流量转发
<p class="nh-note">frp / Neo-reGeorg 本质是隧道转发工具，已从原 Webshell 分类拆出；停更的同类转发脚本已清理。</p>

<div class="nh-grid">
  <a class="nh-card" href="https://github.com/fatedier/frp" target="_blank" rel="noopener noreferrer"><div class="nh-title">frp<span class="nh-badge">活跃</span></div><div class="nh-desc">高性能内网穿透与反向代理（持续高频维护）</div></a>
  <a class="nh-card" href="https://github.com/L-codes/Neo-reGeorg" target="_blank" rel="noopener noreferrer"><div class="nh-title">Neo-reGeorg<span class="nh-badge">活跃</span></div><div class="nh-desc">reGeorg 的现代重构版（2026 年仍在更新）</div></a>
  <a class="nh-card" href="https://github.com/SummerSec/ShiroAttack2" target="_blank" rel="noopener noreferrer"><div class="nh-title">ShiroAttack2<span class="nh-badge">活跃</span></div><div class="nh-desc">唯一保留的 Shiro 综合利用代表（原页面 5 个重复/失效 Shiro 工具已清理）</div></a>
</div>
</div>
