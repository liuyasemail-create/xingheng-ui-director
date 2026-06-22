# 星珩设计知识库 · XingHeng Design Knowledge Base

**版本:** v1.0  
**维护方:** 星珩技术团队  
**适用对象:** Claude Code / Codex / OpenClaw / Cursor / AI Agent / 前端开发者

---

## 这是什么

星珩设计知识库是一个**长期可维护、可扩展、可被 AI 开发工具直接调用**的设计标准仓库。它不是一篇博客、不是一个 Prompt、不是一个 Skill——它是一个完整的文件系统，定义了从颜色、字体、间距到页面结构、行业模板、设计审计的全部标准。

AI 开发工具可以按需读取其中的文件，在不依赖人类设计师干预的情况下，产出符合星珩设计标准的界面。

---

## 阅读顺序

| 步骤 | 读取内容 | 目的 |
|------|----------|------|
| 1 | `industry/` 中对应行业文件 | 理解目标用户和业务场景 |
| 2 | `design-system/colors.md` → `typography.md` → `spacing.md` | 掌握原子级设计 Token |
| 3 | `design-system/` 中对应组件文件 | 理解组件级规范 |
| 4 | `anti-ai-ui/` 全部文件 | 避开 AI 生成代码的常见陷阱 |
| 5 | `page-library/` 中对应页面文件 | 获取页面结构模板 |
| 6 | `design-audit/ui-scorecard.md` | 自检设计质量 |
| 7 | `research/` 中参考产品 | 学习最佳实践 |

---

## AI 工具使用流程

### 步骤 1：判断项目类型

用户需求 → 匹配行业类型（SaaS / 电商 / CRM / ERP / AI 工具 / 企业站等）

### 步骤 2：读取 industry/

打开 `industry/` 中对应的行业文件，获取：
- 用户画像
- 推荐页面结构
- 推荐视觉风格
- 不推荐的设计

### 步骤 3：读取 design-system/

按顺序读取：
1. `colors.md` — 确定主色、辅助色、语义色、中性色
2. `typography.md` — 确定字体、字号层级、行高
3. `spacing.md` — 确定间距体系和网格
4. 对应组件文件 — 按需读取

### 步骤 4：检查 anti-ai-ui/

通读 `anti-ai-ui/` 下的 5 个文件，确保生成的代码不会出现典型的"AI 味"问题：
- 配色花哨、渐变滥用
- 布局呆板、卡片等高等宽
- 动画过度、无目的动效
- 组件千篇一律（蓝色按钮 + 白色卡片 + 阴影）

### 步骤 5：选择 page-library/

根据项目需求，选择对应的页面模板文件，获取页面结构图和布局原理解释。

### 步骤 6：开始设计与开发

综合以上所有规范，开始编写代码。

### 步骤 7：使用 design-audit 进行审计

在交付前，用 `design-audit/ui-scorecard.md` 对页面进行自评，确保达到 80 分以上。

---

## 目录结构

```
xingheng-design-knowledge/
├── README.md                    ← 你在这里
├── design-system/               ← 原子设计 Token + 组件规范
│   ├── colors.md
│   ├── typography.md
│   ├── spacing.md
│   ├── buttons.md
│   ├── cards.md
│   ├── forms.md
│   ├── tables.md
│   ├── dashboard.md
│   ├── navigation.md
│   ├── charts.md
│   └── empty-state.md
├── anti-ai-ui/                  ← 反 AI 味设计指南
│   ├── anti-layout.md
│   ├── anti-color.md
│   ├── anti-animation.md
│   ├── anti-component.md
│   └── anti-dashboard.md
├── industry/                    ← 行业设计模板
│   ├── saas.md
│   ├── crm.md
│   ├── erp.md
│   ├── ecommerce.md
│   ├── private-domain.md
│   ├── dashboard.md
│   ├── ai-tools.md
│   └── enterprise-website.md
├── page-library/                ← 页面结构模板
│   ├── homepage.md
│   ├── dashboard.md
│   ├── login.md
│   ├── register.md
│   ├── pricing.md
│   ├── settings.md
│   ├── table-page.md
│   ├── form-page.md
│   └── landing-page.md
├── research/                    ← 优秀产品深度研究
│   ├── linear.md
│   ├── stripe.md
│   ├── notion.md
│   ├── vercel.md
│   ├── framer.md
│   ├── raycast.md
│   ├── openai.md
│   ├── shopify.md
│   ├── apple.md
│   ├── dji.md
│   ├── datadog.md
│   └── mixpanel.md
└── design-audit/                ← 设计审计体系
    └── ui-scorecard.md
```

---

## 设计哲学

> 设计不是装饰。设计是信息的组织方式、用户注意力的引导策略、品牌信任的视觉载体。

星珩设计体系遵循三条核心原则：

1. **内容优先** — 先确定信息和操作的优先级，再决定视觉样式。不要为了好看牺牲可读性。
2. **克制即高级** — 少用颜色、少用阴影、少用动画。留白是最好的设计元素。
3. **一致性高于创造性** — 同类元素必须看起来和行为一致。创造性用在解决用户问题上，不用在视觉花样上。

---

## 更新规范

- 每次更新需注明日期和变更摘要
- 新增文件需在 README 目录结构中同步更新
- 研究文件遵循模板，每个产品一份
- 设计审计评分表每次审计后归档结果

---

## 许可

内部使用。星珩技术团队保留所有权利。
