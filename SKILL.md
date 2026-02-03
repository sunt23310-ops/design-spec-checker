---
name: design-spec-checker
description: 设计规范校对工具 - 基于标准页面自动校对并生成新设计稿
metadata:
  tags: design, specification, pencil, mcp, validation, pen
---

## When to use

当你需要基于标准设计页面校对其他页面时使用此 skill：
- 用户在 .pen 文件中选择了一个标准页面作为参考
- 需要将其他页面修正为符合标准页面的设计规范
- 生成新的设计页面作为对比

## 简化工作流程

```
用户选择标准页面 → 输入目标页面名称 → 自动生成校对后的新页面
```

**步骤 1**: 用户在 pencil 编辑器中选择一个页面/frame 作为设计规范参考
**步骤 2**: 用户告诉你要修改的其他页面名称
**步骤 3**: 自动执行：提取规范 → 复制目标页面 → 修正 → 展示对比

## 执行指令

当用户调用此 skill 时，按以下步骤自动执行：

### 1. 获取编辑器状态和用户选择

```
mcp__pencil__get_editor_state(include_schema: false)
```

确认当前打开的 .pen 文件和用户选中的节点（标准页面）。

### 2. 从标准页面提取设计规范

```
mcp__pencil__search_all_unique_properties(
  filePath: "文件路径",
  parents: ["选中节点ID"],
  properties: ["fillColor", "textColor", "strokeColor", "strokeThickness",
               "cornerRadius", "padding", "gap", "fontSize", "fontFamily", "fontWeight"]
)

mcp__pencil__get_variables(filePath: "文件路径")
```

### 3. 查找目标页面

```
mcp__pencil__batch_get(
  filePath: "文件路径",
  patterns: [{ name: "目标页面名称" }],
  readDepth: 1
)
```

### 4. 复制目标页面生成新页面

```
mcp__pencil__batch_design(
  filePath: "文件路径",
  operations: """
newPage=C("目标页面ID", document, {name: "页面名称-已校对", positionDirection: "right", positionPadding: 100})
"""
)
```

### 5. 修正新页面

```
mcp__pencil__replace_all_matching_properties(
  filePath: "文件路径",
  parents: ["新页面ID"],
  properties: {
    fillColor: [{ from: "不符合的颜色", to: "规范颜色" }],
    textColor: [...],
    fontSize: [...],
    fontFamily: [...],
    padding: [...],
    gap: [...]
  }
)
```

### 6. 截图对比

```
mcp__pencil__get_screenshot(filePath: "文件路径", nodeId: "原页面ID")
mcp__pencil__get_screenshot(filePath: "文件路径", nodeId: "新页面ID")
```

### 7. 生成 Markdown 报告

输出对比报告，包含修正内容列表和前后对比截图。

## 示例对话

**用户**: /design-spec-checker
**Claude**: 检测到你选中了 "Dashboard" 页面。请告诉我要校对哪个页面？

**用户**: Settings
**Claude**:
1. 从 Dashboard 提取设计规范...
2. 复制 Settings 页面...
3. 校对并修正...
4. 完成！已生成 "Settings-已校对" 页面

**修正内容**:
- 颜色：#FF0000 → #E53935 (3处)
- 字体：Arial → Inter (5处)
- 间距：10px → 12px (2处)

[对比截图]

## 规则文件

- [rules/extract-spec.md](rules/extract-spec.md) - 提取设计规范
- [rules/compare-design.md](rules/compare-design.md) - 对比设计差异
- [rules/auto-fix.md](rules/auto-fix.md) - 自动修正生成新页面
- [rules/color-spec.md](rules/color-spec.md) - 颜色规范
- [rules/typography-spec.md](rules/typography-spec.md) - 字体规范
- [rules/spacing-spec.md](rules/spacing-spec.md) - 间距规范
- [rules/component-spec.md](rules/component-spec.md) - 组件规范
