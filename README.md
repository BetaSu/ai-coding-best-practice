# AI Coding Best Practice

本仓库存放 [AI Coding Best Practice](https://kasong.cc/) 课程的配套物料。

## [maintain-observability](skills/maintain-observability/SKILL.md)

从一条真实需求出发，查清谁做了什么、哪版代码通过了哪些测试、最终上线了什么，以及哪些环节还缺证据。

例如，CI 显示测试通过时，可以沿作业记录查到选中的任务、实际执行的用例和缓存复用情况，再从用例反查对应的提交与需求。

### 使用

将 [maintain-observability](skills/maintain-observability) 整个目录复制到目标项目的 `.agents/skills/` 下。在支持独立子任务的编码 Agent 中显式调用它，给出需求线索和允许读取的范围。

> 用 $maintain-observability 从 Issue #123 出发，核对验收条件、PR、CI 和部署记录。只读查询，回放在隔离环境中进行。

[单系统调查任务](skills/maintain-observability/references/investigate.md)还会引用外部 Skill `writing-for-agents` 及其配套的 `SKILL-MECHANICS.md`，需另行提供。

### 产出

- `.agents/skills/project-observability/SKILL.md` 和系统页，供后续按需求、用例或线上版本查证。
- `observability-audit-<需求标记>.md`，记录[系统与场景、查询实测、断点与警告](skills/maintain-observability/references/audit.md)。
