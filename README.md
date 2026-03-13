# PPT 排版修复 Skill

让 [Codex CLI](https://github.com/openai/codex) 全自动修复 PowerPoint 排版问题：字体统一、元素对齐、格式一致性、颜色锁定。

基于 [Anthropic PPTX Skill](https://github.com/anthropics/skills) 的 unpack → 编辑 XML → pack 逻辑。

## 快速开始

```bash
# 1. 克隆到项目目录
git clone https://github.com/YOUR_USERNAME/pptx-repair-skill.git
cd pptx-repair-skill

# 2. 放入待修复的 PPT
cp /path/to/your/presentation.pptx .

# 3. 用 Codex 修复
codex "修复 presentation.pptx 的排版问题"
```

Codex 会自动：
1. 首次运行时从 `anthropics/skills` 拉取所需脚本并安装依赖
2. 备份原文件
3. 解包 → 分析 → 修复 XML → 重新打包
4. 输出修复报告

## 修复能力

| 类别 | 说明 |
|------|------|
| 字体统一 | 检测并统一中文/西文字体到主题字体或最高频字体 |
| 对齐修复 | 同类 shape 左边距对齐，垂直间距均匀化 |
| 格式统一 | 同级标题字号统一，项目符号样式统一，行距统一 |
| 颜色锁定 | 硬编码颜色替换为最接近的主题色 |

## 灵活用法

```bash
# 只分析不修复
codex "分析 report.pptx 的排版问题，不要修改"

# 只修复字体
codex "只修复 report.pptx 的字体问题"

# 指定目标字体
codex "把 report.pptx 的所有中文字体换成黑体"
```

## 前置条件

- Python 3.8+
- Git（用于首次拉取脚本）
- Codex CLI

依赖包（首次运行自动安装）：
- `markitdown[pptx]`
- `Pillow`
- `defusedxml`
- `lxml`

## 文件结构

```
pptx-repair-skill/
├── AGENTS.md           ← Codex 读取的指令文件
├── README.md           ← 本文件
├── scripts/            ← 首次运行自动从 anthropics/skills 拉取
├── *_backup.pptx       ← 修复时自动创建的备份
└── *_fixed.pptx        ← 修复后的输出文件
```

## 工作原理

PPT 文件（`.pptx`）本质是 ZIP 包，内含 Office Open XML 文件。本 Skill 的流程：

1. **解包**：将 `.pptx` 解压为 XML 文件目录
2. **分析**：逐页读取 slide XML，检测字体/对齐/格式/颜色问题
3. **修复**：直接编辑 XML 节点，修正不一致项
4. **打包**：将修复后的 XML 重新打包为 `.pptx`

所有修改都基于 OOXML 规范，不依赖 PowerPoint 应用程序。

## License

MIT
