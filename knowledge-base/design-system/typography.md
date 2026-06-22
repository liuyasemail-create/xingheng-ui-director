# Typography · 字体系统

---

## 设计原则

1. **西文优先系统字体栈，中文优先 PingFang SC**: 保证各平台原生渲染效果最优
2. **一个页面不超过 3 种字号层级**: 标题、正文、辅助文字，超过 3 层意味着信息架构需要重构
3. **行高是字号的 1.5 倍**: 中文正文的行高不应低于此值，否则阅读体验急剧下降
4. **字重表达层级，不用字号**: 同一层级的元素通过字重（400/500/600/700）区分主次，避免字号碎片化

---

## 推荐规范

### 字体栈

```css
/* 全局默认 */
font-family: "SF Pro Text", -apple-system, BlinkMacSystemFont, "PingFang SC",
             "Microsoft YaHei", "Helvetica Neue", Arial, sans-serif;

/* 标题专用（可选） */
font-family: "SF Pro Display", "SF Pro Text", -apple-system, BlinkMacSystemFont,
             "PingFang SC", "Microsoft YaHei", sans-serif;

/* 等宽（代码/数字） */
font-family: "SF Mono", "JetBrains Mono", "Fira Code", "Cascadia Code",
             "Consolas", monospace;

/* 数字专用（表格、指标） */
font-variant-numeric: tabular-nums;  /* 等宽数字 */
```

### 字号层级

| 层级 | 字号 | 行高 | 字重 | 用途 |
|------|------|------|------|------|
| Display | 48-64px | 1.1 | 700 | Landing Hero 标题 |
| H1 | 28-36px | 1.2 | 700 | 页面标题 |
| H2 | 20-24px | 1.3 | 600 | 区块标题 |
| H3 | 16-18px | 1.4 | 600 | 子区块标题 |
| Body L | 15-16px | 1.55 | 400 | 正文 |
| Body | 14px | 1.5 | 400 | 表格、列表正文 |
| Caption | 12-13px | 1.45 | 400 | 辅助说明、时间戳 |
| Eyebrow | 11-12px | 1.4 | 700 | 标签、分类标记 |
| Code | 13px | 1.6 | 400 | 代码、数据字段 |

### 数字专用

```css
/* 指标卡片中的大数字 */
.metric-value {
  font-size: 1.5rem;
  font-weight: 700;
  font-variant-numeric: tabular-nums;
  letter-spacing: -0.02em;
}

/* 表格中的金额/数据 */
.table-number {
  font-variant-numeric: tabular-nums;
  font-size: 0.875rem;
}
```

---

## 最佳实践

### 1. 标题与正文有明确对比
```
H1: 28px / 700 ← 页面只有一个 H1
H2: 20px / 600 ← 每个 section 一个 H2
Body: 14px / 400 ← 正文统一
```

### 2. 中英文混排加空格
```
✅ "使用 CSS 变量定义"  → 中英文之间有空格
❌ "使用CSS变量定义"    → 没有空格
```

### 3. 数字使用 tabular-nums
```
✅ 价格 ¥1,980 和 ¥12,800 对齐
❌ 默认比例数字 1 和 8 宽度不同，列对齐参差
```

### 4. 行宽控制在 60-75 字符
```
正文最大宽度: 65ch
辅助文字最大宽度: 55ch
```

---

## 常见错误

| 错误 | 正确 |
|------|------|
| 用 `font-size` 做层级，导致 10+ 种字号 | 用 3-4 种字号 + 字重/颜色变化做层级 |
| 中文用英文默认行高 1.2 | 中文正文行高 ≥ 1.5 |
| 数字不用等宽字体 | 金额、百分比、数据列必须 `tabular-nums` |
| 整页用自定义 web font 拖慢加载 | 优先系统字体栈 |
| `letter-spacing` 用于中文 | 中文不需要调整字间距（英文全大写才需要） |

---

## 禁止事项

- ❌ 禁止中文正文使用 `letter-spacing`（会导致字符间距不自然）
- ❌ 禁止在 14px 以下使用自定义 web font（渲染质量差）
- ❌ 禁止段落使用 `text-align: justify`（中文两端对齐效果差）
- ❌ 禁止标题使用 `text-transform: uppercase`（中文无大写概念）
- ❌ 禁止在一个页面使用超过 5 种字号

---

## 实际案例

### Linear（参考标杆）

- 全局使用 Inter 字体
- 字号严格分 4 级：11px / 13px / 16px / 24px
- 中文适配：fallback 到系统字体
- 数字全部 tabular-nums

### 云游后台

```css
--ink: #0f172a;    /* 标题 */
--text: #334155;   /* 正文 */
--muted: #64748b;  /* 辅助文字 */
--faint: #94a3b8;  /* 禁用/占位 */

标题: 1.34rem / 700   (H1)
正文: 0.92rem / 400    (Body)
辅助: 0.82rem / 400    (Caption)
标签: 0.78rem / 760    (Eyebrow)
```
