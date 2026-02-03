---
name: compare-design
description: 自动对比目标页面与标准规范的差异
metadata:
  tags: compare, diff, validation, pencil, auto
---

# 自动对比设计差异

将目标页面与标准规范进行对比，找出需要修正的属性。

## 自动执行流程

### 步骤 1：查找目标页面

根据用户提供的页面名称查找目标页面：

```
mcp__pencil__batch_get(
  filePath: filePath,
  patterns: [{ name: "用户输入的页面名称" }],
  readDepth: 1,
  searchDepth: 2
)
```

如果找到多个匹配，列出让用户选择。
如果没找到，提示用户检查页面名称。

### 步骤 2：提取目标页面属性

```
mcp__pencil__search_all_unique_properties(
  filePath: filePath,
  parents: [targetPageId],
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

### 步骤 3：对比差异

对比每个属性类别，找出不在标准规范中的值：

```javascript
// 伪代码
const differences = {
  fillColor: targetColors.filter(c => !specColors.includes(c)),
  textColor: targetTextColors.filter(c => !specTextColors.includes(c)),
  fontSize: targetFontSizes.filter(s => !specFontSizes.includes(s)),
  // ...
}
```

### 步骤 4：生成修正映射

为每个不符合规范的值找到最接近的规范值：

```javascript
const fixes = {
  fillColor: [
    { from: "#FF0000", to: "#E53935" },  // 找最接近的颜色
    { from: "#00FF00", to: "#43A047" }
  ],
  fontSize: [
    { from: 15, to: 14 },  // 找最接近的字号
    { from: 17, to: 16 }
  ],
  fontFamily: [
    { from: "Arial", to: "Inter" }  // 替换为规范字体
  ]
}
```

## 差异匹配算法

### 颜色匹配

找到最接近的规范颜色（基于 RGB 距离）：

```javascript
function findClosestColor(color, specColors) {
  // 将颜色转为 RGB
  // 计算与每个规范颜色的欧氏距离
  // 返回距离最小的规范颜色
}
```

### 数值匹配

找到最接近的规范数值：

```javascript
function findClosestNumber(value, specValues) {
  return specValues.reduce((closest, v) =>
    Math.abs(v - value) < Math.abs(closest - value) ? v : closest
  )
}
```

### 字体匹配

字体族直接替换为规范中的第一个字体（通常是主字体）。

## 输出示例

```markdown
## 差异分析: "Settings" vs "Dashboard" 规范

### 需要修正的属性

| 类型 | 当前值 | 修正为 | 数量 |
|------|--------|--------|------|
| 填充颜色 | #FF0000 | #E53935 | 3 |
| 填充颜色 | #00FF00 | #43A047 | 1 |
| 文字颜色 | #111111 | #000000 | 5 |
| 字体族 | Arial | Inter | 8 |
| 字号 | 15px | 14px | 2 |
| 间距 | 10px | 12px | 4 |

### 符合规范的属性
- 圆角: 全部符合
- 描边: 全部符合
```

## 注意事项

1. **变量优先**: 如果规范使用变量，优先修正为变量引用
2. **保守修正**: 只修正明确不符合规范的值
3. **记录映射**: 保存修正映射供下一步使用
