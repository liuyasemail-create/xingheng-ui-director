# Colors · 颜色系统

---

## 设计原则

1. **60-30-10 法则**: 60% 中性色（背景、卡片）、30% 主色（关键交互）、10% 强调色（促销、告警）
2. **每种语义色只做一件事**: 绿色只表示成功/正向，红色只表示危险/错误，黄色只表示警告/待处理
3. **灰度色板优先**: 90% 的界面信息靠灰度传达，颜色是信号的放大器而非装饰
4. **暗色模式不是反色**: 暗色模式的背景色不是纯黑，文字色不是纯白，需要独立定义色板

---

## 推荐规范

### 中性色板 (Slate)

```
--color-neutral-50:  #f8fafc   ← 页面背景（极浅）
--color-neutral-100: #f1f5f9   ← 卡片背景、表格斑马纹
--color-neutral-200: #e2e8f0   ← 边框、分割线
--color-neutral-300: #cbd5e1   ← 禁用态边框
--color-neutral-400: #94a3b8   ← 禁用态文字、占位符
--color-neutral-500: #64748b   ← 次要文字
--color-neutral-600: #475569   ← 辅助文字
--color-neutral-700: #334155   ← 正文
--color-neutral-800: #1e293b   ← 标题
--color-neutral-900: #0f172a   ← 主标题、强调文字
--color-neutral-950: #020617   ← 极强调（少用）
```

### 主色 (Brand Blue)

```
--color-primary-50:  #eff6ff
--color-primary-100: #dbeafe
--color-primary-200: #bfdbfe
--color-primary-300: #93c5fd
--color-primary-400: #60a5fa
--color-primary-500: #3b82f6   ← 主按钮、链接、选中态
--color-primary-600: #2563eb   ← hover 态
--color-primary-700: #1d4ed8   ← active 态
--color-primary-800: #1e40af
--color-primary-900: #1e3a8a
```

### 语义色

#### Success（成功/正向）
```
--color-success-50:  #f0fdf4
--color-success-500: #22c55e   ← 成功图标、正向指标
--color-success-700: #15803d   ← 成功文字
```

#### Warning（警告/待处理）
```
--color-warning-50:  #fffbeb
--color-warning-500: #f59e0b   ← 警告图标
--color-warning-700: #b45309   ← 警告文字
```

#### Danger（危险/错误）
```
--color-danger-50:  #fef2f2
--color-danger-500: #ef4444   ← 删除按钮、错误图标
--color-danger-700: #b91c1c   ← 错误文字
```

#### Info（信息/提示）
```
--color-info-50:  #eff6ff
--color-info-500: #3b82f6
--color-info-700: #1d4ed8
```

### 数据可视化色板

用于图表、仪表盘、数据标签：

```
--color-chart-1: #3b82f6   ← 蓝色（主指标）
--color-chart-2: #22c55e   ← 绿色（增长）
--color-chart-3: #f59e0b   ← 琥珀（关注）
--color-chart-4: #8b5cf6   ← 紫色（辅助）
--color-chart-5: #ec4899   ← 粉色（对比）
--color-chart-6: #06b6d4   ← 青色（补充）
--color-chart-7: #f97316   ← 橙色（告警）
--color-chart-8: #84cc16   ← 黄绿（参考）
```

---

## 最佳实践

### 1. 文字颜色用灰度，不用纯黑
```
❌ color: #000000
✅ color: var(--color-neutral-700)  /* 正文 */
✅ color: var(--color-neutral-500)  /* 辅助文字 */
```

### 2. 背景色有层次
```
页面背景: neutral-50 (最浅)
卡片背景: white
悬浮卡片: white + shadow
模态框遮罩: neutral-950/50 (半透明)
```

### 3. 主色只用在可交互元素
```
✅ 按钮、链接、选中态、焦点环
❌ 装饰色块、大面积背景、普通文字
```

### 4. 暗色模式色板
```
页面背景: neutral-950 → #0a0f1a（略偏蓝的黑）
卡片背景: neutral-900 → #111827
边框: neutral-800 → #1f2937
正文: neutral-200 → #e5e7eb
标题: white
```

---

## 常见错误

| 错误 | 正确 |
|------|------|
| 一种颜色用在不同语义场景 | 绿色=成功，红色=错误，不能混用 |
| 正文用 `#000` | 用 neutral-700 ~ neutral-900 |
| 大面积使用主色作背景 | 主色只在按钮、链接等交互元素上 |
| 暗色模式直接反色 | 暗色模式需要独立色板 |
| 数据图表颜色无规律 | 使用 chart 色板，同类数据同色 |

---

## 禁止事项

- ❌ 禁止在正文中使用纯黑 `#000`
- ❌ 禁止在非交互元素上使用主色
- ❌ 禁止使用 `opacity` 伪造颜色变体（用色板 token）
- ❌ 禁止在同一个页面使用超过 3 种彩色
- ❌ 禁止渐变背景（除非专门设计的 Hero 区）
- ❌ 禁止文字使用彩色（链接除外）

---

## 实际案例

### 云游点卡商城运营后台

- **主色**: `#2457d6`（蓝色），用于按钮、链接
- **中性色**: `--ink: #0f172a`、`--text: #334155`、`--muted: #64748b`
- **语义色**: `--teal: #0f766e`（正向指标）、`--danger: #dc2626`（退款/错误）
- **背景**: `--paper: #f3f6fb`、`--surface: #fff`

### 星珩运营工作台

- **主色**: `#008f89`（青绿色），用于品牌标识和主按钮
- **暗色侧边栏**: `#061b22`（深青黑），营造专业工具感
- **亮色工作区**: `#f5f7fb`（浅蓝灰），降低长时间阅读疲劳
