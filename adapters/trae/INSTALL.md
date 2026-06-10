# Trae 安装说明

Trae 版本同时提供两种入口。

项目规则已生成在：

```text
.trae/rules/project_rules.md
```

同时也复制了一份到兼容路径：

```text
.trae/project_rules.md
```

项目级 skill 已生成在：

```text
.trae/skills/duxinshu/
```

`project_rules.md` 把「读心术」的核心行为写成项目规则；`.trae/skills/duxinshu/` 保留完整 `SKILL.md` 和 references，适合支持 skill 目录的 Trae 工作流。不同 Trae 版本或社区模板对规则路径有差异，所以这里保留两个 project rules 路径。

完整 skill 结构：

```text
.trae/skills/duxinshu/
├── SKILL.md
└── references/
    ├── dossiers.md
    ├── scenarios.md
    ├── risk-signals.md
    └── output-templates.md
```

触发方式示例：

```text
用读心术分析这段聊天。
```

或：

```text
按项目规则判断这个人的真实意图和风险等级。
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
