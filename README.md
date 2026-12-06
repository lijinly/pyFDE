# pyFDE

[![Markdown 链接检查](https://github.com/lijinly/pyFDE/actions/workflows/link-check.yml/badge.svg)](https://github.com/lijinly/pyFDE/actions/workflows/link-check.yml)
[![文档结构检查](https://github.com/lijinly/pyFDE/actions/workflows/structure-check.yml/badge.svg)](https://github.com/lijinly/pyFDE/actions/workflows/structure-check.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

AI 企业赋能研究与技术方案沉淀。

本仓库是围绕「AI 如何在企业中真正落地」这一主题的系列研究文档，从方法论、案例、技术架构到业态变革的完整链条。

## 文档索引

### 1. 落地方法论与案例

| 文档 | 内容 |
|------|------|
| [AI企业赋能落地手册](outputs/ai-enterprise/AI企业赋能落地手册.md) | 方法论 + 案例库 + 工具链 + 落地执行包 |
| [速查卡](outputs/ai-enterprise/速查卡.md) | 手册的一页版，可直接打印开会用 |

### 2. 技术架构

| 文档 | 内容 |
|------|------|
| [AI_Agent研发技术架构](outputs/ai-enterprise/AI_Agent研发技术架构.md) | 六层架构、执行链路、认知工程、工具协议、安全沙箱、单/多 Agent 选型 |
| [Agent工程速查表](outputs/ai-enterprise/Agent工程速查表.md) | 开发时对照用，含五条铁律与上线 10 项检查 |

### 3. 交互入口

| 文档 | 内容 |
|------|------|
| [IM平台接入Agent技术方案](outputs/ai-enterprise/IM平台接入Agent技术方案.md) | 钉钉 / 企业微信 / 飞书作为交互入口的完整方案 |
| [IM接入速查表](outputs/ai-enterprise/IM接入速查表.md) | 三平台对照、排障速查、上线 12 项检查 |

### 4. 业态变革

| 文档 | 内容 |
|------|------|
| [AI业态变革总结与展望](outputs/ai-enterprise/AI业态变革总结与展望.md) | 改造旧业态 vs 创造新业态的分界框架、商业模式重构、组织位移 |
| [AI业态变革速查](outputs/ai-enterprise/AI业态变革速查.md) | 一页版，含六个关键数字与三方行动要点 |

## 阅读顺序建议

```
第 1 层（认知）  AI业态变革总结与展望    ← 先看趋势与分界
第 2 层（方法）  AI企业赋能落地手册      ← 怎么落地
第 3 层（技术）  AI_Agent研发技术架构    ← 怎么建
第 4 层（接入）  IM平台接入Agent技术方案 ← 怎么让用户用上
```

## 核心结论速览

**落地公式**
```
AI 落地 = 高频标准化场景 × 具名负责人 × 可审计指标 × 流程真正改掉
```

**技术铁律（五条）**
```
1. 确定性逻辑留在工具内部 —「算对」交给代码，「决定做什么」才给模型
2. 重试和回退挂在状态图的边上，不是 Prompt 的祈使句里
3. schema 在框架层强制校验，不依赖模型自觉
4. 写操作默认幂等键 + Agent 侧已执行动作去重
5. 只给 Agent 它需要的工具 — 额外工具会让它在失败后有更多选择去探索
```

**业态分界判据**
```
结果能否被自动验收 · 错误能否归因 · 责任能否承接
```

## 六个关键数字

| 数字 | 含义 | 来源 |
|------|------|------|
| **95%** | 企业级生成式 AI 项目无可衡量损益影响 | MIT NANDA 2026 |
| **88%** | 组织报告 AI 增加了收入 | NVIDIA 2026 |
| **12×** | 有治理工具的组织多推动 12× 项目进生产 | Databricks 2026 |
| **89%** | 企业 Agent 在 50 轮后出现遗忘/指令退化 | Gartner 2026-07 |
| **150×** | 智能体单任务成本是基础聊天机器人的倍数 | Gartner |
| **36.3%** | 美国新注册公司中单人创始人占比（2019 年 23.7%） | Carta |

## 关于数据来源

所有文档均在附录中标注数据来源与可信度等级：

- ★★★★★ 权威研究机构（MIT、Gartner、麦肯锡、Anthropic、Carta、NVIDIA、Databricks）
- ★★★★ 行业调研与第三方整理文章
- ★★★ 厂商自报或小样本实测

同时明确标注了**保留意见**（如样本偏差、口径不统一、案例选择偏差等）。

## 目录结构

```
pyFDE/
├── README.md
├── LICENSE
├── .gitignore
├── .github/
│   ├── mlc-config.json              # 链接检查配置
│   └── workflows/
│       ├── link-check.yml           # Markdown 链接检查
│       └── structure-check.yml      # 文档结构与完整性检查
└── outputs/
    └── ai-enterprise/          # 研究文档
        ├── AI企业赋能落地手册.md
        ├── 速查卡.md
        ├── AI_Agent研发技术架构.md
        ├── Agent工程速查表.md
        ├── IM平台接入Agent技术方案.md
        ├── IM接入速查表.md
        ├── AI业态变革总结与展望.md
        └── AI业态变革速查.md
```

## 自动化检查

| 工作流 | 触发时机 | 检查内容 |
|--------|---------|---------|
| **link-check** | push / PR / 每周一 02:00 UTC / 手动 | 内部相对路径链接是否存在、外部链接是否失效 |
| **structure-check** | push / PR / 手动 | README 索引完整性、孤立文档、UTF-8 编码、一级标题、非空 |

两个工作流都只读仓库内容（`contents: read`），不修改任何文件。

## 许可

本仓库采用 [MIT License](LICENSE)。

需要注意的是：文档中引用的第三方研究数据、案例与报告，版权归原作者与出版方所有，MIT 许可不覆盖这些引用内容。

本文档内容仅供研究参考，不构成投资建议。
