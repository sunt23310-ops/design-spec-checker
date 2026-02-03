# Design Spec Checker

一个 Claude Code Skill，用于自动校对设计规范并生成符合标准的新设计页面。

## 功能

- **提取设计规范**: 从标准页面自动提取颜色、字体、间距等设计规范
- **对比差异**: 自动对比目标页面与标准规范的差异
- **自动修正**: 复制目标页面并修正为符合规范，生成新页面作为对比
- **截图验证**: 自动生成修正前后的对比截图

## 工作流程

```
用户选择标准页面 → 输入目标页面名称 → 自动生成校对后的新页面
```

1. 在 Pencil 编辑器中打开 .pen 文件
2. 选择一个页面作为设计规范标准
3. 调用 `/design-spec-checker`
4. 输入要校对的目标页面名称
5. 自动生成 "页面名称-已校对" 的新页面

## 安装

### 方法 1: Clone 仓库

```bash
# Clone 到 skills 目录
git clone https://github.com/YOUR_USERNAME/design-spec-checker.git ~/.agents/skills/design-spec-checker

# 创建符号链接
ln -s ~/.agents/skills/design-spec-checker ~/.claude/skills/design-spec-checker
```

### 方法 2: 手动安装

1. 下载此仓库
2. 将文件夹复制到 `~/.agents/skills/design-spec-checker`
3. 创建符号链接: `ln -s ~/.agents/skills/design-spec-checker ~/.claude/skills/design-spec-checker`

## 文件结构

```
design-spec-checker/
├── SKILL.md                    # 主入口文件
├── README.md                   # 说明文档
└── rules/
    ├── extract-spec.md         # 提取设计规范
    ├── compare-design.md       # 对比设计差异
    ├── auto-fix.md             # 自动修正生成新页面
    ├── color-spec.md           # 颜色规范检查
    ├── typography-spec.md      # 字体排版规范
    ├── spacing-spec.md         # 间距规范检查
    └── component-spec.md       # 组件规范检查
```

## 检查的设计属性

| 属性类型 | 说明 |
|----------|------|
| fillColor | 填充颜色 |
| textColor | 文字颜色 |
| strokeColor | 描边颜色 |
| strokeThickness | 描边粗细 |
| cornerRadius | 圆角 |
| padding | 内边距 |
| gap | 间隙 |
| fontSize | 字号 |
| fontFamily | 字体族 |
| fontWeight | 字重 |

## 依赖

- Claude Code CLI
- Pencil MCP Server

## 示例

**用户**: `/design-spec-checker`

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

## License

MIT
