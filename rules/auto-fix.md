---
name: auto-fix
description: 自动复制目标页面并修正为符合规范，生成新页面作为对比
metadata:
  tags: fix, auto-correct, pencil, mcp, generate
---

# 自动修正并生成新页面

复制目标页面，修正为符合规范，生成新页面作为对比。

## 自动执行流程

### 步骤 1：复制目标页面

使用 Copy 操作复制目标页面，放置在原页面右侧：

```
mcp__pencil__batch_design(
  filePath: filePath,
  operations: """
newPage=C("targetPageId", document, {name: "页面名称-已校对", positionDirection: "right", positionPadding: 100})
"""
)
```

返回的 `newPage` 是新页面的 ID。

### 步骤 2：批量修正属性

使用 `replace_all_matching_properties` 批量修正新页面的属性：

```
mcp__pencil__replace_all_matching_properties(
  filePath: filePath,
  parents: [newPageId],
  properties: {
    fillColor: [
      { from: "#FF0000", to: "#E53935" },
      { from: "#00FF00", to: "#43A047" }
    ],
    textColor: [
      { from: "#111111", to: "#000000" }
    ],
    fontFamily: [
      { from: "Arial", to: "Inter" },
      { from: "Helvetica", to: "Inter" }
    ],
    fontSize: [
      { from: 15, to: 14 },
      { from: 17, to: 16 }
    ],
    padding: [
      { from: 10, to: 12 },
      { from: 20, to: 24 }
    ],
    gap: [
      { from: 10, to: 12 },
      { from: 20, to: 24 }
    ],
    cornerRadius: [
      { from: [5, 5, 5, 5], to: [4, 4, 4, 4] }
    ]
  }
)
```

### 步骤 3：截图对比

获取原页面和新页面的截图：

```
mcp__pencil__get_screenshot(filePath: filePath, nodeId: "targetPageId")
mcp__pencil__get_screenshot(filePath: filePath, nodeId: "newPageId")
```

### 步骤 4：生成对比报告

```markdown
## 校对完成

### 基本信息
- **标准页面**: Dashboard
- **原页面**: Settings
- **新页面**: Settings-已校对

### 修正摘要

| 属性类型 | 修正数量 |
|----------|----------|
| 填充颜色 | 4 |
| 文字颜色 | 5 |
| 字体族 | 8 |
| 字号 | 2 |
| 间距 | 6 |
| **总计** | **25** |

### 详细修正

#### 颜色
- #FF0000 → #E53935 (3处)
- #00FF00 → #43A047 (1处)
- #111111 → #000000 (5处)

#### 字体
- Arial → Inter (8处)

#### 字号
- 15px → 14px (2处)

#### 间距
- 10px → 12px (4处)
- 20px → 24px (2处)

### 对比截图

**原页面 (Settings)**:
[截图]

**校对后 (Settings-已校对)**:
[截图]

### 后续操作
- 如果满意，可以删除原页面
- 如果需要调整，可以手动编辑新页面
- 如果需要撤销，可以删除新页面
```

## 特殊情况处理

### 无差异

如果目标页面完全符合规范：

```markdown
## 校对结果

"Settings" 页面完全符合 "Dashboard" 的设计规范，无需修正。
```

### 部分属性无法自动修正

某些复杂属性可能需要手动处理：

```markdown
### 需要手动处理
以下属性无法自动修正，请手动检查：
- 渐变填充
- 复杂的描边样式
- 自定义组件
```

## 注意事项

1. **保留原页面**: 始终保留原页面，生成新页面作为对比
2. **命名规范**: 新页面名称为 "原名称-已校对"
3. **位置放置**: 新页面放在原页面右侧，间距 100px
4. **截图验证**: 修正后必须截图验证效果
5. **变量优先**: 如果规范使用变量，修正为变量引用
