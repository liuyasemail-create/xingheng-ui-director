# Empty State · 空状态

---

## 设计原则

1. **空状态是一个机会，不是一个 Bug**: 它告诉用户"这里可以是什么"，引导他们采取行动
2. **先说能做什么，再说现在没有**: "创建你的第一个项目"比"暂无数据"好 10 倍
3. **图标 + 标题 + 说明 + 行动**: 四要素缺一不可
4. **空状态与数据加载态不能混淆**: 加载中用 spinner，无数据用空状态

---

## 推荐规范

### 标准空状态

```html
<div class="empty-state">
  <svg class="empty-state-icon">
    <!-- 线条风格图标，与当前上下文相关 -->
  </svg>
  <strong>还没有订单</strong>
  <span>创建第一个订单后，订单数据将在此展示。</span>
  <button class="btn-primary">创建订单</button>
</div>
```

### 样式

```css
.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 280px;
  padding: 48px 24px;
  text-align: center;
  color: var(--color-neutral-500);
}

.empty-state svg {
  width: 56px;
  height: 56px;
  margin-bottom: 16px;
  color: var(--color-neutral-300);
}

.empty-state strong {
  display: block;
  margin-bottom: 8px;
  color: var(--color-neutral-700);
  font-size: 1rem;
  font-weight: 700;
}

.empty-state span {
  display: block;
  max-width: 320px;
  margin-bottom: 20px;
  font-size: 0.875rem;
  line-height: 1.6;
}

/* 紧凑空状态（表格内、小面板） */
.empty-state.compact {
  min-height: 100px;
  padding: 24px;
}
.empty-state.compact svg {
  width: 36px;
  height: 36px;
}
```

---

## 最佳实践

### 1. 五分钟为空，五分钟后有数据
设计空状态时问自己：用户在这里停留 5 分钟后就永远不会再看到这个状态了——第一印象必须在 5 秒内传达"这里有用"。

### 2. 按场景定制

| 场景 | 标题 | 说明 | 行动 |
|------|------|------|------|
| 搜索无结果 | "没有匹配的结果" | "尝试调整搜索条件" | 清除筛选按钮 |
| 新用户无数据 | "开始你的第一个项目" | "只需 2 分钟即可创建一个项目" | 创建按钮 |
| 权限不足 | "此数据需要 [角色] 权限" | "联系管理员申请权限" | 无（或联系按钮） |
| 功能未上线 | "即将上线" | "我们正在开发此功能" | 无 |
| 加载失败 | "加载失败" | "请检查网络后重试" | 重试按钮 |

### 3. 表格空状态
```html
<tr>
  <td colspan="8">
    <div class="empty-state compact">
      <strong>暂无匹配订单</strong>
      <span>调整筛选条件或创建新订单。</span>
    </div>
  </td>
</tr>
```

---

## 常见错误

| 错误 | 正确 |
|------|------|
| 空状态空白一片 | 始终显示引导信息 |
| "暂无数据"（无引导） | 说明可做什么 |
| 图标与上下文无关 | 订单页用购物袋图标，会员页用人像图标 |
| 空状态与加载太像 | 空状态无 spinner |
| 有数据后空状态残留 | 数据加载后隐藏空状态 |

---

## 禁止事项

- ❌ 禁止空状态纯文字无图标
- ❌ 禁止图标使用艳色（用 neutral-300 灰色）
- ❌ 禁止空状态出现 spinner（那是 loading 态）
- ❌ 禁止行动按钮使用 outline 样式（空状态下的行动按钮应该是 primary）
- ❌ 禁止说明文字超过 2 行

---

## 实际案例

### Linear
- 空项目: "Create your first project" + 图标 + 描述
- 空 Issue: "No issues yet" + 创建按钮
- 搜索无结果: "No results for 'xxx'" + 修改搜索建议

### 云游后台
- 空订单详情: "请选择订单查看详情。"
- 空队列: "暂无队列任务。"
- 空会员: "暂无会员。"
- **不足**: 没有行动引导，只有纯文字

### 星珩运营工作台
- 空历史会话: 空白列表（无任何提示）
- 空诊断报告: "上传 CSV 或 Excel 后发送问题..."
- 空记忆: "还没有长期记忆..."
- **较好**: 所有空状态都有上下文说明
