---
title: BarPilot：给 Touch Bar 装上 AI，顺便养几只像素宠物
date: 2026-12-29 22:44:28
categories:
- AI
tags:
- macOS
- TouchBar
- 开源
- AI
---

## 前言

我手里这台深空灰的 MacBook Pro，放在今天看多少有点「时代遗孤」的气质：**第一代 16 英寸 MacBook Pro（2019 款）**，同时也是 **Intel MacBook Pro 时代的末代选手、最后一批搭载 Intel 芯片的 MacBook Pro**。

它是一台真正承上启下的机器：上一代被群嘲的蝴蝶键盘在它身上换回剪刀式妙控键盘，实体 `Esc` 键光荣回归，但苹果又固执地保留了那条窄窄的 Touch Bar——一手实体键、一手触控条，物理与激进方案同框，像极了那个时期苹果自己也没想太明白的状态。

但我确实喜欢它的设计。一体成型的铝合金机身线条干净利落，当年收窄边框后那块 16 英寸视网膜屏看着依然通透舒服，Touch Bar 本身息着屏时像一道嵌在键盘上方的黑玉饰条。不夸张地说，每次掀开屏幕看到这条细长的玻璃条，我还是会觉得好看。

只可惜，好看的代价由我的手掌和耳朵来扛：

- **轻微负载就发烫**：开十几个浏览器标签页，再跑个编译，掌托位置很快从「温热」进化到「暖手宝」。冬天不用开暖气，夏天只想给它铺冰袋。
- **咆哮的风扇**：风扇一旦转起来，那动静不像笔记本电脑，更像工位上停了架准备起飞的直升机，隔壁同事隔着耳机都能听见。
- **出门必带扩展坞的痛**：四个雷雳 3（USB-C）接口走天下，桌面上看确实极简高级；直到你想插个 U 盘、接个 HDMI 投屏、读张 SD 卡，才发现没带那块「八爪鱼」扩展坞就跟没带钥匙出门一样——到了会议室只能对着投影仪面面相觑。

后来苹果转身拥抱 Apple Silicon，Touch Bar 逐渐被边缘化，最后干脆从 MacBook Pro 产品线上撤掉了。我以前一直用 Pock 把 Dock 搬到 Touch Bar 上，结果 Pock 也停更了，跟着新系统升级陆续出现各种毛病。眼看着这条细长的玻璃条从「下一代交互」变成「苹果不想提的黑历史」，我这台老 MacBook Pro 却还没打算退役。

