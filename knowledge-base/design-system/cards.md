# Cards · 卡片

---

## 设计原则

1. **卡片是信息的容器，不是装饰品**: 卡片的存在是为了将相关信息分组，不是为了加阴影和圆角
2. **一个卡片一个主题**: 不要在同一个卡片里混合不相关的信息
3. **卡片内部要有层级**: 标题→指标→辅助说明，视觉流从上到下
4. **卡片之间等距**: 用 CSS Grid gap 统一间距，不要手动调 margin

---

## 推荐规范

### 卡片类型

```
指标卡片 (Metric Card)   — 一个小数值 + 标签 + 说明
                          用于 Dashboard 顶部 KPI 行

内容卡片 (Content Card)   — 标题 + 正文 + 可选操作
                          用于列表项、信息展示

操作卡片 (Action Card)    — 标题 + 说明 + 主按钮
                          用于引导用户完成某操作

数据卡片 (Data Card)      — 图表 + 数据表格 + 操作
                          用于数据密集场景
```

### 样式 Token

```css
.card {
  padding: 20px;
  border: 1px solid var(--color-neutral-200);
  border-radius: 10px;
  background: #fff;
  box-shadow: 0 1px 3px rgba(0,0,0,0.04);
}

/* 紧凑卡片（表格行、列表） */
.card-compact {
  padding: 14px;
  border-radius: 8px;
}

/* 可点击卡片 */
.card-clickable {
  cursor: pointer;
  transition: border-color 0.15s ease, box-shadow 0.15s ease;
}
.card-clickable:hover {
  border-color: var(--color-primary-300);
  box-shadow: 0 4px 12px rgba(0,0,0,0.06);
}

/* 指标卡片 */
.metric-card {
  padding: 16px 20px;
  border: 1px solid rgba(0,0,0,0.06);
  border-radius: 10px;
  background: #f8f8fa;
}
.metric-card span { /* 标签 */
  color: #6e6e73;
  font-size: 0.82rem;
  font-weight: 600;
}
.metric-card strong { /* 数值 */
  display: block;
  margin-top: 4px;
  font-size: 1.5rem;
  font-weight: 700;
  font-variant-numeric: tabular-nums;
}
.metric-card em { /* 说明 */
  display: block;
  color: #6e6e73;
  font-size: 0.8rem;
  font-style: normal;
}
```

---

## 最佳实践

### 1. 卡片网格
```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(160px, 1fr));
  gap: 16px;
}
```

### 2. 卡片内标题结构
```
┌─────────────────────┐
│ EYEBROW             │  ← 全大写或标签色
│ 卡片标题             │  ← H2/H3 级别
│ 辅助说明文字          │  ← Caption
├─────────────────────┤
│ 主要内容区            │  ← 图表/表格/数据
├─────────────────────┤
│ [操作按钮]           │  ← 可选
└─────────────────────┘
```

### 3. 空状态卡片
```html
<div class="card">
  <div class="empty-state">
    <svg><!-- 图标 --></svg>
    <strong>还没有数据</strong>
    <span>创建第一个项目后，数据将在此展示。</span>
    <button>创建项目</button>
  </div>
</div>
```

---

## 常见错误

| 错误 | 正确 |
|------|------|
| 卡片阴影太深（`0 8px 30px`） | 轻阴影：`0 1px 3px rgba(0,0,0,0.04)` |
| 不同卡片 padding 不一致 | 统一 `20px` 或 `16px` |
| 一个卡片放太多无关信息 | 拆分为多个卡片 |
| 卡片圆角过大（>16px） | 8px ~ 12px |
| 卡片无边框，只靠阴影 | 始终保留 1px 边框，阴影是增强 |

---

## 禁止事项

- ❌ 禁止卡片内部再加卡片（嵌套混乱）
- ❌ 禁止卡片使用彩色背景（保持白/浅灰）
- ❌ 禁止卡片边框颜色与背景色无法区分
- ❌ 禁止卡片高度不一致（同级卡片用 `align-items: stretch` 或固定最小高度）

---

## 实际案例

### Stripe Dashboard
- 指标卡片: 无边框，极浅灰背景，大数字 + 趋势箭头
- 内容卡片: 白底 + 1px 边框 + 微小阴影
- 可点击卡片: hover 时边框变蓝 + 轻微上浮

### 云游后台
- 指标卡片: `padding: 14-16px`、`border-radius: 8-10px`、四列网格
- 数据面板: `border: 1px solid rgba(0,0,0,0.08)`、`background: #f8f8fa`
- 表格区: 继承卡片规范，`section-panel wide` 类全宽
