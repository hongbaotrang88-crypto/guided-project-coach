# guided-project-coach（5 步项目实战教练）

[![License: MIT](https://img.shields.io/badge/License-MIT-2ea44f.svg)](./LICENSE)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-blue.svg)](#安装方式)
[![Works With](https://img.shields.io/badge/Works%20With-Antigravity%20%7C%20Claude%20Code%20%7C%20Codex-111111.svg)](#安装方式)
[![Companion](https://img.shields.io/badge/Optional%20Companion-agent--cast-f59e0b.svg)](#生态联动与致谢)

![guided-project-coach 5 步项目实战教练](./assets/social-preview.png)

> **专治 AI 编程“越改越乱、改崩回不去”——给新手和个人开发者的 5 步防翻车项目教练 Skill。**
>
> *A beginner-friendly, 5-stage engineering coach skill for AI coding agents: Git safety net → 4-element spec → optional multi-model review → evidence-based verification → plain-language debrief.*

---

## 它是怎么来的（Origin Story）

这个 Skill 不是凭空拍脑袋写出来的，而是我作为一个非专业程序员，在真实项目里一路踩坑逼出来的：

1. **以前是怎么干活的**：让 AI 帮改本地小工具，每次动手前全靠手动复制 `xxx.py.bak-20260101` 留备份，改大一点就怕把原本正在跑的脚本弄坏；
2. **看完大佬分享后的焦虑**：读了 **数字生命卡兹克** 关于 Google Antigravity 和多模型调度 Skill（`agent-cast`）的分享后，一度觉得高手的工程玩法离自己太远；
3. **亲手在真实项目里跑通一遍**：我让 AI 当副驾，拿自己本地正在运行的脚本从 0 到 1 走了一遍完整工程流——先写 `.gitignore` 避开上万个动态数据文件再建 Git 基线、用「4 要素」划清红线再写代码、改完后真开浏览器点击验收（当场揪出了 2 个肉眼才看得到的排版和隐藏 Bug）；
4. **把踩过的坑固化成 Skill**：跑通那一刻才发现，**大神的核心根本不是背了多少命令，而是承认人会忘、AI 会粗心，然后用清晰的步骤和护栏把不确定性关进笼子里**。

于是我把这套亲手跑通的 5 步流程整理成了一个**纯文本、零依赖**的开源 Skill，装上就能直接用。

---

## 装上前后有什么区别？

| 常见翻车现场（直接跟 AI 瞎聊） | 装上 `guided-project-coach` 后 |
| :--- | :--- |
| 想到一句丢一句，AI 顺手把原本能跑的旧脚本改崩 | **先装安全气囊**：只读摸底 + 排雷密钥 + 先写 `.gitignore` 再存 Git 基线 |
| 需求没对齐就开写，引入一堆重型依赖、越改越偏 | **先定 4 要素再动手**：目标、不能动的红线、排除项、验收标准，你点头才写代码 |
| 想借其他模型把关，遇到未登录/报错 AI 原地死循环 | **原生联动 `agent-cast`（可选）**：外援异常立刻停下说明原因，绝不死磕重试 |
| AI 嘴上说“已经改好了”，自己打开页面全是报错和重叠 | **强制拿真证据验收**：跑脚本校验 / 真开浏览器点交互并截屏，修完细节再存 Git 档 |
| 做完只剩一堆看不懂的代码，下次换项目照样迷茫 | **收尾大白话复盘**：讲清每步为什么这么做，把一次实操沉淀成自己的长期习惯 |

---

## 5 步实战流程图

```mermaid
flowchart TD
    S1["第 1 关：摸底项目 & 装上 Git 安全气囊（排雷密钥 · 写 .gitignore · 存基线档）"]
    G1{"关键拍板 ①：确认 Git 黑白名单"}
    S2["第 2 关：写出 4 要素需求简报（目标 · 红线 · 排除项 · 验收标准）"]
    G2{"关键拍板 ②：确认方案 & 是否启用多模型外援"}
    S3["第 3 关：多模型把关（可选复用 agent-cast · 异常不死循环）"]
    S4["第 4 关：小步落地 & 真实证据验收（严守红线 · 实测/浏览器截屏 · 干净提交）"]
    S5["第 5 关：大白话复盘 & 交付（产出清单 · Git 记录 · 思维沉淀）"]

    S1 --> G1 --> S2 --> G2
    G2 -->|"启用外援"| S3 --> S4
    G2 -->|"单人闭环"| S4
    S4 --> S5
```

> **副驾节奏设计**：只在 **Git 黑白名单**、**4 要素方案**、**外援异常处理** 这 3 个关键节点停下来请你拍板；其余步骤由 AI 自动顺畅推进，既不丢掌控感，也不会每一步都烦你。

---

## 装完后实际怎么对话？（脱敏示例）

你只需要像平时聊天一样开口：

> **你**：“按项目教练流程，带我给这个本地数据脚本加一个可视化网页看板。”

> **AI（自动激活 `guided-project-coach`）**：
> - **第 1 关停顿**：“我只读扫描完目录了，里面除了几十 KB 脚本，还有上万个动态数据文件和 `.bak` 备份。建议先写 `.gitignore` 忽略 `data/`、`logs/` 和历史备份，只让 Git 管源码。确认后我立刻初始化 Git 并存基线档？”
> - **第 2 关停顿**：“读完真实数据字段了，这是本次 **4 要素简报**：① 目标：零依赖本地看板 ② 红线：不碰现有采集脚本和 `data/` ③ 排除：不上数据库/构建链 ④ 验收：本地启动 + 浏览器实测 0 报错。请老板拍板，顺便选下这轮要不要叫外援审方案？”
> - **第 4 关自动验收**：“页面已落地，我刚在内置浏览器里点了一遍筛选和搜索，抓出 2 个排版小毛病并修完复核通过了，已存下干净的 Git 存档……”

---

## 安装方式

本 Skill 为**纯指令型（核心只有一份 [SKILL.md](./SKILL.md)，零脚本、零第三方依赖、不存任何密钥）**，支持 Antigravity、Claude Code、Codex 等主流 AI 编程助手。

### 方式一：一句话让 AI 帮你装（推荐，最省事）

直接对你正在用的 AI 助手说：

```text
帮我安装这个 skill：https://github.com/hongbaotrang88-crypto/guided-project-coach
```

### 方式二：命令行安装（多工具共用一份）

```bash
git clone https://github.com/hongbaotrang88-crypto/guided-project-coach.git ~/.agents/skills/guided-project-coach

# 如果同时用 Claude Code，可建一条软链接共用同一份：
mkdir -p ~/.claude/skills && ln -sfn ~/.agents/skills/guided-project-coach ~/.claude/skills/guided-project-coach
```

> Antigravity 与 Codex 默认自动识别 `~/.agents/skills/`；装好后新开一段对话即可生效。

---

## 平时怎么触发？

不用背命令，在任意项目里直接说人话就行：

- **“按项目教练流程，带我给这个项目做一个前端页面。”**
- **“手把手带我稳妥推进这个项目，先建 Git 再按 4 要素规划。”**
- **“用 `guided-project-coach` 帮我优化这个脚本，别动线上正在跑的任务。”**

---

## 生态联动与致谢

- 本项目的工作流设计与护栏思想深受 **数字生命卡兹克** 关于 Google Antigravity 与多模型协作的实践启发，在此真诚致谢。
- **定位互补**：
  - [`agent-cast`](https://github.com/KKKKhazix/khazix-skills/tree/main/agent-cast)（开源自 `KKKKhazix/khazix-skills`）负责**底层多模型调度引擎**；
  - **`guided-project-coach`** 负责**面向新手和个人开发者的端到端 5 步项目流程教练**。
- **单独安装即可完整跑通**；如果本机同时安装了 `agent-cast`，第 3 关会自动识别并解锁「多模型审方案 / 审改动」能力，没有安装时会自动平滑跳过，绝不卡死流程。

---

## 一起把护栏越磨越顺手

如果你用这套流程做真实项目时，遇到了新的翻车坑、或者觉得哪一关的规则可以更顺手，非常欢迎直接提一个 [Issue](https://github.com/hongbaotrang88-crypto/guided-project-coach/issues) 或 PR——每一次真实踩坑，我都会把对应的护栏补进下一版 `SKILL.md` 里。

如果觉得对你有帮助，欢迎点一颗 **Star** 支持一下！

---

## 开源协议

本项目基于 [MIT License](./LICENSE) 开源，欢迎自由使用、修改与分享。
