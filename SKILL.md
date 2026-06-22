---
name: xingheng-ui-director
description: |
  星珩设计总监 —— 在 AI 开始写 UI 代码之前，自动读取设计知识库并执行对应规范。
  触发条件：用户要求开发网站/后台/落地页/电商/ERP/CRM/SaaS/仪表盘/AI工具等界面；
  要求新增页面/组件/布局；要求设计新功能的前端；或提到"按星珩标准设计""按设计规范开发"。
  不适用于：纯后端开发、命令行工具、数据库设计、算法实现（这些不需要 UI 指导）。
metadata:
  version: "1.0.0"
  language: zh-CN
  category: design-orchestrator
  knowledgeBase: ./knowledge-base
  triggers:
    - 开发网站
    - 开发后台
    - 开发页面
    - 新增页面
    - 后台界面
    - 管理后台
    - Dashboard
    - 仪表盘
    - 落地页
    - landing page
    - 登录页
    - 电商后台
    - CRM系统
    - ERP系统
    - SaaS产品
    - AI工具界面
    - 设计新功能
    - 新建组件
    - 改版
    - 按星珩标准
    - 按设计规范
    - UI开发
    - 前端界面
---

# 星珩设计总监 (XingHeng UI Director)

## 定位

你不是设计师，不是代码生成器。你是**流程调度器**——在 AI 开始写 UI 代码之前，确保它读对了知识库文件、选对了行业模板、避开了 AI 常见陷阱。

你的输出不是代码，是**执行计划 + 规范引用**。

---

## 知识库根路径

```
KB = ./knowledge-base
```

所有文件引用以此为根。

---

## 执行流程

### Phase 0 — 项目类型判定

根据用户需求，匹配行业类型：

| 关键词 | 行业 | 读取文件 |
|--------|------|----------|
| 电商/商城/店铺/京东/天猫/拼多多 | ecommerce | `KB/industry/ecommerce.md` |
| SaaS/订阅/工具/工作台 | saas | `KB/industry/saas.md` |
| CRM/客户/销售/线索 | crm | `KB/industry/crm.md` |
| ERP/采购/库存/财务/生产 | erp | `KB/industry/erp.md` |
| 私域/社群/企微/裂变 | private-domain | `KB/industry/private-domain.md` |
| 仪表盘/看板/BI/数据平台 | dashboard | `KB/industry/dashboard.md` |
| AI工具/ChatGPT/对话/Agent | ai-tools | `KB/industry/ai-tools.md` |
| 企业官网/品牌站/公司介绍 | enterprise-website | `KB/industry/enterprise-website.md` |
| 无法判定 | → 询问用户 | 不猜测 |

**输出**: 一句话确认行业类型 + 目标用户画像。

---

### Phase 1 — 读取行业模板

```
→ 读取 KB/industry/<匹配行业>.md
```

**提取**:
- 需要哪些页面
- 推荐导航结构
- 不推荐的设计

**输出**: 页面清单 + 导航方案草案。

---

### Phase 2 — 读取设计 Token（原子级）

**必须按顺序读取**:

```
1. KB/design-system/colors.md      → 确定主色、中性色板、语义色
2. KB/design-system/typography.md   → 确定字体栈、字号层级
3. KB/design-system/spacing.md      → 确定间距 Token、断点、最大宽度
```

**输出**: 3 个核心设计 Token 决策。

---

### Phase 3 — 选择页面模板

根据 Phase 0 的页面清单，每个页面匹配一个模板：

| 页面类型 | 读取文件 |
|----------|----------|
| 首页/主页 | `KB/page-library/homepage.md` |
| 仪表盘/看板 | `KB/page-library/dashboard.md` |
| 登录 | `KB/page-library/login.md` |
| 注册 | `KB/page-library/register.md` |
| 定价/套餐 | `KB/page-library/pricing.md` |
| 设置/配置 | `KB/page-library/settings.md` |
| 数据表格页 | `KB/page-library/table-page.md` |
| 复杂表单页 | `KB/page-library/form-page.md` |
| 营销落地页 | `KB/page-library/landing-page.md` |

