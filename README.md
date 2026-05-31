# 个案分析作业助手（Case Analysis Assistant）

专为**心理学专业本科生**设计的 Claude Code Skill，帮助撰写心理咨询个案分析作业。

## 适用场景

- 心理学本科生完成「心理咨询个案分析」课程作业
- 需要从来访者信息中系统化地生成：历史信息、功能分析、个案概念化、咨询目标与干预计划
- 对功能分析和个案概念化的区分感到困惑，需要专业指导
- 需要基于特定理论框架（CBT / 精神动力学 / 家庭系统 / 人本主义）撰写深层概念化

## 功能概述

本 skill 提供四个模块的结构化分析支持：

| 模块 | 内容 | 核心问题 |
|------|------|----------|
| **历史信息** | 专业的个案背景整理 | 来访者是谁？发生了什么？ |
| **功能分析** | 问题的发生和维持机制 | 问题**如何**运作并持续？ |
| **个案概念化** | 理论驱动的深层原因分析 | **为什么**这个人会出现这个问题？ |
| **咨询目标与计划** | 基于概念化的干预方案 | 如何帮助来访者改变？ |

其中，功能分析与个案概念化的区分是本 skill 的一个重点——这通常是学生最容易混淆的地方。

## 安装方法

1. 将本仓库克隆到 Claude Code 的 skills 目录：

```bash
git clone https://github.com/tiandi02/case-analysis-assistant.git \
  "D:\Claude code\.claude\skills\case-analysis-assistant"
```

2. 重启 Claude Code 会话，skill 将被自动发现。

3. 在对话中提到「个案分析」「功能分析」「个案概念化」「咨询计划」等词即可触发。

## 使用示例

**触发 skill 后，上传案例信息即可：**

> 小A，男，23岁，大学生，长期感到孤独、自我怀疑，认为自己在社交中"不被喜欢"，学业压力大，常感到人生无意义。

skill 将生成包含四个模块的完整个案分析，每部分达到心理学本科专业写作水平，包括适当的理论术语和规范的学术表达。

如果案例信息不完整，skill 会主动询问缺失的关键信息，而非臆测填充。没有信息的模块会被自动跳过——不会出现空标题或"信息缺失"占位符。

## 文件结构

```
case-analysis-assistant/
├── SKILL.md                        # 主体 skill 文件（工作流 + 四模块指引）
├── README.md                       # 本文件
├── LICENSE                         # MIT 许可证
└── references/
    ├── frameworks.md               # 理论框架深度参考（CBT/动力学/家庭系统/人本 + IEB整合模型）
    ├── functional-analysis.md      # 功能分析方法指南（ABC/SORC/系统循环图/认知行为链）
    └── intervention-plans.md       # 循证干预方案模板（抑郁/焦虑/创伤/关系问题）
```

## 学术诚信声明

本 skill 是**写作辅助工具**，帮助你组织和表达专业知识。最终的作业应由你理解、消化后以自己的方式提交。不要把 AI 生成的内容直接作为自己的作业提交——这既是学术不端，也让你失去了真正的学习机会。

## 核心参考

skill 的理论内容参考了以下权威来源：

- Beck, J. S. (2021). *Cognitive Behavior Therapy: Basics and Beyond* (3rd ed.). Guilford Press.
- Eells, T. D. (2015). *Psychotherapy Case Formulation*. APA.
- Eells, T. D. (Ed.) (2022). *Handbook of Psychotherapy Case Formulation* (3rd ed.). Guilford Press.
- Lemma, A. (2015). *Introduction to the Practice of Psychoanalytic Psychotherapy* (2nd ed.). Wiley.
- Persons, J. B. (1989). *Cognitive Therapy in Practice: A Case Formulation Approach*. Norton.
- Cabaniss, D. L. et al. (2013). *Psychodynamic Formulation*. Wiley.
- 陈飞虎, 赵广平. (2021). 个案概念化：发展、困境及整合模型. *心理咨询理论与实践*.
- 胡艳萍, 崔丽霞. (2010). 案例概念化在临床上的应用. *心理科学进展*.

## 许可证

MIT License — 详见 [LICENSE](LICENSE)
