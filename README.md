# xhs-event-copy

输入活动名称、嘉宾、时间、地点四个字段，输出可直接发布的小红书活动文案。

## 用法

在 WorkBuddy / Claude Code 里把本目录放进 skills 目录（`~/.workbuddy/skills/xhs-event-copy`），然后输入：

```
活动名称：百花迎春晚会
嘉宾：李云霄
时间：一月底
地点：北京
```

触发后输出：主推版正文 + 备选风格版 + 3 个备选标题 + 话题标签，并存一份 `{活动名}-{嘉宾}-小红书文案.md`。

## 结构

- `SKILL.md` — 触发描述、输出骨架、写作规则
- `references/examples.md` — 样例库（首映礼 / 晚会 / 对照反例）
