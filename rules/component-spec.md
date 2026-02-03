---
name: component-spec
description: 组件规范检查规则
metadata:
  tags: component, reusable, design-system, validation
---

# 组件规范检查

检查设计稿中的组件使用是否符合规范。

## 组件类型

### 1. 可复用组件 (reusable: true)

设计系统中定义的标准组件：
- 按钮 (Button)
- 输入框 (Input)
- 卡片 (Card)
- 侧边栏 (Sidebar)
- 表格 (Table)
- 标签 (Badge/Label)
- 图标 (Icon)

### 2. 组件实例 (type: "ref")

引用可复用组件的实例：
```json
{
  "type": "ref",
  "ref": "buttonPrimaryId",
  "descendants": {
    "labelId": { "content": "提交" }
  }
}
```

## 检查规则

### 规则 1：优先使用设计系统组件

```
✅ 推荐: 使用设计系统中的 Button 组件
❌ 不推荐: 自己创建一个类似按钮的 frame
```

### 规则 2：组件变体使用正确

```
✅ 正确: 主要操作使用 buttonPrimary
✅ 正确: 次要操作使用 buttonSecondary
✅ 正确: 危险操作使用 buttonDestructive
❌ 错误: 删除按钮使用 buttonPrimary
```

### 规则 3：组件属性覆盖规范

只覆盖允许覆盖的属性：
```
✅ 允许: content, iconFontName, enabled
⚠️ 谨慎: width, height (可能破坏响应式)
❌ 禁止: 覆盖组件的核心样式 (fill, fontSize 等)
```

### 规则 4：插槽使用正确

```
✅ 正确: 在 slot 中插入推荐的组件类型
❌ 错误: 在 slot 中插入不兼容的内容
```

## 组件一致性检查

### 按钮一致性

| 检查项 | 规范 |
|--------|------|
| 主要按钮 | 每个视图最多 1 个 |
| 按钮文字 | 使用动词，如"提交"、"保存" |
| 图标位置 | 统一在左侧或右侧 |
| 按钮大小 | 同一区域使用相同大小 |

### 输入框一致性

| 检查项 | 规范 |
|--------|------|
| 标签位置 | 统一在上方或左侧 |
| 占位符 | 提供有意义的提示 |
| 错误状态 | 使用统一的错误样式 |
| 宽度 | 同类输入框宽度一致 |

### 卡片一致性

| 检查项 | 规范 |
|--------|------|
| 圆角 | 使用统一的圆角值 |
| 阴影 | 使用统一的阴影样式 |
| 内边距 | 使用统一的内边距 |
| 标题样式 | 使用统一的标题样式 |

## 常见问题

### 问题 1：未使用设计系统组件

```
实际: 自定义 frame 模拟按钮
解决: 替换为设计系统的 Button 组件
```

### 问题 2：组件变体使用错误

```
场景: 删除操作
实际: 使用 buttonPrimary
解决: 使用 buttonDestructive
```

### 问题 3：过度覆盖组件属性

```
实际: 覆盖了按钮的 fill, fontSize, padding
解决: 只覆盖 content 和 iconFontName
```

## 组件替换方法

使用 `batch_design` 的 Replace 操作替换组件：

```
mcp__pencil__batch_design(
  filePath: "文件路径",
  operations: """
newBtn=R("oldFrameId", {type: "ref", ref: "buttonPrimaryId", width: "fill_container"})
U(newBtn+"/labelId", {content: "提交"})
"""
)
```

## 设计系统组件清单

在使用组件前，先获取设计系统的组件列表：

```
mcp__pencil__batch_get(
  filePath: "文件路径",
  patterns: [{ reusable: true }],
  readDepth: 2,
  searchDepth: 3
)
```

常见组件命名模式：
- `Button/*` - 按钮变体
- `Input/*` - 输入框变体
- `Card` - 卡片
- `Sidebar` - 侧边栏
- `Table` - 表格
- `Badge/*` 或 `Label/*` - 标签
- `Alert/*` - 提示框
- `Modal/*` 或 `Dialog` - 弹窗
