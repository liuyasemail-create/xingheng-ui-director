# Anti-Animation · 反 AI 动画味

---

## 为什么 AI 动画会产生"AI 味"

1. **动画 = 现代 = 好**的粗暴等式
2. **无差别的 hover 效果**：每个卡片都 scale(1.02) + 阴影加深
3. **无目的的入场动画**：整个页面 fadeIn + slideUp
4. **无性能意识**：大量使用 `box-shadow` transition（触发 repaint）

---

## 常见 AI 动画错误

### 错误 1：每个卡片 hover 都放大

```
❌ .card:hover { transform: scale(1.05); }
```
**问题**: 所有卡片放大，等于没放大——视觉噪音  
**原因**: AI 从模板站学会了"交互 = hover 放大"

**✅ 正确方案:** 只有可点击进入详情页的卡片才做 hover 增强（边框变色 + 微阴影），纯信息卡片无 hover 效果

### 错误 2：全页入场动画

```
❌ @keyframes fadeInUp { ... }
   .hero { animation: fadeInUp 0.6s; }
   .features { animation: fadeInUp 0.8s; }
   .cta { animation: fadeInUp 1s; }
```
**问题**: 页面需要 1 秒才能完全显示，用户干等  
**原因**: AI 不知道首屏渲染性能的重要性

**✅ 正确方案:** 首屏零动画，仅折叠以下的 section 使用 `scroll-triggered` 动画（且 `prefers-reduced-motion` 时全部跳过）

### 错误 3：transition 作用于所有属性

```
❌ transition: all 0.3s ease;
```
**问题**: 布局变化（width/height）也会触发动画，产生抖动  
**原因**: AI 不知道不同属性的渲染成本

**✅ 正确方案:**
```css
transition: background-color 0.15s ease, border-color 0.15s ease;
```

### 错误 4：加载动画过于花哨

```
❌ 7 色渐变旋转 spinner、弹跳球、粒子动画
```
**问题**: 加载态不应抢夺注意力

**✅ 正确方案:** 低调的单色 spinner 或骨架屏

### 错误 5：hover 时改变元素尺寸

```
❌ button:hover { padding: 12px 28px; } /* 从 8px 20px 变 */
```
**问题**: 周围元素被挤开，布局抖动

**✅ 正确方案:** hover 只改颜色/边框色/阴影，不改尺寸

---

## 动画使用决策树

```
这个动画是否有明确目的？
├── 是 → 引导注意力？提供反馈？建立空间关系？
│   ├── 引导注意力 → 微妙的颜色变化（非动画）
│   ├── 提供反馈   → transition < 150ms
│   ├── 空间关系   → transition < 200ms
│   └── 品牌情感   → ≤ 400ms，仅 1 处使用
└── 否 → 不要加动画
```

---

## 性能约束

```css
/* ✅ 只触发 compositor（GPU 加速） */
transition: transform 0.15s, opacity 0.15s;

/* ⚠️ 触发 paint（可用但少用） */
transition: background-color 0.15s, border-color 0.15s, box-shadow 0.15s;

/* ❌ 触发 layout（禁止动画） */
transition: width, height, margin, padding, top, left;
```

---

## 检查清单

- [ ] 是否有超过 1 个元素使用 scale hover 效果？
- [ ] 是否有 fadeIn/slideIn 入场动画？
- [ ] 是否有 `transition: all`？
- [ ] 是否有 `animation-delay` 做瀑布流？
- [ ] 是否有改变尺寸的 hover 效果？
- [ ] `prefers-reduced-motion` 是否被尊重？
