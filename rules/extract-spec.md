---
name: extract-spec
description: 从标准页面自动提取设计规范
metadata:
  tags: extract, specification, pencil, mcp, auto
---

# 自动提取设计规范

从用户选中的标准页面自动提取设计规范。

## 自动执行流程

### 步骤 1：获取用户选择

```
mcp__pencil__get_editor_state(include_schema: false)
```

从返回结果中获取：
- `filePath`: 当前 .pen 文件路径
- `selection`: 用户选中的节点 ID（作为标准页面）

如果用户没有选中任何节点，提示用户先选择一个页面作为标准。

### 步骤 2：提取设计属性

```
mcp__pencil__search_all_unique_properties(
  filePath: filePath,
  parents: [selection[0]],
  properties: [
    "fillColor",
    "textColor",
    "strokeColor",
    "strokeThickness",
    "cornerRadius",
    "padding",
    "gap",
    "fontSize",
    "fontFamily",
    "fontWeight"
  ]
)
```

### 步骤 3：获取设计变量

```
mcp__pencil__get_variables(filePath: filePath)
```

### 步骤 4：整理规范数据

将提取的数据整理为规范对象：

```javascript
const spec = {
  sourceNode: selection[0],
  sourceName: "标准页面名称",
  colors: {
    fill: [...uniqueFillColors],
    text: [...uniqueTextColors],
    stroke: [...uniqueStrokeColors]
  },
  typography: {
    fontFamilies: [...uniqueFontFamilies],
    fontSizes: [...uniqueFontSizes],
    fontWeights: [...uniqueFontWeights]
  },
  spacing: {
    padding: [...uniquePaddings],
    gap: [...uniqueGaps]
  },
  borders: {
    cornerRadius: [...uniqueCornerRadius],
    strokeThickness: [...uniqueStrokeThickness]
  },
  variables: {...variables}
}
```

## 输出示例

提取完成后，输出简洁的规范摘要：

```markdown
## 从 "Dashboard" 提取的设计规范

### 颜色
- 填充: #FFFFFF, #F5F5F5, #3B82F6, $--primary
- 文字: #000000, #666666, $--foreground
- 描边: #E0E0E0, $--border

### 字体
- 字体族: Inter, $--font-primary
- 字号: 12px, 14px, 16px, 24px
- 字重: 400, 600

### 间距
- 内边距: 8, 12, 16, 24, 32
- 间隙: 8, 12, 16, 24

### 边框
- 圆角: 0, 4, 8, 12
- 描边粗细: 1
```

## 注意事项

1. **变量识别**: 以 `$--` 开头的值是变量引用，应优先保留
2. **去重排序**: 所有值应去重并按数值/字母排序
3. **层级遍历**: 会递归遍历选中节点的所有子节点
