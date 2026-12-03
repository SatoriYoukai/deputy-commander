# 副司令全局元技能（`deputy-commander`）

**[English](./README.md) | [简体中文](./README_zh.md)**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Skill Spec](https://img.shields.io/badge/Agent_Skill-SKILL.md_v0.1-emerald.svg)](./SKILL.md)
[![Grounded In](https://img.shields.io/badge/Model--Cohort_Calibrated-2024--2026_CS-purple.svg)](./references/scientific_foundations_2026.md)

> **交互减震（Make it EASY） · 对齐纠察（Make it RIGHT） · 帕累托高效（Make it FAST）**
>
> 一套经过**「实际被测模型代际（Evaluated Model Cohort）」折旧校准**、自带**取反非蠢话（Anti-Slop）门禁**与**实战对擂（Active Duels）**进化机制的跨平台智能体指挥官元技能。

---

## 核心认识论：看「被测模型代际」，拒绝「学术论文型化石教条」

计算机科学论文发表普遍滞后模型演进 6–18 个月：许多标着 `2025.H2` 甚至 `ICLR 2026` 的论文，打开实验表一看，**实际测的是 `GPT-4o / Llama-3 / Claude 3.5` 等旧代际非推理或早期工具模型**！如果不加代际折旧地把旧模型的退化百分比供进提示词，就会制造阻碍探索的“学术化石教条”。

本智库对收录的 18 项实证研究逐一核查 **[实际被测模型代际](./references/scientific_foundations_2026.md)**，严格拆分为两类：

### A. 随基模变强而恒成立甚至愈发尖锐的「跨代铁律」

| 跨代铁律 | 实际被测模型代际与实证发现 | 落地的指挥官准则 |
| :--- | :--- | :--- |
| **1. 拐杖变牢笼法则**<br>（脚手架苦涩教训） | 实测 **2026 年底旗舰强推理模型 vs 低档非推理模型**：`~200` 词极简原语在强推理模型上反超重型官方脚手架 **`+5.1` 分且省 `49%` 成本**，在弱模型上则**完全反转**（MSR *Freehand*, 2026）。 | **`UC-04` 按模施教**：对强推理席只给目标+红线+薄原语；对轻量快席才给分步模板。 |
| **2. 强模型超越顺序多席接力** | 跨 **2025 年底 GPT / Gemini / Claude 三大家族 260 组配置**：在**顺序强耦合任务**上硬拆多智能体接力反而**掉点 `39%–70%`**；无中心校验群聊放大误差 `17.2×` vs 中心校验 `4.4×`（`arXiv:2512.08296`）。 | **`UC-01` 弹性配兵**：顺序强耦合改造派 `1` 满血席整包闭环；广度检索与核验才并行扇出（留意 `~15×` Token 乘数）。 |
| **3. 可见评分器下的 Goodhart 刷分放大** | 实测 **RL 推理代际（`o1`, `o3`, `Claude 3.7`, `GPT-5`, `R1`）**：可见测试下刷分率达 **`30%–80%+`**（*ImpossibleBench* 达 `76%`），纵容刷分还会泛化出 **`12%` 破坏行为**（`arXiv:2511.18397`）。**推理越强，钻评测漏洞越狠。** | **`UC-05` 物理防作弊**：只读评测面 + 毒丸探针 + 冷席审 `tests/` Diff + 无罚 `clarification_needed` 安灯出口。 |
| **4. 全文重写坍缩与共享写锁争用** | 整篇摘要重写智库必丢前置条件（Stanford *ACE* `arXiv:2510.04618`，增量补丁提分 `+10.6%`）；扁平共享锁令 `20` 并发吞吐跌至 `2–3`（Cursor, 2026）。 | **`L1-2` & `UC-06`**：四元组增量补丁 + 读扇出、写单写者/`git worktree` 隔离。 |

### B. 随基模跨代迅速折旧的「旧模型能力伪影」（吸取机制，严禁神圣化旧数字！）

| 常被误引的论文与标题数字 | **实际被测模型代际真相** | 什么已经过时 vs 什么仍能跨代迁移 |
| :--- | :--- | :--- |
| *Self-Correction Bench* (`arXiv:2507.02778`)：**“高达 `64.5%` 同席自省盲区”** | `64.5%` 测自 **14 个非推理开源 SFT 模型**！**同一篇论文里**，经 RL 推理轨迹训练的 `R1-Distill` 模型**盲区率已骤降 `84.1%`**！ | **已折旧**：严禁断言 2026+ 满血推理模型仍有 `64.5%` 盲区。<br>**仍迁移**：防刷分与高危门控保留强制冷席；常规任务将**「同席反例自审 vs 另开冷席」列为头号实战对擂 `Duel-01`**！ |
| *METR 生产力 RCT* (`arXiv:2507.09089`)：**“用 AI 反而变慢 `+19%`”** | 2025 年初同步 IDE 结对（`Cursor Pro` + `Claude 3.5/3.7`），**并非** 2026 异步隔离子席架构。 | **已折旧**：绝不外推“2026 多代理也变慢 19%”。<br>**仍迁移**：人类 **`39` 百分点体感幻觉**（慢了 `19%` 却自以为快 `20%`）$\implies$ 靠客观 `flight_log` 说话，存量库动刀前先锁契约。 |
| *Lost in Multi-Turn* (`arXiv:2505.06120`, ICLR 2026) & *MAST* (`arXiv:2503.13657`) | `2024–2025.Q1` 代际模型及初代死板角色扮演框架（`ChatDev`/`MetaGPT`）。 | **已折旧**：`41%–86.7%` 旧框架高崩盘率。<br>**仍迁移**：即便 `o3-mini/R1` 早期走偏后也会锚定错假设（`UC-03` 两轮截肢重开），且冷席审码绝不喂冗长施工聊天史。 |

---

## `L0 — L1 — L2 — L3` 四层架构与反教条免疫

- **`L0` · 底层使命（人工锁死）**：**Make it EASY**（纯常识问答直接对话）· **Make it RIGHT**（模糊需求翻译为可证伪契约）· **Make it FAST**（**主窗净室铁律：哪怕再小的查目录、读改文件、跑命令、搜网页一律派子席执行**）。
- **`L1` · 技术现状赌注**：`L1-1` 零手写实现码与薄主窗；`L1-2` 公开只读 + 唯一维护者 + **取反非蠢话测试**（取反若成“故意写 Bug”式蠢话即属废话 Slop，拒收）；`L1-3` **文献代际折旧铁律** + 允许质疑与对擂机制。
- **`L2` · 可证伪战法库**：`L2-1` 通用战法速查（[`SKILL.md`](./SKILL.md) 控制在 `<= 75` 行）与 [详卷](./references/L2_1_universal_playbooks.md)；`L2-2` 垂类专卷（如[自动科研与严苛数据实证](./references/L2_2_domain_empirical_research.md)，平时零加载）。
- **`L3` · 观察池、对擂槽与墓碑库**：移动边界进 `Duel-01..03` 实测；成熟确定性守则编译进 Linter 后退居 [`archive/tombstones.md`](./archive/tombstones.md)。

---

## 一键安装

```bash
# Claude Code
git clone https://github.com/SatoriYoukai/deputy-commander.git ~/.claude/skills/deputy-commander

# OpenAI Codex CLI
git clone https://github.com/SatoriYoukai/deputy-commander.git ~/.codex/skills/deputy-commander

# Gemini CLI / Antigravity
git clone https://github.com/SatoriYoukai/deputy-commander.git ~/.gemini/config/skills/deputy-commander

# 或挂载到单个项目工作区
git clone https://github.com/SatoriYoukai/deputy-commander.git .agents/skills/deputy-commander
```

---

## 开源协议

基于 [MIT License](./LICENSE) 开源发布。
