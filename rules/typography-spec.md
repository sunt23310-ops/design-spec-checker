---
name: typography-spec
description: 字体排版规范检查规则
metadata:
  tags: typography, font, text, validation
---

# 字体排版规范检查

检查设计稿中的字体排版是否符合规范。

## 检查的属性

### 1. 字体族 (fontFamily)

常见的字体族配置：
- 主要字体: `$--font-primary` (用于标题、导航)
- 次要字体: `$--font-secondary` (用于正文、描述)

### 2. 字号 (fontSize)

标准字号阶梯（示例）：
| 用途 | 字号 |
|------|------|
| 超大标题 | 48px |
| 大标题 | 32px |
| 标题 | 24px |
| 小标题 | 18px |
| 正文 | 16px |
| 辅助文字 | 14px |
| 小字 | 12px |

### 3. 字重 (fontWeight)

常用字重：
| 字重值 | 名称 | 用途 |
|--------|------|------|
| 400 | Regular | 正文 |
| 500 | Medium | 强调 |
| 600 | SemiBold | 小标题 |
| 700 | Bold | 标题 |

## 检查规则

### 规则 1：字体族必须在规范列表中

```
✅ 正确: Inter, Roboto, $--font-primary
❌ 错误: Arial, Times New Roman (如果不在规范中)
```

### 规则 2：字号必须使用规范值

```
✅ 正确: 12px, 14px, 16px, 18px, 24px, 32px
❌ 错误: 13px, 15px, 17px (非标准值)
```

### 规则 3：字重必须使用规范值

```
✅ 正确: 400, 500, 600, 700
❌ 错误: 450, 550 (非标准值)
```

### 规则 4：优先使用变量

```
✅ 推荐: fontFamily: "$--font-primary"
⚠️ 可接受: fontFamily: "Inter" (如果等于变量值)
```

## 排版层级

确保排版层级清晰：

```
H1 (32-48px, 700) - 页面标题
  └── H2 (24px, 600) - 区块标题
        └── H3 (18px, 600) - 小标题
              └── Body (16px, 400) - 正文
                    └── Caption (14px, 400) - 辅助文字
                          └── Small (12px, 400) - 小字
```

## 常见问题

### 问题 1：使用了非规范字体

```
规范: Inter, Roboto
实际: Arial

解决: 替换为 Inter 或 $--font-primary
```

### 问题 2：字号不在规范阶梯中

```
规范阶梯: 12, 14, 16, 18, 24, 32
实际: 15px

解决: 修正为 14px 或 16px (选择最接近的)
```

### 问题 3：字重不标准

```
规范: 400, 500, 600, 700
实际: 450

解决: 修正为 400 或 500
```

## 修正方法

使用 `replace_all_matching_properties` 批量修正字体属性：

```
mcp__pencil__replace_all_matching_properties(
  filePath: "文件路径",
  parents: ["根节点ID"],
  properties: {
    fontFamily: [
      { from: "Arial", to: "$--font-primary" },
      { from: "Helvetica", to: "$--font-secondary" }
    ],
    fontSize: [
      { from: 15, to: 14 },
      { from: 17, to: 16 }
    ],
    fontWeight: [
      { from: "450", to: "400" },
      { from: "550", to: "600" }
    ]
  }
)
```

## 行高建议

虽然行高不在直接检查范围内，但建议遵循：

| 字号 | 推荐行高 | 比例 |
|------|----------|------|
| 12px | 16px | 1.33 |
| 14px | 20px | 1.43 |
| 16px | 24px | 1.5 |
| 18px | 28px | 1.56 |
| 24px | 32px | 1.33 |
| 32px | 40px | 1.25 |
