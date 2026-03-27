[English](./README.md) | **中文**

# Knowledge to Course

一个 Claude Code 技能，将知识文档（Markdown、PDF、TXT、HTML）转换为交互式单页 HTML 课程。

> **基于** **[codebase-to-course](https://github.com/zarazhangrui/codebase-to-course)** 修改 — 适配于非技术类知识文档，而非源代码。

## 使用方式

这是一个 Claude Code 技能。通过让 Claude 转换文档来使用：

```
将 ./path/to/document.pdf 转换成交互式课程。
保存为 ./document-course.html
```

## 支持的格式

| 格式      | 处理策略                                       |
| ------- | ------------------------------------------ |
| `.md`   | 正则和逐行解析。识别 frontmatter、标题、代码块、表格、列表        |
| `.pdf`  | 使用 `pdftotext` 命令行工具。如不可用则回退为 UTF-8 读取     |
| `.html` | 正则或简单 DOM 解析。提取 `<article>`、`<main>`、标题、段落 |
| `.txt`  | 通过空行、短横线、数字列表检测结构                          |

## 课程设计

生成的课程根据内容复杂度自动划分为 **5-8 个模块**：

### 每个模块包含

1. **英雄区** — 主要概念 + 一句话说明重要性
2. **核心定义界面** — 先隐喻，后现实
3. **子概念界面** — 细节、示例、关系
4. **关键知识点测验** — 每个模块至少一道测验题

## Knowledge to Course 与 Codebase to Course 的区别

| Codebase-to-Course | Knowledge-to-Course |
| ------------------ | ------------------- |
| 动画数据流图             | 概念图和关系图             |
| 代码角色（组件/函数）        | 关键概念和术语作为"角色"       |
| 数据流动画              | 时间线、因果链             |
| 代码逐行翻译             | 概念通俗解释              |
| 技术受众               | 非技术学习者              |
| 无需术语表              | 大量术语提示系统            |

## 输出文件特点

生成的 **单文件 HTML** 具有以下特性：

- 唯一外部依赖：Google Fonts CDN
- CSS `scroll-snap-type: y proximity` 实现滚动导航
- `position: fixed` 术语提示（永不被 overflow 裁剪）
- 所有内容使用 `white-space: pre-wrap` — 无水平滚动条
- 源内容完整保留（从不修改）
- 测验答错时的解释也会教授新知识

## 项目结构

```
knowledge-to-course/
├── skill.md                          # 主技能定义
└── references/
    ├── design-system.md              # 完整 CSS 设计令牌
    ├── document-extraction.md         # 各格式解析策略
    └── interactive-elements.md       # 所有交互元素模式
```

## 许可证

MIT License — 基于 [codebase-to-course](https://github.com/zarazhangrui/codebase-to-course) by [zarazhangrui](https://github.com/zarazhangrui)。