于是我在开源项目 [MTMR](https://github.com/Toxblh/MTMR)（MIT License）的基础上深度二次开发，写了 **BarPilot**：一个终端 / CLI 美学、能养像素宠物、能一键调用 AI、还能替我盯着 AI Coding Agent 干活的 Touch Bar 工具。

别人起飞靠发动机，我这台机器起飞靠风扇——那总得有个飞行员吧？这就是 **BarPilot** 名字的由来，菜单栏图标和默认宠物也都戴上了护目镜。

<!-- more -->

- 源码：[github.com/Coldwave96/BarPilot](https://github.com/Coldwave96/BarPilot)
- 发布页：[GitHub Releases](https://github.com/Coldwave96/BarPilot/releases)
- 上游项目：[Toxblh/MTMR](https://github.com/Toxblh/MTMR)

<center>
    <img src="/img/BarPilot/hero-touchbar-pets.png" width="850" alt="BarPilot 触控栏默认布局与 6 款原创像素宠物">
</center>

## BarPilot 是什么

一句话概括：**BarPilot 是一个基于 MTMR 深度定制的 macOS Touch Bar 效率工具，MIT 开源，macOS 12+ 可用，同时提供 Intel `x86_64` 与 Apple Silicon `arm64` 的 Universal 通用构建。**

它没有去模仿 macOS 原生的拟物风，而是把整条 Touch Bar 做成了一个小型终端驾驶舱：背景是 `#0D1117` 深色画布，面板是 `#161B22` 配 `1px` 细框线，主色调用荧光绿 `#3FB950`，再点缀琥珀色 `#D29922`，文字统一用等宽字体。跟我的终端配色是一家人，放在 Touch Bar 上看着非常顺眼。

写它主要想解决我自己的三个痛点：

1. **Touch Bar 沦为高级装饰品**：系统自带的控件逻辑经常「切 App 就给我乱变」，原来顺手的第三方方案又停更了。我还挺喜欢摸触控条的，不想被迫回去摸键盘上的 F 键区。
2. **调 AI 的操作链太碎**：选中一段英文、一段报错或者几行代码想让 AI 看一眼，传统流程是 `⌘C` → 切窗口/唤起聊天软件 → 粘贴 → 等输出 → 复制 → 切回来。不但打断思路，还顺手把剪贴板里原本的东西冲掉了。
3. **AI Coding Agent 是个「注意力黑洞」**：让 Claude Code 或 Codex 在后台跑任务，我切去浏览器查个资料，过十分钟回来一看——它要么卡在那里等我批权限干瞪眼，要么早就跑完或者报错了，只有我自己毫不知情。

BarPilot 就是围绕这三件事做的。

## 重新排布的触控栏：一块顺手的终端面板

默认布局按「左、中、右」三段组织，一共 15 个内置组件，打开就是这个样子：

| 区域 | 默认内容 | 细节 |
| --- | --- | --- |
| **左侧** | 退出触控栏（`×`）、像素宠物（`pilotPet`）、天气（`weather`） | 天气直接接 Open-Meteo，**不用去申请天气 API Key**；可指定城市或用带 6 小时缓存的 IP 粗定位，**不需要系统定位权限** |
| **中间** | 通用 AI 按钮（翻译 / 润色 / 解释代码 / 总结）＋ 按 App 切换的专属按钮 | 根据前台应用 `matchAppId` 自动换；通用按钮与专属按钮同时出现时，中间自动画一条 `1pt × 16pt` 的细竖线分隔 |
| **右侧** | 亮度滑块、静音键、音量滑块、锁屏键 | 亮度灯泡的光芒会随亮度实时变化；静音图标在 `speaker.slash` 和声波之间切换；音量滑块按音量显示 1~3 道波纹 |

基础的触控栏定制能力完整继承了 MTMR 的底子，菜单栏上的护目镜图标是总开关：

- **核心入口**：偏好设置（`⌘,`）、自定触控栏编辑器（`⌘K`，支持实时预览布局）、重新加载配置（`⌘R`）。
- **快捷切换**：「电子宠物 ▸」带像素预览图秒切、一键重置为待机；「AI 配置 ▸」即时切换当前用的模型配置；「复制钩子 ▸」直接复制各类接入配置。
- **日常开关**：开机启动、触控板触觉反馈、隐藏系统控制条（Control Strip）、当前 App 黑名单（比如打游戏时自动让位），以及中英文界面实时切换。

## 养在 Touch Bar 上的六只像素宠物

起名 BarPilot（领航员）不能只图好听，触控栏左侧常驻的这位小乘客才是真正的主角（`pilotPet`）。

目前内置了 **6 款原创 16×16 像素角色**，全部用 CoreGraphics 按像素矩阵纯代码绘制，关闭抗锯齿插值（`interpolationQuality = .none`），放大后像素边缘锋利不糊：

| 物种 | 配置 ID | 移动方式 | 长相特点 |
| --- | --- | --- | --- |
| **飞行员猫** | `aviatorCat` | 直立漫步 | 经典护目镜＋皮质飞行帽，正牌「领航员」 |
| **像素柴犬** | `shiba` | 四足小跑 | 系着红领巾的四足柴犬 |
| **小企鹅** | `penguin` | 左右摇摆 | 冰蓝围巾配金色喙，一摇一摆 |
| **迷你机器人** | `miniBot` | 轻快巡游 | 发光面罩加胸口 LED，机械感十足 |
| **锦鲤** | `koi` | **持续游动** | 红白配色摆尾前进，自带 `±1.5pt` 水波起伏 |
| **老鹰** | `eagle` | **持续飞翔** | 白头苍鹰扇翅滑翔，走高空弧线起伏 |

前四只会停下来踱步、歇一会儿，后两只则是真正「不落地」的选手——锦鲤一直在 Touch Bar 上游泳，老鹰一直在盘旋，我个人特别喜欢这两款。

动效上也刻意克制：帧率严格限制在 **`≤ 12 FPS`**，一旦息屏、锁屏、窗口遮挡或组件离屏，定时器直接停到 **`0 FPS`**。自嘲一下，Intel CPU 的发热量已经够让我当暖手宝了，真不能再让几只像素小猫在后台加班给散热添乱。

日常交互分两种：

- **闲着的时候点它**：触发「撸宠」反馈，头顶冒小爱心，配一次轻轻的触控板震动（严格说震的是触控板马达，但手指的余韵也算仪式感）。
- **后台有任务时**显示五态动画：`idle`（巡游/眨眼/打盹）、`working`（忙碌工作）、`waiting`（亮黄色 `!` 等待确认）、`done`（冒星星庆祝）、`error`（冒烟加红色 `!`）。这时候点宠物，会直接跳回报告状态的那个应用。

偏好设置里的 `$ pets` 页面可以直接切换物种，还能点 `idle` / `working` / `waiting` / `done` / `error` 五个按钮实时预览对应状态：

<center>
    <img src="/img/BarPilot/preferences-pets.png" width="780" alt="BarPilot 电子宠物偏好设置与五态实时预览">
</center>

## 一键 AI 动作：选中即问，不碰你的剪贴板

Touch Bar 正中间这一排按钮叫 `aiAction`，是我日常使用频率最高的一块。

### 预置了哪些动作

BarPilot 默认给了四个通用按钮和一组按应用出现的「情境按钮」，提示词都写好了，装上就能用：

- **通用四个**：
  - **翻译**：自动中英互译（中文译成英文、其他语言译成简体中文），只输出译文，不说客套话；
  - **润色**：保持原意、语气自然、更简洁清晰，只输出润色后的内容；
  - **解释代码**：用简洁中文讲清核心逻辑、输入输出和潜在风险；
  - **总结**：压缩成不超过 3 条要点，突出关键结论和行动项。
- **按 App 出现的专属动作**（通过 `matchAppId` 匹配 Bundle ID）：
  - **VS Code** 里多出 `Commit Msg`（根据 git diff 或改动说明生成 Conventional Commits 提交信息）和 `解释报错`；
  - **iTerm2** 和 **macOS 自带终端**里多出终端语境的 `解释报错`（给根因说明和可直接执行的修复命令）。

提示词都是普通配置项，在 `defaultPreset.json` 或自定编辑器里就能改成自己的口味，比如加一个「把这段话改得适合发给领导看」。

### 输入读取：只读，不乱动我的剪贴板

这一个小细节我自己用得很爽：

- **优先走辅助功能（Accessibility）只读接口**拿选中的文本和它在屏幕上的坐标，**绝不模拟 `⌘C`**。所以不会把我剪贴板里刚复制好的代码片段顶掉，也不会触发目标 App 奇怪的复制事件；只有没选文字、走剪贴板兜底时，才读取纯文本剪贴板内容。
- **密码管理器直接拉黑**：内置了 `SensitiveAppGuard`，遇到 1Password、Bitwarden、KeePassXC、macOS 自带的「密码 / 钥匙串访问」、LastPass、Dashlane 这类密码管理工具时自动拦截，敏感信息不会往外发。

### 模型与 Key：BYOK，存进钥匙串

BarPilot 的 AI 是自带 Key 模式，内置了 **OpenAI**、**DeepSeek**、**Ollama（本地）** 和 **自定义 OpenAI 兼容接口**模板：

- Profile 名称、模型 ID、Base URL、System Prompt 都能自己填；接本地 Ollama 或 `localhost` / `127.0.0.1` 接口时不用填 Key 也能直接用。
- API Key **只存放在 macOS 钥匙串**里（服务名 `com.coldwave96.BarPilot.ai`），打开设置页面时只检查「这个 Key 存没存过」的元数据——**不会每次打开偏好设置就弹出一串要求输入开机密码的授权框**。存没存好、连不连得通，点一下「测试连接」就知道。

<center>
    <img src="/img/BarPilot/preferences-ai.png" width="640" alt="BarPilot AI Profile 配置与悬浮窗弹出位置设置">
</center>

### 结果展示：选区旁边的终端小窗

点下 Touch Bar 上的按钮后，结果不会塞进那条只有 30pt 高的窄条里硬挤，而是弹出一个终端风格的小悬浮窗：

- **位置聪明**：默认弹在**选中文字的正下方**，靠近屏幕边缘时自动翻转方向防止跑出屏幕；如果是剪贴板兜底触发，就回退到鼠标指针附近。偏好设置里有 3×2 网格可以选 6 种固定位置（选中文本下方 / 上方 / 鼠标附近 / 右下角 / 右上角 / 屏幕居中）。
- **流式渲染**：支持流式输出和思考模型的 `Thinking…` 中间态；正文用终端风等宽字体渲染 Markdown，标题、加粗、列表、行内代码高亮都有，读代码解释很舒服。
- **收尾干净**：生成中可以点 **停止**，不满意可以 **重试（Retry）**；按 `Enter` 复制原始 Markdown 文本，按 `Esc` 关闭窗口，**关闭后自动把焦点还给刚才正在用的 App**。

坦白说一句，BarPilot 目前只负责把结果给你看清楚、复制走，**不会自动把结果替换回原文**。复制之后那一下 `⌘V` 我留给了手动——既省得误改稿子，也给手指保留一点运动量。

<center>
    <img src="/img/BarPilot/ai-floating-panel.png" width="680" alt="BarPilot AI 解释代码的终端风 Markdown 悬浮窗">
</center>

## Status Bus 与钩子：让宠物替我盯着 Agent 干活

如果说 AI 按钮解决的是「主动问 AI」，那这部分解决的就是「AI 在背后干活时别把我忘了」。

想象这个画面：终端里 Claude Code 正在改代码，我切到 Safari 看文档。两分钟后它要执行一条需要确认的命令——Touch Bar 左侧那只猫头顶亮起黄色的 `!`，旁边挂着简短提示文字。我手指往下一点宠物，它直接帮我切回那个终端窗口。确认完再继续干活，全程不用在屏幕上来回翻窗口找它跑到哪一步了。

### 背后的原理：一条本地 Unix Socket

BarPilot 在本机监听一个 Unix Domain Socket：

```text
~/Library/Application Support/BarPilot/barpilot.sock
```

Socket 权限设为 `0600`（只有当前用户自己能读写），接收单行 JSON 消息，**所有状态通信只留在本机，不往任何服务器发送**。

同时跑了好几个任务怎么办？BarPilot 按 `source` 区分不同来源，按下面的优先级自动仲裁当前显示哪一个：

```text
waiting > error > working > done > idle
```

把 `waiting` 排在第一位是我特意设计的：十个任务都在跑不要紧，**最该被看见的是「卡住了、正等我拍板」的那一个**。而 `done` 默认只停留 4 秒（庆祝完自动退场回到待机），不会一直在那占着位置。

### 内置三套钩子，复制粘贴就能接上

不用自己研究 Socket 协议，菜单栏「复制钩子 ▸」和偏好设置的 `$ hooks` 页面已经把配置准备好了，点「复制」时会自动把脚本同步到 `~/Library/Application Support/BarPilot/hooks/` 并加好可执行权限：

1. **`zsh` 钩子**：往 `~/.zshrc` 加一行 `source` 并重开终端即可。它会自动盯执行超过 **5 秒**的终端命令：开跑报 `working`，跑完按退出码报 `done` 或 `error`。以后跑漫长的编译和安装脚本，不用隔一会儿切回终端看一眼了。
2. **统一 `agent-hook.sh` 适配脚本**：一个脚本同时支持 **Claude Code**（`~/.claude/settings.json`）、**OpenAI Codex CLI**（`~/.codex/hooks.json` 及 `config.toml` 的 `notify`）和 **Antigravity**（`~/.gemini/config/hooks.json` 或 `.agents/hooks.json`）。
   - 三者各自使用独立的 `source`（`claude-code` / `codex` / `antigravity`），同时跑两个不同的 Agent 也不会互相覆盖状态。
   - 状态映射已经按各家的钩子事件接好了：比如 Claude Code 的 `Notification` / `PermissionRequest` 和 Codex 的 `approval-requested` 会触发 **`waiting`**；提交任务和调用工具触发 **`working`**（旁边标签直接显示正在调用的工具名）；任务正常结束触发 **`done`**。终端 App 也会自动识别（支持 iTerm2、macOS 终端、VS Code、Warp、WezTerm、Ghostty），点宠物就能准确跳回去。
   - 脚本里写了两个防御性小细节：一是**永远以退出码 0 退出**，哪怕 BarPilot 没开，钩子也绝不会把 AI Agent 卡死或打断；二是对于要求严格 stdout 格式的 Antigravity，即使 BarPilot 没在运行也会固定输出合法的 protojson（`{}`），不给对方解析器添堵。

<center>
    <img src="/img/BarPilot/preferences-hooks.png" width="650" alt="BarPilot Status Bus 路径、zsh 钩子与 AI Agent 钩子配置">
</center>

### 想自己接别的任务也很简单

协议就是一行 JSON，CI 脚本、构建脚本或者任何命令行程序都能直接往 Socket 里写：

```json
{"state":"working","label":"Building","app":"com.microsoft.VSCode","ttl":120,"source":"ci-build"}
```

其中 `state` 必填，其余字段都可省：`label` 是宠物旁边的小字，`app` 是点宠物后要激活的目标 App Bundle ID，`ttl` 是状态过期秒数，`source` 用来区分并发任务。

仓库 `scripts/` 目录里还顺手放了两个现成的小脚本：

```bash
# 手动推一条状态给 Touch Bar
./scripts/bp-notify.sh working "Compiling" "com.googlecode.iterm2" 120 my-build

# 包裹任意命令：运行时报 working，结束后按退出码报 done / error
./scripts/bp-wrap.sh xcodebuild test
```

第二条对我这种懒人特别实用，在原有命令前面套一层 `bp-wrap.sh`，编译结束宠物就开始冒星星，编译炸了它就冒烟，不用改任何构建配置。

## 怎么装上试试

BarPilot 支持 **macOS 12+**，提供同时包含 Intel `x86_64` 和 Apple Silicon `arm64` 的 Universal 包。有 Touch Bar 的 MacBook Pro 都能跑（没有 Touch Bar 的苹果芯片 Mac 跑起来当然也没啥意义，画面不会出现在屏幕上）。

### 方式一：下载 DMG

前往 [GitHub Releases](https://github.com/Coldwave96/BarPilot/releases) 下载 `BarPilot-<version>-universal.dmg`（或对应的 zip 包），把 `BarPilot.app` 拖进 `/Applications`。

需要说明一下：目前的构建是**本地自签名**的，没有走苹果开发者证书公证。如果拖进去后 macOS 弹窗提示无法打开或来自身份不明的开发者，在终端执行一次下面这行命令清掉隔离属性即可：

```bash
xattr -dr com.apple.quarantine /Applications/BarPilot.app
```

### 方式二：本地编译安装

手边有 Xcode 的话，我更建议自己编译一份，干净透明：

```bash
git clone https://github.com/Coldwave96/BarPilot.git
cd BarPilot

# Release 编译、签名校验并安装启动到 /Applications/BarPilot.app
./scripts/install.sh

# 日常改代码时用 Debug 编译并运行
./scripts/dev.sh
```

一个小建议：按 README 里的做法，在钥匙串里建一个名为 `LocalDevCert` 的本地自签名证书供脚本签名用。macOS 判断「还是不是原来那个 App」看的是签名身份，用稳定的本地证书签，之后每次改代码重编译，**辅助功能权限和钥匙串里的 API Key 访问授权都不会失效**；否则每次编译完都要去系统设置里把权限关了重开，很磨人。

### 第一次打开的 4 步上手

1. **授予辅助功能权限**：首次启动按系统提示允许，AI 动作需要用它只读取选中文本和屏幕位置。
2. **配好 AI 模型**：打开偏好设置（`⌘,`）里的 `$ ai`，选 OpenAI / DeepSeek / Ollama / 自定义模板，填 Key 存进钥匙串（或本地 Ollama 直接留空），点「测试连接」确认通了再保存。
3. **接上终端和 Agent**：去菜单栏护目镜图标 →「复制钩子 ▸」，或者在 `$ hooks` 页面复制 zsh 配置行和对应 Agent 的 JSON 块，合并到 `~/.zshrc`、`~/.claude/settings.json` 等对应文件里。复制时脚本已经自动就位了。
4. **挑一只顺眼的宠物**：菜单栏 →「电子宠物 ▸」里挨个看看像素预览，喜欢安静换柴犬，喜欢一直动的选锦鲤或老鹰。

另外，项目自带了 **96 项单元测试**，覆盖宠物状态机、AI 客户端与流式解析、钥匙串存取、StatusBus 仲裁、布局与本地化等核心逻辑，改代码时跑一遍也比较安心：

```bash
xcodebuild test -project BarPilot.xcodeproj -scheme BarPilot -configuration Debug -arch x86_64 -derivedDataPath .build
```

## 写在最后

把这台 2019 款 16 英寸 MacBook Pro 放到 2026 年来看，它确实毛病不少：负载稍高一点风扇就急着表态，夏天摸掌托得留神，出个门包里永远要多塞一块扩展坞，连系统大版本的尽头都已经能望见。苹果当年在这条细窄的玻璃条上押过一次激进的注，后来又亲手把它收了回去。

可我还是挺喜欢它身上那股「承上启下」的劲儿——实体 `Esc` 键和 Touch Bar 并排待在那儿，像两个时代暂时握手言和。

现在每次低头，看到护目镜小猫在荧光绿的终端面板旁边慢慢溜达，或者红白锦鲤绕着亮度条游来游去；选中一行报错点一下「解释报错」，答案带着等宽字体的排版流式冒出来；远处 Agent 跑完了，小家伙举个牌子喊我回去验收——这时候我会觉得，这条被时代抛弃的 Touch Bar，好像又有了新的用处。

苹果不陪这块试验田玩了，那我就自己种点菜、养几只像素小动物，挺好。反正机器闲着也会发热，不如把这点热量用来养宠物。

如果你手里也有一台舍不得换的 Touch Bar MacBook，欢迎去 [GitHub](https://github.com/Coldwave96/BarPilot) 下载源码或 DMG 玩玩，提 issue 或者交流布局灵感都很欢迎。
