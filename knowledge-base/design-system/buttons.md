# Buttons · 按钮

---

## 设计原则

1. **一个页面只有 1 个主按钮**: 主按钮代表页面最重要的动作，多个主按钮等于没有主按钮
2. **按钮是承诺**: 按钮文字必须准确描述点击后发生的事（"保存"不是"提交"，"删除"不是"确认"）
3. **禁用比消失好**: 不可用的按钮应该 disabled 而非隐藏，用户需要知道动作存在但当前不可用
4. **危险操作需要二次确认**: 删除、退款、禁用等不可逆操作必须走确认流程

---

## 推荐规范

### 按钮层级

```
主按钮 (Primary)    — 实心填充，主色背景 + 白色文字
                     每屏最多 1-2 个

次级按钮 (Secondary) — 边框 + 透明背景
                     用于次要动作

幽灵按钮 (Ghost)     — 无边框、无背景，hover 才显示
                     用于最低优先级的辅助动作

危险按钮 (Danger)    — 红色，用于删除/不可逆操作
                     必须配合确认弹窗

图标按钮 (Icon)      — 纯图标，带 tooltip
                     用于表格行操作、工具栏
```

### 尺寸

```
--btn-height-sm:  32px  ← 表格行操作、紧凑工具栏
--btn-height-md:  40px  ← 表单内、卡片头部（标准）
--btn-height-lg:  48px  ← 登录页、CTA、主操作
```

### 样式 Token

```css
/* 主按钮 */
.btn-primary {
  height: var(--btn-height-md);
  padding: 0 20px;
  border: 1px solid var(--color-primary-600);
  border-radius: 8px;
  background: var(--color-primary-600);
  color: #fff;
  font-weight: 600;
  font-size: 14px;
  cursor: pointer;
  transition: background-color 0.15s ease, border-color 0.15s ease;
}
.btn-primary:hover { background: var(--color-primary-700); }
.btn-primary:active { transform: translateY(1px); }
.btn-primary:disabled {
  background: var(--color-neutral-300);
  border-color: var(--color-neutral-300);
  color: var(--color-neutral-500);
  cursor: not-allowed;
}

/* 次级按钮 */
.btn-secondary {
  /* 同上，但 */
  border: 1px solid var(--color-neutral-200);
  background: transparent;
  color: var(--color-neutral-700);
}
.btn-secondary:hover {
  border-color: var(--color-primary-400);
  color: var(--color-primary-600);
}

/* 危险按钮 */
.btn-danger {
  /* 同 primary，但 */
  background: var(--color-danger-500);
  border-color: var(--color-danger-500);
}
.btn-danger:hover { background: var(--color-danger-700); }

/* 幽灵按钮 */
.btn-ghost {
  border: 1px solid transparent;
  background: transparent;
  color: var(--color-neutral-500);
}
.btn-ghost:hover {
  background: var(--color-neutral-100);
  color: var(--color-neutral-700);
}
```

---

## 最佳实践

### 1. 按钮文字 = 动作动词 + 对象
```
✅ "保存设置"、"创建商品"、"导出报表"
❌ "确定"、"提交"、"好的"
```

### 2. 按钮组间距统一
```html
<!-- ✅ 推荐 -->
<div class="btn-group" style="display:flex; gap:8px">
  <button class="btn-primary">保存</button>
  <button class="btn-secondary">取消</button>
</div>
```

### 3. Loading 态
```html
<button disabled>
  <span class="spinner"></span> 正在保存…
</button>
```
按钮在异步操作期间变为 disabled + spinner，防止重复提交。

### 4. 确认按钮的位置
```
保存 →   [取消] [保存]    ← 主按钮在右
删除 →   [取消] [确认删除] ← 危险操作确认文字精确
```

---

## 常见错误

| 错误 | 正确 |
|------|------|
| 多个主按钮平级 | 只有一个 primary，其余用 secondary |
| 按钮文字无宾语 | "保存设置"而非"保存" |
| 危险按钮和普通按钮同色 | 危险操作用红色 |
| 点击无反馈 | disabled + spinner |
| 按钮大小不一致 | 同行 button 高度统一 |

---

## 禁止事项

- ❌ 禁止使用 `<div>` 或 `<a>` 模拟按钮（除非是链接跳转）
- ❌ 禁止在按钮内放置超过 1 个图标
- ❌ 禁止按钮文字过长（超过 8 个字考虑精简）
- ❌ 禁止使用 `float` 布局按钮组（用 flex gap）
- ❌ 禁止 disabled 按钮还有 hover 效果

---

## 实际案例

### Linear
- 主按钮: 蓝色实心，32px 高，紧凑
- 次级按钮: 灰色边框 + 透明
- 危险按钮: 红色实心，仅删除操作
- 按钮文字极简: "Create issue"、"Save"

### 云游后台
```html
<button class="primary-mini">进入后台</button>   ← 主按钮（48px 高）
<button class="ghost-action">刷新</button>      ← 幽灵按钮
<button data-action="refund">退款/售后</button>  ← 危险按钮（需确认）
```
