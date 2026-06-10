# Codex 安装说明

本项目的 Codex 版 skill 位于：

```text
skills/duxinshu/
```

安装到 Codex 全局 skills 目录时，将整个目录复制到：

```text
$CODEX_HOME/skills/duxinshu/
```

如果没有设置 `CODEX_HOME`，通常是：

```text
~/.codex/skills/duxinshu/
```

最终结构应为：

```text
~/.codex/skills/duxinshu/
├── SKILL.md
└── references/
    ├── dossiers.md
    ├── scenarios.md
    ├── risk-signals.md
    └── output-templates.md
```

触发方式示例：

```text
使用读心术分析这段聊天，对方真实意图是什么？
```

或：

```text
用读心术看一下这个人是不是在利用我。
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
