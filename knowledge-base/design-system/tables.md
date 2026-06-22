# Tables · 数据表格

---

## 设计原则

1. **表头固定，内容滚动**: 超过一屏的表格必须固定表头
2. **数字右对齐，文字左对齐**: 这是会计 500 年的智慧
3. **斑马纹是最后的选择**: 优先用行线、hover 背景区分行，斑马纹只在密度极高时使用
4. **列宽反映内容重要性**: 关键信息宽，辅助信息窄，不要等宽

---

## 推荐规范

### 表格结构

```html
<div class="table-wrap">
  <table class="data-table">
    <thead>
      <tr>
        <th style="min-width:180px">订单号</th>
        <th style="min-width:120px">商品</th>
        <th style="width:100px" class="text-right">金额</th>
        <th style="width:88px">状态</th>
        <th style="width:100px">操作</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>
          <strong>tb-vip-10001</strong>
          <span>2026-06-23 10:30</span>
        </td>
        <td>爱奇艺黄金 VIP 月卡</td>
        <td class="text-right">¥19.80</td>
        <td><span class="badge good">已完成</span></td>
        <td class="row-actions">
          <button>详情</button>
          <button>退款</button>
        </td>
      </tr>
    </tbody>
  </table>
</div>
```

### 基本样式

```css
.table-wrap {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
}

.data-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.875rem;
}

/* 表头 */
.data-table th {
  position: sticky;
  top: 0;
  padding: 10px 12px;
  border-bottom: 2px solid var(--color-neutral-200);
  background: var(--color-neutral-50);
  color: var(--color-neutral-500);
  font-size: 0.8rem;
  font-weight: 700;
  text-align: left;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  white-space: nowrap;
}

/* 单元格 */
.data-table td {
  padding: 14px 12px;
  border-bottom: 1px solid var(--color-neutral-100);
  color: var(--color-neutral-700);
  vertical-align: middle;
}

/* 主信息 + 辅助信息 */
.data-table td strong {
  display: block;
  color: var(--color-neutral-800);
  font-weight: 600;
}
.data-table td span {
  display: block;
  margin-top: 4px;
  color: var(--color-neutral-500);
  font-size: 0.8rem;
}

/* hover 行 */
.data-table tbody tr:hover {
  background: var(--color-neutral-50);
}

/* 选中行 */
.data-table tbody tr.selected {
  background: var(--color-primary-50);
  outline: 2px solid var(--color-primary-200);
}
```

---

## 最佳实践

### 1. 单元格放两种信息
```
主信息（strong）: 订单号、商品名
辅助信息（span）: 创建时间、SKU 编码
```

### 2. 操作列固定
```css
.data-table .row-actions {
  display: flex;
  gap: 6px;
  white-space: nowrap;
}
```

### 3. 空状态
```html
<tr>
  <td colspan="8" class="text-center">
    <div class="empty-state">
      <strong>暂无数据</strong>
      <span>调整筛选条件或创建新记录。</span>
    </div>
  </td>
</tr>
```

### 4. 响应式处理
```css
/* 小屏：表格横向滚动 */
@media (max-width: 768px) {
  .table-wrap {
    /* 自然横向滚动，加阴影指示 */
    background:
      linear-gradient(to right, white 30%, transparent),
      linear-gradient(to left, white 30%, transparent),
      radial-gradient(farthest-side at 0 0, rgba(0,0,0,0.1), transparent),
      radial-gradient(farthest-side at 100% 0, rgba(0,0,0,0.1), transparent);
    background-attachment: local, local, scroll, scroll;
    background-size: 100% 100%, 100% 100%, 20px 100%, 20px 100%;
    background-position: left, right, left, right;
    background-repeat: no-repeat;
  }
}
```

---

## 常见错误

| 错误 | 正确 |
|------|------|
| 表头不固定，滚动后看不到列名 | `position: sticky; top: 0` |
| 数字左对齐 | 数字右对齐（金额、数量、百分比） |
| 所有列等宽 | 内容决定宽度，重要列更宽 |
| 操作列在中间 | 操作列始终在最右 |
| 无 hover 态 | 增加行 hover 背景色 |

---

## 禁止事项

- ❌ 禁止使用 `<div>` 模拟表格（除非有虚拟滚动需求）
- ❌ 禁止空数据时不显示表头
- ❌ 禁止操作列按钮换行（`white-space: nowrap`）
- ❌ 禁止在手机端仍显示 8 列宽表（用卡片视图替代或横向滚动+提示）
- ❌ 禁止 Badge 宽窄不一（统一 min-width）

---

## 实际案例

### Stripe Payments Table
- 表头固定
- 金额右对齐
- 状态用 Badge
- hover 行背景变浅灰
- 无斑马纹

### 云游后台订单表
- 8 列：订单 / 商品 / 会员账号 / 金额 / 状态 / 风控 / 内部履约 / 动作
- 操作列最右，按钮组 `display: flex; gap: 6px`
- 选中行 `outline: 2px solid` 高亮
- 无斑马纹，hover 背景变化
