# Spacing · 间距系统

---

## 设计原则

1. **4px 基准网格**: 所有间距都是 4 的倍数，保证像素对齐
2. **间距表达关系**: 相关元素近，不相关元素远——间距本身就是信息
3. **内容区有最大宽度**: 无限宽的文字不可读，无限高的信息不可扫
4. **负空间是设计元素**: 留白不是浪费，是视觉呼吸

---

## 推荐规范

### 间距 Token

```
--space-0:   0
--space-1:   4px    ← 图标与文字、标签内边距
--space-2:   8px    ← 同行小元素间距、表单标签与输入框
--space-3:   12px   ← 卡片内边距（紧凑）、按钮组间距
--space-4:   16px   ← 区块内元素间距、卡片 padding（标准）
--space-5:   20px   ← 卡片 padding（宽松）
--space-6:   24px   ← 区块间距、对话框 padding
--space-8:   32px   ← 大区块间距、页面 section 间距
--space-10:  40px   ← 页面主区块间距
--space-12:  48px   ← Hero 与内容间距
--space-16:  64px   ← 页面级大间距
```

### 页面布局宽度

```
页面最大宽度:   1280px ~ 1440px (内容型后台)
                1600px ~ 1800px (数据密集型后台)
                无限制 (全宽表格)

内容区最大宽度: 680px (文章/文档)
                560px (表单/设置页)

侧边栏宽度:     220px ~ 280px (后台导航)
                56px ~ 64px (收起态图标导航)
```

### 响应式断点

```
--breakpoint-sm:  640px   ← 手机横屏
--breakpoint-md:  768px   ← 平板竖屏
--breakpoint-lg:  1024px  ← 平板横屏 / 小笔记本
--breakpoint-xl:  1280px  ← 标准桌面
--breakpoint-2xl: 1536px  ← 大屏桌面
```

---

## 最佳实践

### 1. 用 gap 替代 margin 做间距
```css
/* ✅ 推荐 */
.container {
  display: grid;
  gap: 16px;
}

/* ❌ 避免 */
.item { margin-bottom: 16px; }
.item:last-child { margin-bottom: 0; }
```

### 2. 内外间距成比例
```
卡片 padding: 16px  →  卡片内元素间距: 8px~12px
区块间距: 24px       →  区块内 padding: 16px~20px
页边距: 20px~32px    →  内容区最大宽度: 1280px
```

### 3. 移动端缩小间距
```css
.page-section {
  padding: 32px 20px;
}
@media (max-width: 768px) {
  .page-section {
    padding: 20px 12px;
  }
}
```

### 4. 侧边栏 + 内容区布局
```
桌面端:
┌──────────┬─────────────────────────────────┐
│ 侧边栏    │ 内容区                            │
│ 240px    │ flex-1 / max-w: 1440px           │
│ fixed    │ scroll                            │
└──────────┴─────────────────────────────────┘

移动端:
┌─────────────────────┐
│ 顶栏（汉堡菜单）      │
├─────────────────────┤
│ 内容区               │
│ 全宽 scroll          │
└─────────────────────┘
```

---

## 常见错误

| 错误 | 正确 |
|------|------|
| 间距值不统一（5px、7px、11px 混用） | 统一用 4px 倍数 |
| 内容区无限宽 | 设置 max-width |
| padding 和 margin 混用做间距 | 容器用 padding，同级元素用 gap |
| 移动端和桌面端相同间距 | 移动端按比例缩小 |
| 卡片内部 padding 各方向不同 | 至少左右一致、上下一致 |

---

## 禁止事项

- ❌ 禁止使用非 4 倍数的间距值（特殊情况用 2px 对齐图标）
- ❌ 禁止使用 `margin-top: auto` 做垂直居中（用 flexbox/grid）
- ❌ 禁止固定高度容器（用 min-height + padding）
- ❌ 禁止使用 `position: absolute` 做布局（用 grid）
- ❌ 禁止使用 `br` 标签控制间距

---

## 实际案例

### Stripe Dashboard
- 侧边栏: 240px（fixed）
- 内容区: max-width 1200px
- 卡片 padding: 20px
- 区块间距: 24px
- 所有间距严格遵循 4px 网格

### 云游后台
- 侧边栏: 自适应宽度
- 工作区: 无 max-width（数据表格全宽）
- 卡片: padding 14px, border-radius 8px
- 间距: gap 12px~16px
- 指标网格: grid-template-columns: repeat(4, minmax(160px, 1fr))
