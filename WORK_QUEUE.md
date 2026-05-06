# WORK_QUEUE — 工作增强任务

> **收录原则**:只收录可以沉淀成「方法论 / 模板 / 方案 / Demo」的工作任务。
> 普通杂活(回答群里问题、临时取数、走流程)不进队列,不占注意力。
>
> **判断标准**:做完后能在 `assets/` 里留下一份可复用的产出。如果不能,就不收。

---

## 准入清单(Entry Criteria)

任务进入 WORK_QUEUE 必须同时满足:
- [ ] 完成后能产出一份可被复用的 asset(模板/方案/方法论/代码)
- [ ] 这份 asset 离开当前任务依然有价值
- [ ] 我是主导方,不只是配合方

---

## 进行中(WIP, 上限 3 个)

### W-001 ModelAnalyticsCollector (v1)
- 状态: 进行中,Day1 完成 v1 收敛 + Reader 拆分,cli/store/测试明日继续
- 今日衍生: 拆出 llm_call_analytics_reader.py(救援自 IDE 历史)
- 目标产出: 
  - 代码:能定时跑、写库、出指标的 v1 完整版
  - asset 1:assets/templates/llm-analytics-collector-template.md
  - asset 2:assets/methodology/agentic-tool-deletion-checklist.md(今日救援衍生)
- 下一步(明天): cli.py 子命令 + workflow_task_store K/V + 测试 + 跑通最小用例
- 截止: 2026-W19

### W-002 HaiBo frp 改造
- **状态**: 阻塞中(cloudflared 延迟超过 WPS 1s 校验)
- **目标产出**: 国内服务器 + frp/具名隧道方案,延迟 < 800ms
- **沉淀型 asset**: 「跨境 AI 应用低延迟接入方案」→ `assets/solutions/`
- **下一步**: 选定国内 ECS,部署 frps
- **截止**: 2026-W20

### W-003 瀚海 RAG / 知识库 / 文档智能能力梳理
- **状态**: 未启动
- **目标产出**: 能力地图 + 差距分析 + Roadmap 建议
- **沉淀型 asset**: 「企业 AI 平台 RAG 能力评估框架」→ `assets/methodology/`
- **下一步**: 列现有组件清单
- **截止**: 2026-W21

---

## 待启动(Backlog)

### W-004 西山居 AI 场景承接
- **沉淀型 asset**: 「游戏行业 AI 场景接入方法论」→ `assets/methodology/`
- **优先级**: P1
- **预计启动**: W-002 解除阻塞后


### W-005 ModelAnalyticsCollector v2 扩展(NEW, Backlog)
- **状态**: 计划已列(docs/llm_call_analytics_v2_plan.md 5 条)
- **不进 WIP**:WIP 上限 3,先把 v1 收口
- **晋级条件**: v1 上线运行 ≥ 1 周,且至少 2 条扩展真的有业务诉求

---

## 已完成(归档,只留链接)

| ID | 任务 | 完成日期 | Asset 链接 |
|----|------|----------|-----------|
| —  | —    | —        | —          |

---

## 不收录清单(明确拒绝)

- ❌ 临时取数 / 答疑 / 接口对接(让团队成员处理)
- ❌ 一次性的会议纪要整理
- ❌ 没有方法论价值的 bug 修复
