# 《工业区》（Промка）俄中翻译项目

本项目使用自建 Agent 执行俄语小说的自动化翻译任务。仓库收录了《Промка》的俄文原著、中文译本、阶段译稿，以及可移植的 Agent 指令、连续性记忆、项目专属 Skill 和定时任务示例。

## 文件结构

```text
.
├── AGENTS.md
├── README.md
├── automation/
│   ├── README.md
│   ├── memory/
│   ├── schedules/
│   └── skills/
├── documents/
│   ├── original/
│   │   └── Промка_俄文原著.pdf
│   ├── stages/
│   └── translation/
│       └── 工业区_中文译本.pdf
└── .gitignore
```

## 文档

- [俄文原著](documents/original/Промка_俄文原著.pdf)
- [中文译本](documents/translation/工业区_中文译本.pdf)
- [阶段译稿](documents/stages/)

## 自动化翻译 Agent

- [部署与使用说明](automation/README.md)
- [Agent 核心指令](AGENTS.md)
- [连续性记忆与术语](automation/memory/)
- [项目专属 Skill](automation/skills/)
- [每小时翻译任务示例](automation/schedules/hourly-translation.example.json)

## 项目状态

- [x] 归档俄文原著
- [x] 归档中文译本
- [x] 补充 Agent 核心指令
- [x] 补充 Skill 配置
- [x] 补充定时任务说明
- [x] 归档并去重阶段译稿

## 版权说明

本仓库不声明对原著享有著作权。使用或分发仓库中的内容时，请遵守适用法律及相关权利人的要求。
