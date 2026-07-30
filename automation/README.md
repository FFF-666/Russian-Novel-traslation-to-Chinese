# 俄语小说自动翻译 Agent

本目录整理自 `russian_novel_agent_export.zip`，用于保存《Промка》俄中翻译 Agent 的可移植配置和连续性资料。

## 包含内容

- `../AGENTS.md`：角色、翻译流程、输出要求、连续性维护和安全约束。
- `memory/`：历史进度、译名表、文风约定、完成范围和续作锚点。
- `skills/literary-translation-qa/`：文学译文准确性与中文表达质量检查。
- `skills/novel-translation-continuity/`：长篇分段续译的一致性维护。
- `schedules/hourly-translation.example.json`：每小时继续翻译的任务示例。
- `../documents/stages/`：去重后的 18 份阶段译稿和 1 份恢复稿。

## 快速使用

1. 以仓库根目录作为 Agent 工作目录。
2. 仓库根目录的 `AGENTS.md` 会作为项目级 Agent 指令。
3. 确认源文件位于 `documents/original/Промка_俄文原著.pdf`。
4. 在每轮翻译前读取 `automation/memory/`。
5. 续译时优先使用 `novel-translation-continuity`，完成草稿后使用 `literary-translation-qa`。
6. 将阶段译稿保存到 `documents/stages/`，最终译文保存到 `documents/translation/`。

## 定时任务

`schedules/hourly-translation.example.json` 仅保存频率、时区和提示词，不包含原导出环境的内部任务 ID。它不会因克隆仓库而自动启用；请在目标自动化平台中重新创建任务。

## 导入说明

- 原压缩包 SHA-256：`cd2ae6cdaf23c66bbf3789f268fce21821fb2bccfe6d5eb307ea041faad237c7`
- 导出时间：2026-06-24 14:43 AEST
- 整理时间：2026-07-31 AEST
- 未纳入仓库：Codex 系统 Skill、副本化的通用文档/PDF/幻灯片/表格 Skill、重复 DOCX、重复原著 PDF。
- 敏感信息扫描：未发现 API Key、Token、密码或私钥。

## 注意

历史进度记录来自原自动化运行环境。仓库中的路径已调整为相对路径，但实际运行前仍应确认平台支持的文件访问、持久化和调度方式。
