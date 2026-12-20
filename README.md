<div align="center">

# 🎨 Car Poster Studio · 汽车海报模板工坊

**一句话，把一辆车变成 30 张不重样的成品级汽车海报。**

[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e.svg)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-car--poster--studio-6366f1.svg)](SKILL.md)
[![Style Cards](https://img.shields.io/badge/Style%20Cards-30%20%C3%97%20Zero%20Repeat-f97316.svg)](references/style-cards.md)
[![QC Rubric](https://img.shields.io/badge/QC-100%20Point%20Rubric-0ea5e9.svg)](references/qc-rubric.md)
[![Pass Rate](https://img.shields.io/badge/First--Run%20Pass%20Rate-100%25%20%C2%B7%2025S%2B5A-eab308.svg)](examples/qc-report.md)
[![Gap Filled](https://img.shields.io/badge/Open--Source%20Gap-Automotive%20Poster%20Skill-ec4899.svg)](#-我们填补了什么空白)

`AIGC` · `汽车海报` · `Agent Skill` · `Prompt Engineering` · `模板多样性` · `素材质检` · `Design Automation`

</div>

---

> **这不是又一个"文生图提示词合集"，而是一套把「汽车海报模板制作」工程化的开源 Agent Skill：**
> **30 张去重风格卡 × 车型准确性守则 × 100 分质检表**——让 AI 出的汽车海报**更多样、更准确、更可用**。

---

## ✨ 它是什么

**Car Poster Studio** 是一个开源的 **Agent Skill（智能体技能包）**。把它交给任何能读文件、能出图的 AI 助手，只要一句需求（或一张你觉得不好看的旧海报），它就会按固定流水线交付：

- 🎨 **多样性**：30 张去重风格卡，一轮最多 30 张**零重复**，自动覆盖 3:4 / 9:16 / 1:1 / 16:9 / 2:3 五种投放比例；
- 🎯 **准确性**：车型六要素描述法 + 禁画真实车标 + 生成后 8 项必查清单，堵住"车轮画歪、车标乱入、文字乱码"三大翻车点；
- ✅ **可用性**：100 分质检表逐张打分，≥80 分（S/A）才上架，B/C 自动返工补位，交付即成品。

---

## 🕳️ 我们填补了什么空白

> **先说结论：在 GitHub 上，「汽车海报」这个方向，长期只有两类东西——通用设计工具，和没人维护的玩具脚本。没有一个专门为「汽车营销海报模板生产」打造的开源 Agent Skill。Car Poster Studio 填的就是这个空白。**

| 现有开源方案（2026-12 GitHub 检索） | 它是什么 | 缺什么 |
|---|---|---|
| 通用海报 Skill（如 poster-generator-skill，约 57★，MIT） | 面向通用文字海报的 Agent Skill，32 种通用风格 | **不懂车**：没有车型准确性守则、没有汽车营销场景的用途配比、没有质检上架闭环 |
| 开源设计编辑器（如 Canvix 约 1038★、CanvasAnvil 约 1147★） | 开源版 Canva / AI 画布，拖拽做图、模板库 | 是**设计工具**不是**技能**：不会替你选风格、写提示词、批量产出、逐张质检，更谈不上车型准确性 |
| 汽车海报生成器（GitHub 仅个位数星，多为 0–1★，无协议 / 已停更） | 个人练手小脚本，如"某品牌海报生成器" | 无协议不能商用、**早已停更**、风格单一、无质检、无文档 |
| 裸用文生图模型直接出图 | 一行提示词出一张图 | 风格千篇一律、中文乱码、车型走样、**出来不能用**，更无法批量稳定交付 |
| **✅ Car Poster Studio（本仓库）** | **首个聚焦汽车营销海报的开源 Agent Skill** | **30 风格卡 × 车型准确性守则 × 100 分质检表，一句话交付 10–30 张可直接上架的汽车海报模板** |

**一句话记住这个空白：**
> **「汽车海报 + Agent Skill + 模板多样性 + 质检上架」四件事的交集，此前在 GitHub 上是空的；本仓库把这个交集做成了一个可复用、可验证、可扩展的开源标准件。**

---

## 🧠 核心架构 · 五步交付流水线

```mermaid
flowchart LR
    A["📥 输入<br/>车型简报 / 旧海报<br/>(旧海报先做 5 维诊断)"] --> B["📋 Step 0<br/>需求单 brief.md<br/>缺省项自动补齐"]
    B --> C["🃏 Step 1 · 选卡<br/>30 张风格卡去重抽卡<br/>六类用途配比"]
    C --> D["✍️ Step 2 · 写词<br/>每张一条结构化提示词<br/>文案编号·逐字照抄·限字数"]
    D --> E["🖼️ Step 3 · 出图<br/>分批生成<br/>命名：序号-风格-比例"]
    E --> F{"🛡️ Step 4 · 质检<br/>100 分六维评分"}
    F -->|"S ≥90 / A 80-89"| G["🚀 上架"]
    F -->|"B 70-79 / C <70<br/>写驳回原因 · 改词重生"| E
    G --> H["📦 Step 5 · 交付<br/>brief · prompts · qc-report · index · posters"]
```

### 三道质量闸门（护城河）

| 闸门 | 文件 | 负责什么 | 关键设计 |
|---|---|---|---|
| 🃏 闸门一：多样性 | [`references/style-cards.md`](references/style-cards.md) | 风格不撞脸 | 30 张去重风格卡，每张含 **版式骨架 / 构图视角 / 配色 / 字体气质 / 招牌元素 / 用途组 / 推荐比例** 7 个参数；按"品牌 8 · 促销 6 · 节日 5 · 参数 4 · 生活方式 4 · 创意 3"配比抽卡 |
| 🎯 闸门二：准确性 | [`references/car-accuracy.md`](references/car-accuracy.md) | 车型/主体不走样 | 车型六要素（车身类型/颜色漆面/视角/轮毂/灯组/环境）+ 禁画真实车标 + 上屏文字 ≤4 组 + 生成后 8 项必查清单 |
| ✅ 闸门三：可用性 | [`references/qc-rubric.md`](references/qc-rubric.md) | 出来的图能直接用 | 100 分六维：车型 30 · 文字 20 · 画质 20 · 版式 15 · 创新 10 · 合规 5；一票否决项；S/A 上架、B/C 返工、返工不过换卡补位 |

---

## 🃏 30 张风格卡一览

| # | 风格 | 用途组 | # | 风格 | 用途组 | # | 风格 | 用途组 |
|---|---|---|---|---|---|---|---|---|
| 01 | 瑞士排印 | 品牌形象 | 11 | 卖点便当盒 | 参数卖点 | 21 | 新春红运 | 节日热点 |
| 02 | 杂志封面 | 品牌形象 | 12 | 毛玻璃 App 卡片 | 促销转化 | 22 | 露营生活方式 | 生活方式 |
| 03 | 院线大片 | 品牌形象 | 13 | 扁平插画 | 生活方式 | 23 | 城市夜景光绘 | 品牌形象 |
| 04 | 赛博霓虹 | 品牌形象 | 14 | 3D 粘土微缩 | 生活方式 | 24 | 公路大片 | 生活方式 |
| 05 | 国潮水墨 | 节日热点 | 15 | 低多边形折纸 | 创意实验 | 25 | 雪地极寒 | 生活方式 |
| 06 | 包豪斯几何 | 创意实验 | 16 | 像素街机 | 创意实验 | 26 | 赛道速度 | 参数卖点 |
| 07 | 波普漫画 | 促销转化 | 17 | 蒸汽波 | 创意实验 | 27 | 水彩手绘 | 生活方式 |
| 08 | 港风画报 | 创意实验 | 18 | 酸性荧光 | 创意实验 | 28 | 静奢大片 | 品牌形象 |
| 09 | 头版新闻 | 品牌形象 | 19 | 孟菲斯派对 | 促销转化 | 29 | 极光未来 | 品牌形象 |
| 10 | 工程蓝图 | 参数卖点 | 20 | 电商大促 | 促销转化 | 30 | 撕纸拼贴 Zine | 创意实验 |

> 从国潮水墨到赛博霓虹、从电商大促到静奢大片、从水彩手账到酸性荧光——**同一辆车，30 种完全不同的打开方式**。每张卡的完整参数见 [`references/style-cards.md`](references/style-cards.md)。

---

## 📊 实测数据（可复现）

| 指标 | 首轮《星梭 S7》30 张 | 复测《星岳 Y9》4 张（v1.1 规则） |
|---|---|---|
| 生成张数 | 30 张（30 张风格卡零重复） | 4 张（4 张风格卡零重复） |
| 上架率 | **100%**（S 级 25 张 · A 级 5 张） | **100%**（S 级 4 张） |
| 返工 / 驳回 | 0 / 0 | 0 / 0 |
| 比例覆盖 | 3:4 ×14 ｜ 9:16 ×5 ｜ 1:1 ×6 ｜ 16:9 ×4 ｜ 2:3 ×1 | 9:16 ｜ 1:1 ｜ 16:9 ｜ 3:4 |
| 多余文字 / 乱码 | 5 张出现（模型自加霓虹招牌/促销小字） | **0 张** |

**发现问题 → 沉淀规则 → 复测通过：** 首轮暴露的 4 个问题（模型爱自加小字、卡通风格车容易画写实、英文路牌易乱码、次要文案被改写）全部固化为 v1.1 提示词规则；复测 4 张零多余文字。完整记录见 [`examples/qc-report.md`](examples/qc-report.md) 与 [`output/xingyue-y9-4/qc-report.md`](output/xingyue-y9-4/qc-report.md)。

> 说明：示例项目成品图（PNG）为控制仓库体积已从本地清理、不随仓库提供；30 条提示词全部存档在 [`examples/prompts.md`](examples/prompts.md) 与 [`output/xingyue-y9-4/prompts.md`](output/xingyue-y9-4/prompts.md)，可一键复现。

---

## 🎯 岗位能力映射（简历 / 作品集可直接引用）

如果你正在准备 **AIGC 产品运营 / 内容运营 / 素材运营** 类岗位，本仓库就是一份带交付物的作品集：

| 招聘要求原文（摘自 AIGC 产品运营实习 JD） | 本仓库对应交付 |
|---|---|
| 参与**海报/模板制作**，提升**模板多样性与可用性** | 30 张去重风格卡 + 实测 30 张零重复交付 + 100 分质检上架闭环 |
| 管理用户上传的模板与素材（**质检、上下架、优质内容筛选**） | 100 分六维质检表 + S/A 上架 · B/C 返工 · 一票否决 + 返工补位机制 |
| 维护素材库（**车型/主体准确性、画质、创新性**等） | 车型准确性守则 + 质检维度直接对应：车型 30 / 画质 20 / 创新 10 |
| 必要时输出简单交互说明、线框或界面文案 | 「旧海报改造」5 维诊断模板 + 文案硬规则（主标 ≤6 字、每张 ≤4 组文字） |
| 收集、澄清并结构化整理用户反馈与使用问题 | 首轮质检发现问题 → 归因 → 沉淀 v1.1 规则 → 复测对比的完整迭代记录 |

**一句话版本（可直接写进简历）：**
> **Car Poster Studio · 汽车海报模板工坊**（开源 Agent Skill，MIT）：设计 30 张去重风格卡与 100 分质检体系，覆盖 5 种投放比例；实测单轮 30 张汽车海报模板 100% 通过质检上架（25 张 S 级），把"一句话 → 30 张可用模板"的交付流程标准化。

---

## 🚀 快速开始

### 方式一：装进支持 Agent Skills 的客户端（推荐）

```bash
# Claude Code
git clone https://github.com/mjie159357-svg/car-poster-studio.git ~/.claude/skills/car-poster-studio

# Codex / 通用 .agents 目录
git clone https://github.com/mjie159357-svg/car-poster-studio.git ~/.agents/skills/car-poster-studio
```

装好后直接用自然语言触发：

> "用 car-poster-studio 给星岳 Y9 出一套 30 张预售海报"
> "这张海报不好看，用 car-poster-studio 帮我重做 20 张"
> "只要国潮和赛博这两种风格，各出一张 9:16 的"

### 方式二：不安装直接用

把整个文件夹（至少 `SKILL.md` + `references/`）交给任意"能读文件 + 能生成图片"的 AI 助手（豆包、Claude、ChatGPT、Cursor 等），说一句：

> "按这份 SKILL.md 的流程，给某某车型出 30 张汽车海报。"

### 方式三：当模板手动用

在 [`references/style-cards.md`](references/style-cards.md) 里挑一张卡，照着 [`examples/prompts.md`](examples/prompts.md) 的提示词骨架改文案即可。

---

## 📂 目录结构

```
car-poster-studio/
├── SKILL.md                    # 技能主说明书（智能体照着执行的工作流）
├── README.md                   # 项目介绍（你正在看的）
├── LICENSE                     # MIT
├── references/
│   ├── style-cards.md          # 🃏 30 张风格卡（多样性来源）
│   ├── car-accuracy.md         # 🎯 车型准确性守则（防画歪）
│   ├── qc-rubric.md            # ✅ 100 分质检评分表（可用性把关）
│   └── output-spec.md          # 输出目录与命名规范
├── templates/
│   └── brief-template.md       # 需求单模板 + 旧海报 5 维诊断模板
├── examples/                   # 示例项目《星梭 S7》30 张的文档存档
│   ├── brief-demo.md · prompts.md · qc-report.md · index.md
└── output/xingyue-y9-4/        # 复测项目《星岳 Y9》4 张的文档存档（v1.1 规则）
    ├── brief.md · prompts.md · qc-report.md · index.md
```

---

## 🗺️ 路线图

- [x] **v1.0** · 30 张风格卡 + 车型准确性守则 + 100 分质检表 + 示例项目实测（30/30 上架）
- [x] **v1.1** · 质检发现固化为提示词默认约束（文字编号 · 逐字照抄 · 禁止额外文字 · 背景不写字），复测 4/4 S 级
- [ ] **v1.2** · 风格卡扩充至 50 张 + 英文版风格卡（海外投放）
- [ ] **v1.3** · 配套「素材库表格模板」（风格 / 比例 / 评分 / 等级 / 上架状态 / 驳回原因）
- [ ] **v1.4** · 「旧海报改造」前后对比示例 + 参考图图生图模板

---

## 🔑 关键词 · Keywords

`AIGC` `汽车海报` `海报模板` `汽车营销海报` `模板多样性` `素材质检` `Agent Skill` `智能体技能` `Prompt Engineering` `Car Poster` `Automotive Poster` `Poster Template` `Poster Generator` `Template Diversity` `Quality Control` `Seedream` `GPT-Image` `即梦` `文生图` `Marketing Design`

---

## ⚖️ 声明与协议

- 示例中的「星梭 S7」「星岳 Y9」均为**虚构车型**，仅用于演示流程与展示风格卡效果，不对应任何真实品牌与在售车型；海报中不包含任何真实汽车品牌标识。
- 本项目采用 [MIT License](LICENSE)，可自由使用、修改、二次分发（请保留版权声明）。