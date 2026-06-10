# Claude Code 安装说明

Claude Code 项目级 skill 已生成在：

```text
.claude/skills/duxinshu/
```

最终结构：

```text
.claude/skills/duxinshu/
├── SKILL.md
└── references/
    ├── dossiers.md
    ├── scenarios.md
    ├── risk-signals.md
    └── output-templates.md
```

触发方式示例：

```text
使用读心术分析这段对话。
```

或：

```text
用读心术判断她这次回复背后的真实意图。
```

## 观察档案

v0.4 支持长期观察档案和关系趋势标签。只有用户明确确认后，才会创建或更新档案。

默认档案目录：

```text
duxinshu-dossiers/
├── index.md
└── people/
    └── YYYY-MM-DD_alias.md
```

后续可以这样使用：

```text
更新一下她的档案：她今天又发了这些话……
```

更新档案时可以标记事件：

```text
正向信号 / 负向信号 / 红线信号 / 待观察信号 / 只记录不标记
```

本 skill 不使用“友谊额度”或数字分。
