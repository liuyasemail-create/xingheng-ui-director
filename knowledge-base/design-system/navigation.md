# Navigation · 导航系统

---

## 设计原则

1. **7±2 法则**: 主导航项目不超过 7 个，子导航不超过 5 个
2. **当前位置始终可见**: 用户在任何时候都应该能回答"我在哪里"
3. **深度不超过 3 层**: 主导航 → 二级菜单 → 页面内容
4. **收起是为了更好聚焦**: 侧边栏收起后，内容区获得更多空间

---

## 推荐规范

### 导航模式选择

| 产品类型 | 推荐导航 | 示例 |
|----------|----------|------|
| 后台管理系统 (10+ 页面) | 侧边栏 + 分组 | Linear, Stripe |
| 简单工具 (≤ 5 页面) | 顶栏导航 | Notion |
| 内容型站点 | 顶栏 + 面包屑 | Vercel Docs |
| 移动端优先 | 底部 Tab Bar | 微信 |
| SaaS 产品 | 侧边栏 + 顶栏搜索 | GitHub |

### 侧边栏结构

```
┌──────────────────┐
│ Logo + 品牌名     │
├──────────────────┤
│ 导航分组 1        │
│   ├ 页面 A       │
│   ├ 页面 B ●     │  ← 当前激活
│   └ 页面 C       │
├──────────────────┤
│ 导航分组 2        │
│   ├ 页面 D       │
│   └ 页面 E       │
├──────────────────┤
│ 底部操作区        │
│ [设置] [退出]     │
└──────────────────┘
```

### 侧边栏样式

```css
.sidebar {
  position: fixed;
  left: 0;
  top: 0;
  width: 240px;
  height: 100vh;
  display: flex;
  flex-direction: column;
  border-right: 1px solid var(--color-neutral-200);
  background: var(--color-neutral-900);
  color: #fff;
  z-index: 30;
}

/* 收起态 */
.sidebar-collapsed {
  width: 56px;
}

/* 导航分组标签 */
.nav-section-label {
  display: block;
  padding: 8px 16px 4px;
  color: var(--color-neutral-400);
  font-size: 0.7rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.08em;
}

/* 导航项 */
.nav-item {
  display: flex;
  align-items: center;
  gap: 10px;
  width: 100%;
  padding: 8px 16px;
  border: none;
  border-radius: 6px;
  background: transparent;
  color: var(--color-neutral-300);
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.1s, color 0.1s;
}
.nav-item:hover {
  background: rgba(255,255,255,0.08);
  color: #fff;
}
.nav-item.active {
  background: var(--color-primary-600);
  color: #fff;
}
```

### 顶栏面包屑

```html
<nav aria-label="面包屑">
  <a href="/">首页</a>
  <span aria-hidden="true">/</span>
  <a href="/orders">订单管理</a>
  <span aria-hidden="true">/</span>
  <span aria-current="page">订单详情 tb-vip-10001</span>
</nav>
```

---

## 最佳实践

### 1. 导航分组逻辑
```
按用户角色分组:    运营 / 能力中心 / 系统治理
按业务模块分组:    订单 / 商品 / 会员 / 营销
按使用频率排序:    高频在前，低频在后
```

### 2. 当前页标识
```css
/* 至少两种方式标识当前页 */
.nav-item.active {
  background: accent-color;        /* 背景色变化 */
  color: white;                    /* 文字色变化 */
}
/* 页面内 */
h1 { /* 页面标题确认 */ }
breadcrumb { /* 面包屑确认 */ }
```

### 3. 移动端适配
```html
<!-- 汉堡菜单 -->
<input type="checkbox" id="mobile-nav-toggle" class="sr-only" />
<label for="mobile-nav-toggle">菜单</label>
<aside class="mobile-nav" id="mobile-nav">
  <!-- 与桌面端侧边栏相同结构 -->
</aside>
```

---

## 常见错误

| 错误 | 正确 |
|------|------|
| 导航层级超过 3 层 | ≤ 3 层 |
| 导航项目无分组 | 按角色/模块分组 |
| 分组无标签 | 分组加 `nav-section-label` |
| 收起后无图标 | 收起态保留图标 + tooltip |
| 面包屑缺失 | 二级以上页面必须有面包屑 |
| 移动端导航与桌面端不一致 | 结构相同，展示方式不同 |

---

## 禁止事项

- ❌ 禁止主导航超过 8 个入口
- ❌ 禁止收起态侧边栏无 tooltip
- ❌ 禁止 `<a>` 用作纯 JS 操作（如果需要 SPA 切换用 `history.pushState`）
- ❌ 禁止同一个页面的导航高亮不唯一

---

## 实际案例

### Linear
- 侧边栏: 固定宽度（collapsible）
- 分组: 工作区 / 团队 / 个人
- 收起态: 仅图标 + tooltip
- 当前页: 蓝色高亮背景

### 云游后台
- 侧边栏: 240px，三组（核心运营 / 能力中心 / 系统治理）
- 导航项: `nav-item` + `active` class
- 底部: 经营数据预览条
- 移动端: 无适配（仅桌面端）

### 星珩运营工作台
- 收起态: `w-16` → hover `w-56` CSS transition
- 暗色侧边栏: `#061b22` 背景
- 当前页: 青绿色高亮 `bg-[#07978f]`
- 2 个导航入口 + 底部"我的资料"和"退出登录"
