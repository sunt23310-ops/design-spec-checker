---
name: color-spec
description: 颜色规范检查规则
metadata:
  tags: color, fill, stroke, text, validation
---

# 颜色规范检查

检查设计稿中的颜色是否符合规范。

## 检查的颜色类型

### 1. 填充颜色 (fillColor)

用于元素的背景填充：
- 页面背景
- 卡片背景
- 按钮背景
- 图标填充

### 2. 文字颜色 (textColor)

用于文本内容：
- 标题文字
- 正文文字
- 链接文字
- 占位符文字

### 3. 描边颜色 (strokeColor)

用于边框和线条：
- 边框颜色
- 分割线颜色
- 图标描边

## 颜色格式

支持的颜色格式：
- HEX: `#FFFFFF`, `#FFF`
- RGB: `rgb(255, 255, 255)`
- RGBA: `rgba(255, 255, 255, 0.5)`
- 变量引用: `$--primary`, `$--background`

## 检查规则

### 规则 1：颜色必须在规范列表中

```
✅ 正确: 使用规范中定义的颜色
❌ 错误: 使用规范外的颜色
```

### 规则 2：优先使用变量

```
✅ 推荐: $--primary
⚠️ 可接受: #3B82F6 (如果等于 $--primary 的值)
❌ 不推荐: 使用与变量值不同的硬编码颜色
```

### 规则 3：语义化使用

| 用途 | 推荐变量 |
|------|----------|
| 主要操作 | $--primary |
| 背景 | $--background |
| 前景/文字 | $--foreground |
| 次要文字 | $--muted-foreground |
| 边框 | $--border |
| 危险操作 | $--destructive |
| 成功状态 | $--color-success |
| 警告状态 | $--color-warning |
| 错误状态 | $--color-error |

## 颜色对比度检查

确保文字颜色与背景颜色有足够的对比度：

| 文字类型 | 最小对比度 (WCAG AA) |
|----------|---------------------|
| 正常文字 | 4.5:1 |
| 大文字 (18px+) | 3:1 |
| 图标/图形 | 3:1 |

## 常见问题

### 问题 1：颜色值略有差异

```
规范: #333333
实际: #323232

解决: 修正为规范颜色 #333333
```

### 问题 2：使用了硬编码颜色而非变量

```
规范: $--primary = #3B82F6
实际: #3B82F6 (硬编码)

解决: 替换为变量引用 $--primary
```

### 问题 3：透明度不一致

```
规范: rgba(0, 0, 0, 0.5)
实际: rgba(0, 0, 0, 0.4)

解决: 修正透明度为 0.5
```

## 修正方法

使用 `replace_all_matching_properties` 批量修正颜色：

```
mcp__pencil__replace_all_matching_properties(
  filePath: "文件路径",
  parents: ["根节点ID"],
  properties: {
    fillColor: [
      { from: "#323232", to: "#333333" },
      { from: "#3B82F6", to: "$--primary" }
    ],
    textColor: [
      { from: "#666", to: "$--muted-foreground" }
    ],
    strokeColor: [
      { from: "#DDD", to: "$--border" }
    ]
  }
)
```
