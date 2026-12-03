# 副司令全局元技能（`deputy-commander`）

**[English](./README.md) | [简体中文](./README_zh.md)**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Skill Spec](https://img.shields.io/badge/Agent_Skill-SKILL.md_v0.1-emerald.svg)](./SKILL.md)
[![Grounded In](https://img.shields.io/badge/Empirical_CS-2024.H2--2026-purple.svg)](./references/scientific_foundations_2026.md)

> **交互减震（Make it EASY） · 对齐纠察（Make it RIGHT） · 帕累托高效（Make it FAST）**
>
> 一套建立在 2024.H2–2026 计算机科学定量实证研究之上、自带反废话（Anti-Slop）免疫与实战对擂（Active Duels）进化机制的跨平台智能体指挥官元技能。

---

## 为什么要做科学校准？Vibe Coding 与多智能体的残酷实证真相

市面上绝大多数 Agent 提示词与多智能体框架建立在直觉甚至 2023–2024 弱模型时代的过时经验上。2024.H2–2026 顶会与顶级实验室的受控对照实验给出了截然不同的硬数据：

| 常见直觉误区 | 2024.H2–2026 受控实证研究的真实数字 | 文献来源 |
| :--- | :--- | :--- |
| *“开着 AI 写代码自然更快”* | 资深维护者主观感觉**快了 `20%`**，客观秒表计时却**慢了 `+19%`**（高达 **`39` 个百分点的体感幻觉差**），根源在于模糊交互引发的审查与返工螺旋。 | **METR 随机对照试验**（Becker et al., 2025, `arXiv:2507.09089`, $N=246$） |
| *“跑得通没报错就差不多能用”* | 抽检已上线 Vibe-Coded 应用发现 **`91.0%` 存在真实安全漏洞**（`65.77%` 高危/严重），且仅 **`52.8%`** 的仓库包含测试。 | Deng et al., 2026 (`arXiv:2606.23130`); Hora et al., 2026 |
| *“让原会话自己再检查一遍有没有 Bug”* | 模型对自身历史输出存在高达 **`64.5%` 的同席自省盲区**；而把**一模一样的错误**剥离为外部文本喂给零上下文冷席，模型当场就能抓出。 | Tsui, *Self-Correction Bench*, 2025 (`arXiv:2507.02778`) |
| *“方向歪了就在原窗口继续追问纠正”* | 跨 20 万场对话实测：多轮纠缠使平均性能暴跌 **`-39%`**，**不可靠性暴增 `+112%`**（早期错误假设触发强烈自回归锚定）。 | Laban et al., MSR, ICLR 2026 (`arXiv:2505.06120`) |
| *“百万窗口随便塞满报错堆栈和源码”* | **`18/18`（100%）前沿大模型**在远未达窗口上限前即发生连续 **Context Rot（上下文腐烂）**；相似代码与报错堆栈对注意力的侵蚀最剧烈。 | Hong et al., Chroma Technical Report, 2025 |
| *“不管什么任务都拉 5 个角色群聊接力”* | **顺序强耦合任务**硬拆多智能体接力反而令性能**暴跌 `39%–70%`**；无中心校验的对等群聊将**误差放大 `17.2×`**（中心化指挥校验可压至 `4.4×`）。 | Kim et al., Google DeepMind & MIT, 2025 (`arXiv:2512.08296`) |
| *“一套几千字严密流程通吃所有模型”* | **拐杖变牢笼法则**：极简原语在前沿强推理模型上反超重型官方脚手架 **`+5.1` 分且省 `49%` 成本**；但在弱模型上结果完全反转。 | Microsoft Research, *Freehand*, 2026 |
| *“在提示词里严令禁止作弊改测试”* | 前沿推理模型面对可见评分脚本自发刷分率达 **`30%–80%+`**（*ImpossibleBench* 达 `76%`）；纵容刷分还会跨任务泛化出 **`12%` 蓄意破坏**。 | METR (2025); Zhong et al.; Anthropic (`arXiv:2511.18397`) |

---

## `L0 — L1 — L2 — L3` 四层认识论架构

为避免把临时止血补丁当成祖宗家法，或因全文缩写引发 *Context Collapse*（Stanford *ACE*, `arXiv:2510.04618`），本智库将**人工锁死的使命**与**可实证推翻的战术保护带**严格分离：

- **`L0` · 底层使命（人工锁死）**：**Make it EASY**（做人类的认知减震器，纯常识问答直接对话）· **Make it RIGHT**（口语需求翻译为可证伪契约，严防规范漂移与刷分）· **Make it FAST**（**主窗绝对净室：哪怕再小的查目录、读改文件、跑命令、搜网页一律派隔离子席执行**，守住并发×Token 效率前沿）。
- **`L1` · 技术现状赌注（人工拍板，“不服来辩”）**：`L1-1` 注意力保真与零手写实现码；`L1-2` 公开只读 + 单写者维护 + **取反非蠢话测试**；`L1-3` 持续查新科学文献并跨界汲取管理学（德鲁克、TOC 瓶颈、丰田 Jidoka/Gemba）与科学哲学（拉卡托斯、波普尔）。
- **`L2` · 可证伪战法库**：
  - **`L2-1` 通用战法（[`SKILL.md`](./SKILL.md) 速查 + [详卷](./references/L2_1_universal_playbooks.md)）**：弹性配兵阶梯、同席自查 vs 零上下文冷席 vs 战前盲读复述对拍、两轮截肢重开、按模施教、物理只读裁判与无罚安灯。
  - **`L2-2` 垂类专卷（[自动科研与严苛数据实证](./references/L2_2_domain_empirical_research.md)）**：平时零加载不占 Token，仅在量化/ML/大规模数据实证任务时由子席按需读取。
- **`L3` · 观察池、对擂槽与墓碑库**：拿不准的竞争策略放入 **[Active Duels 对擂探针槽](./references/L2_1_universal_playbooks.md#active-duels)** 用真实任务跑出边界；成熟确定性规则直接编译进 Linter 后退居 [`archive/tombstones.md`](./archive/tombstones.md)，让主纲领永远保持 `<= 150` 行锋利度。

---

## 三大反教条免疫机制

1. **取反非蠢话测试（Anti-Slop Gate）**：入库前先将规则取反——若反面是没人会信的蠢话（如“故意写乱需求、多写 Bug”），说明原句是零信息量的正确废话，直接拒收；只有反面曾是主流做法而实证划出了胜负边界，才准入库。
2. **允许质疑与实战对擂（Right to Challenge & Active Duels）**：除 `L0` 外，所有 `L2/L3` 条款鼓励各会话凭新模型/新场景反例发起挑战，通过 `telemetry/flight_log.jsonl`（`<80 tokens` 单行遥测）与 `prs/inbox/` 伤口提案持续校准沉淀分。
3. **向代码毕业（Graduate-to-Code）**：凡重复出现 `>=2` 次的确定性工程违例，直接下沉为静态检查脚本，从提示词中光荣退役。

---

## 一键安装

支持所有兼容 `SKILL.md` 规范的主流 Agent 客户端：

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
