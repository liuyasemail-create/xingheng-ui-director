# XingHeng UI Director

星珩设计总监 — AI 编码代理的设计流程调度器。

## 这是什么

一个 Claude Code / Codex Skill，在 AI 开始写 UI 代码之前，自动引导它按正确的顺序读取设计知识库，选对行业模板，避开 AI 生成代码的常见陷阱。

**它不包含设计知识** — 它只包含流程。知识在 `knowledge-base/` 中。

## 适用场景

- 开发网站、后台、仪表盘、落地页
- 电商 / SaaS / CRM / ERP / AI 工具 等界面开发
- 新增页面、组件、布局
- 改版重设计

## 安装

```bash
# 克隆到 Claude Code skills 目录
git clone <repo-url> ~/.claude/skills/xingheng-ui-director
```

Codex / OpenClaw / Cursor 等工具可直接引用 `SKILL.md` 作为系统提示词。

## 工作流程

```
Phase 0: 项目类型判定   → 匹配行业
Phase 1: 读取行业模板   → 页面清单 + 导航方案
Phase 2: 读取设计 Token  → colors / typography / spacing
Phase 3: 选择页面模板   → 结构图 + 布局原理
Phase 4: 按需读组件规范  → 关键约束清单
Phase 5: 反 AI 味检查   → 5 维度审查
Phase 6: 参考产品对标   → 借鉴 + 避开
Phase 7: 生成开发指令   → 结构化输出
Phase 8: 设计审计       → 100 分评分卡
```

## 目录结构

```
xingheng-ui-director/
├── SKILL.md              ← 流程调度器（你在这里开始）
├── README.md
└── knowledge-base/       ← 设计知识库
    ├── design-system/     (11 文件: colors, typography, spacing, buttons...)
    ├── anti-ai-ui/        (5 文件: 反 AI 布局/配色/动画/组件/仪表盘味)
    ├── industry/          (8 文件: SaaS, CRM, ERP, 电商, AI工具...)
    ├── page-library/      (9 文件: 首页, 仪表盘, 登录, 表单...)
    ├── research/          (12 文件: Linear, Stripe, Notion, Apple, DJI...)
    └── design-audit/      (1 文件: 100 分审计评分卡)
```

## 许可

内部使用。星珩技术团队保留所有权利。