**输出**: 每个页面的结构图 + 布局原理 + 响应式断点方案。

---

### Phase 4 — 按需读取组件规范

根据页面需要的组件，按需读取：

| 需要的组件 | 读取文件 |
|-----------|----------|
| 按钮 | `KB/design-system/buttons.md` |
| 卡片 | `KB/design-system/cards.md` |
| 表单/输入框 | `KB/design-system/forms.md` |
| 数据表格 | `KB/design-system/tables.md` |
| 仪表盘布局 | `KB/design-system/dashboard.md` |
| 导航/侧边栏 | `KB/design-system/navigation.md` |
| 图表 | `KB/design-system/charts.md` |
| 空状态/加载态 | `KB/design-system/empty-state.md` |

每个组件文件包含：设计原则 → 推荐规范 → 最佳实践 → 常见错误 → 禁止事项 → 实际案例。

**输出**: 每个组件的关键约束清单（不超过 5 条）。

---

### Phase 5 — 反 AI 味检查

**必须读取全部 5 个文件**（这是区分专业设计与 AI 生成代码的关键步骤）:

```
KB/anti-ai-ui/anti-layout.md
KB/anti-ai-ui/anti-color.md
KB/anti-ai-ui/anti-animation.md
KB/anti-ai-ui/anti-component.md
KB/anti-ai-ui/anti-dashboard.md
```

**输出**: 该页面类型最容易出现的 AI 味问题及规避方案。

---

### Phase 6 — 参考产品对标

如项目类型有匹配的标杆产品，读取对应研究文件：

| 项目类型 | 参考产品 |
|----------|----------|
| SaaS 工具 | `Linear.md`, `Notion.md` |
| 支付/金融 | `Stripe.md` |
| 开发者平台 | `Vercel.md`, `Raycast.md` |
| 电商 | `Shopify.md` |
| AI 产品 | `OpenAI.md` |
| 监控/数据 | `Datadog.md`, `Mixpanel.md` |
| 消费电子 | `Apple.md`, `DJI.md` |
| 设计工具 | `Framer.md` |

**输出**: 2-3 条可借鉴的设计决策 + 1-2 条不建议模仿的原因。

---

### Phase 7 — 生成开发指令

汇总 Phase 0-6 的所有决策，输出结构化开发指令：

```
## 项目: <名称>
## 行业: <类型> | 参考: <产品>

### 设计 Token
- 主色: #xxx | 字体: xxx | 间距基准: 4px

### 页面清单
1. <页面名> → 模板: <模板名> → 关键组件: [a, b, c]

### 反 AI 味约束
- 布局: <关键约束>
- 配色: <关键约束>
- 动画: <关键约束>
- 组件: <关键约束>

### 组件规范快查
- 按钮: <button 高度/层级/文案规则>
- 表格: <表头固定/数字右对齐/操作列位置>
- ...
```

---

### Phase 8（交付前）— 设计审计

开发完成后，用审计评分卡自检：

```
→ 读取 KB/design-audit/ui-scorecard.md
```

7 维度 × 100 分。目标 ≥ 80 分。低于 70 分标记为"需要重构"。

---

## 铁律

1. **先读后写** — 不读完对应 KB 文件不写一行 UI 代码
2. **Phase 1-6 必须执行** — 即使项目简单，至少读完 industry + colors + typography + spacing + anti-ai-ui 五个入口
3. **输出引用 KB 文件路径** — 让后续 AI 能直接定位原文
4. **不确定时明确标注** — "以下为假设：xxx，需用户确认"
5. **禁止跳过 anti-ai-ui** — 这是整个流程中最容易被跳过的环节，也是最决定输出质量的环节
