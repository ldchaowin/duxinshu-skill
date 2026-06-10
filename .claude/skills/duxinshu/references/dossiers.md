# Person Dossiers

Use this reference only when the user agrees to create or update a dossier.

## Consent Rule

Never create or update a dossier without explicit user confirmation.

Good confirmations:

- "建立档案"
- "可以，建一个"
- "保存到她的档案"
- "更新这个人的档案"

Not enough:

- User merely provides a new message.
- User asks for analysis.
- User says "以后再说".

## Privacy And Safety

Dossiers may include:

- User-provided relationship context.
- Messages or summaries the user directly received.
- User-described events.
- Analysis summaries.
- Risk level and hypotheses.
- Verification history.
- Relationship trend tags: positive signal, negative signal, red-line signal, watch signal, or record-only.

Dossiers must not include:

- Illegally obtained chats, emails, account data, location data, device data, or private records.
- Instructions for surveillance, stalking, harassment, coercion, or manipulation.
- Unnecessary sensitive details.

Prefer aliases:

- "A"
- "相亲对象-01"
- "前同事-X"
- "客户-B"

## Directory Structure

Default:

```text
duxinshu-dossiers/
├── index.md
└── people/
    └── YYYY-MM-DD_alias.md
```

Create `duxinshu-dossiers/index.md` if missing.

## Index Template

```markdown
# 读心术观察档案索引

> 只记录用户确认保存的信息与分析摘要。不要记录非法获取、侵犯隐私或用于骚扰跟踪的信息。

| 档案 | 关系 | 场景 | 当前风险 | 最近更新 | 文件 |
|---|---|---|---|---|---|
| ... | ... | 恋爱/职场/商务/家庭/朋友/其他 | 低/中/高 | YYYY-MM-DD | people/...md |
```

## Dossier Template

```markdown
# 读心术观察档案：代号/称呼

## 基本信息

- 档案代号：
- 与用户关系：
- 场景类型：恋爱/职场/商务/家庭/朋友/其他
- 创建日期：
- 最近更新：
- 隐私说明：仅记录用户确认保存的信息与分析，不记录非法获取或侵犯隐私的内容。

## 当前总体判断

- 当前风险等级：低/中/高
- 当前关系趋势：改善/稳定/恶化/混乱不清
- 当前最可能意图：
- 当前最需要防范的风险：
- 当前建议策略：

## 已知事实

- ...

## 互动时间线

| 日期 | 事件 | 对方行为 | 用户反应 | 事件标记 | 分析备注 |
|---|---|---|---|---|---|
| ... | ... | ... | ... | 正向/负向/红线/待观察/只记录 | ... |

## 关系趋势

### 正向信号

- ...

### 负向信号

- ...

### 红线信号

- ...

### 待观察信号

- ...

### 只记录不标记

- ...

## 当前趋势复盘

- 最近 30 天：
- 主要改善：
- 主要风险：
- 是否出现重复模式：
- 当前建议：

## 反复出现的模式

- ...

## 意图假设历史

| 日期 | 假设 | 当时可信度 | 后续验证状态 |
|---|---|---|---|
| ... | ... | 低/中/高 | 未验证/增强/减弱/推翻 |

## 行为画像

| 维度 | 当前倾向 | 证据强度 | 证据 |
|---|---|---|---|
| 诚信度 | ... | 弱/中/强 | ... |
| 责任感 | ... | 弱/中/强 | ... |
| 边界感 | ... | 弱/中/强 | ... |
| 互惠性 | ... | 弱/中/强 | ... |

## 风险信号

- ...

## 保护边界

- 用户不应继续暴露的东西：
- 建议坚持的边界：
- 需要保留的证据：

## 下一步验证问题

- ...

## 更新记录

| 日期 | 更新内容 | 是否改变判断 |
|---|---|---|
| ... | ... | ... |
```

## Update Workflow

When the user agrees to update:

1. Read the relevant dossier if available.
2. Extract new facts from the latest material.
3. Ask whether the event should be tagged as positive signal, negative signal, red-line signal, watch signal, or record-only.
4. Append to the timeline with the selected tag.
5. Add the event to the matching relationship trend section.
6. Compare new facts against prior hypotheses.
7. Mark hypotheses as enhanced, weakened, overturned, or still unverified.
8. Update current risk level only if evidence justifies it.
9. Update qualitative trend: improving, stable, worsening, or mixed/unclear.
10. Add next verification question.
11. Save only after the user confirms the update.

## Trend Tag Rules

Do not use numeric points, friendship quotas, or 0-100 relationship scores.

Use qualitative tags:

- 正向信号：提升可靠性、互惠性、责任感、边界感或真实投入的行为。
- 负向信号：削弱信任，体现回避、索取、低行动成本、不一致或边界施压的行为。
- 红线信号：涉及安全、诈骗、胁迫、暴力、威胁、性骚扰、隐私侵犯或重大边界破坏。红线不应被历史正向表现抵消。
- 待观察信号：暂时模糊，值得继续观察，但证据不足以判断。
- 只记录不标记：事实需要保存，但暂不解释。

Ask the user before tagging:

```markdown
这件事要不要记入档案？可以标记为：

- 正向信号
- 负向信号
- 红线信号
- 待观察信号
- 只记录不标记
- 暂不记录
```

If the user is unsure, recommend a tag but ask for confirmation before saving.

## Update Summary To Show User

Before saving, show:

```markdown
我准备这样更新档案：

- 新增事件：
- 事件标记：
- 被增强的判断：
- 被削弱或推翻的判断：
- 风险等级是否变化：
- 关系趋势是否变化：
- 下一步观察点：

确认保存吗？
```
