# Forms · 表单

---

## 设计原则

1. **标签在上，不在左**: 用户视线从上到下扫描，标签在输入框上方比左侧快 2 倍
2. **输入框宽度暗示内容长度**: 手机号输入框窄，地址输入框宽——视觉暗示减少认知负担
3. **即时校验优于提交后校验**: 输入中 or 失去焦点时校验，不要让用户填完整个表单才发现第一行就错了
4. **必填项标记明确**: 用红色星号或 "(必填)" 标记，不要依赖颜色作为唯一指示器

---

## 推荐规范

### 表单布局

```html
<form class="form-grid">
  <!-- 单行表单（2-4 列） -->
  <label>
    <span>标签文字 <em>(必填)</em></span>
    <input type="text" placeholder="请输入" />
    <small>辅助说明文字</small>
  </label>
  <!-- ... -->
</form>
```

### 表单网格
```css
/* 2 列表单 */
.form-grid-2 {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 16px;
}

/* 4 列表单（设置页、筛选栏） */
.form-grid-4 {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 12px;
}

/* 宽字段（地址、描述） */
.form-grid-2 .wide-field {
  grid-column: 1 / -1;
}
```

### 输入框样式
```css
input, select, textarea {
  width: 100%;
  min-height: 40px;
  padding: 8px 12px;
  border: 1px solid var(--color-neutral-200);
  border-radius: 8px;
  background: #fff;
  color: var(--color-neutral-800);
  font: inherit;
  font-size: 0.9rem;
  outline: 3px solid transparent;
  transition: border-color 0.15s, outline-color 0.15s;
}

input:focus-visible {
  border-color: var(--color-primary-500);
  outline-color: rgba(59,130,246,0.12);
}

/* 错误态 */
input[aria-invalid="true"],
.input-error {
  border-color: var(--color-danger-500);
  outline-color: rgba(239,68,68,0.12);
}

/* 禁用态 */
input:disabled {
  background: var(--color-neutral-100);
  color: var(--color-neutral-500);
  cursor: not-allowed;
}
```

### 校验消息
```html
<!-- 行内错误 -->
<label>
  <span>手机号</span>
  <input aria-invalid="true" value="123" />
  <small class="error">请输入 11 位手机号</small>
</label>

<!-- 成功提示 -->
<small class="success">✓ 格式正确</small>
```

---

## 最佳实践

### 1. 标签字数控制
```
标签: 2-6 个字
占位符: 示例而非说明（"13800138000"而非"请输入手机号"）
辅助说明: 在 small 标签中
```

### 2. 输入框类型
```
type="number" → 金额、数量
type="email"  → 邮箱
type="tel"    → 手机号
type="url"    → 链接
inputmode="numeric" → 移动端数字键盘
```

### 3. 提交按钮位置
```
右上:       用于长表单（滚动后按钮跟随）
表单底部:    用于短表单
固定底部栏:  用于需要确认的复杂表单
```

### 4. 校验时机
```
失去焦点 (onBlur) → 格式校验（邮箱、手机号）
实时 (onChange)   → 唯一性校验（用户名，需防抖）
提交 (onSubmit)   → 服务端校验
```

---

## 常见错误

| 错误 | 正确 |
|------|------|
| 标签在输入框左侧（视觉扫描慢） | 标签在输入框上方 |
| 所有输入框等宽（无视觉暗示） | 手机号 160px，地址 100% |
| 提交后才显示错误 | 即时校验（失去焦点时） |
| placeholder 替代 label | label 始终存在，placeholder 仅为示例 |
| 错误信息仅靠红色边框 | 必须附加文字说明 |

---

## 禁止事项

- ❌ 禁止使用 `placeholder` 代替 `label`
- ❌ 禁止校验信息仅靠颜色区分（红色/绿色识别障碍者看不到）
- ❌ 禁止在移动端使用 `type="text"` 而不用 `inputmode` 属性
- ❌ 禁止提交按钮在表单外（语义和可访问性问题）
- ❌ 禁止使用 `alert()` 显示校验错误

---

## 实际案例

### Linear Issue 创建表单
- 标签在上
- 单列布局（不是两列）
- 输入框宽度自适应内容长度
- 即时校验 + 行内错误

### 云游后台商品编辑表单
- 14 个字段分两列排列
- 宽字段（副标题、详情）占满整行
- 复选框用 grid 排列
- 提交按钮在表单底部右侧
