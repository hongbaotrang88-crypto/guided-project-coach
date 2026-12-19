# guided-project-coach（5 步项目实战教练 Skill）

一个面向 **AI 编程新手与个人开发者** 的开源 Agent Skill：把高手做项目的工程思维，封装成一套**不用死记硬背、按部就班就能跑通的 5 步实战工作流**。

装上它之后，AI 不再一上来就闷头乱改代码，而是像靠谱的副驾教练一样，带你稳稳走完 **「摸底建 Git → 4 要素拍板 → 可选多模型把关 → 落地与真实验收 → 大白话复盘」** 全流程。

---

## 它解决什么痛点？

新手用 AI 做真实项目时，最容易踩 4 个坑：
1. **不敢让 AI 改，改坏回不去** → 本流程第 1 关强制先写 `.gitignore`（防把大体积数据/日志/密钥提交进去），再存 Git 基线档，彻底告别手动 `.bak` 备份。
2. **需求没想清就动手，越改越乱** → 第 2 关动手前先用大白话对齐 **4 要素**（目标和为什么 / 不要动的红线 / 已排除的做法 / 怎样算做完），老板拍板再写代码。
3. **想多模型交叉把关，又怕配置复杂卡死** → 第 3 关原生联动 [`agent-cast`](https://github.com/KKKKhazix/khazix-skills/tree/main/agent-cast)（可选），遇到外援未登录或报错绝不死循环，立刻说明原因让你选「换人 / 跳过」。
4. **AI 嘴上说“改好了”，打开全是坑** → 第 4 关强制要求拿**真实证据验收**（跑测试 / 真开浏览器点交互并截屏），修完肉眼抓出的细节才算完工并存 Git 档。

---

## 5 步流程一览

| 关卡 | 做什么 | 交互节奏 |
| :--- | :--- | :--- |
| **第 1 关：摸底 & Git 安全气囊** | 只读扫描目录、排查敏感密钥、起草 `.gitignore` 并存基线档 | **停下拍板**（确认黑白名单） |
| **第 2 关：4 要素需求简报** | 基于真实代码/数据写清目标、红线、排除项和验收标准 | **停下拍板**（确认方案与协作方式） |
| **第 3 关：多模型把关（可选）** | 复用 `agent-cast` 审方案或审改动，主助手回代码核实后再汇报 | **按需停顿**（外援异常绝不死循环） |
| **第 4 关：小步落地 & 证据验收** | 严守红线编码 → 跑测试 / 开浏览器真验收 → 修完细节存干净 Git 档 | 自动顺畅推进 |
| **第 5 关：大白话复盘** | 交付文件链接、Git 存档号与 3–5 条可复用的思维复盘 | 收尾总结 |

---

## 安装方式

本 Skill 为**纯指令型（只有 `SKILL.md`，零脚本、零第三方依赖）**，支持 Antigravity、Claude Code、Codex 等主流 AI 编程助手。

### 方式一：一句话让 AI 帮你装（最省事）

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

## 平时怎么用？

装好后不用记任何命令，在任意项目里直接说人话就能触发：

- **“按项目教练流程，带我给这个项目做一个本地可视化前端。”**
- **“手把手带我稳妥推进这个项目，先建 Git 再按 4 要素规划。”**
- **“用 `guided-project-coach` 带我重构一下这个脚本，别动线上定时任务。”**

### 可选增强：多模型交叉把关

如果你希望在第 3 关自动召唤本机的 Codex / Claude / Gemini 互相审方案或审改动，可以顺手安装 [`agent-cast`](https://github.com/KKKKhazix/khazix-skills/tree/main/agent-cast)。不安装也完全不影响使用，流程会自动平滑跳过第 3 关。

---

## 开源协议

本项目基于 [MIT License](./LICENSE) 开源，欢迎自由使用、修改和分享给身边的朋友。
