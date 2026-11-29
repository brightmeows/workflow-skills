# grilling 维护理由

技能 `skills/grilling/SKILL.md` 翻译自 mattpocock/skills 的 `skills/productivity/grilling/SKILL.md`。本文记录本地版与上游的有意差异及裁决，不进入技能正文。

上游：<https://github.com/mattpocock/skills/blob/main/skills/productivity/grilling/SKILL.md>

## 有意差异

- 逐题编号：不采用。维护者明确删去上游的编号要求，保持本地版的自由提问形式；后续同步上游时不要补回。
- 记录缓存：开工前读取 `~/.cache/grilling/<workspace-name>/` 下与本议题相关的记录，`~/.cache/grilling/` 根目录的旧记录也一并看；既有记录仅作参考，需在本轮重新确认。收尾固定写入 `~/.cache/grilling/<workspace-name>/<YYYYMMDD>-<主题-slug>.md`，不再询问路径。
- 事实来源：不限于本地环境，也包括互联网等其他渠道；查到的内容先验证真实性与时效性。
- 收尾：列出敲定决策供用户核对，同一条消息询问是否开始实施。

## 否决记录

- 把既有记录里的敲定决策当作既定前提：否决。旧记录只是参考，是否沿用由本轮盘问重新确认。
