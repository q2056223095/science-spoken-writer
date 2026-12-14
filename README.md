# 中文文案写作 Skill

给一个主题、一段素材或一版草稿，就能请 AI 起稿、改稿、拟标题、压篇幅或改成适合发布的平台版本。适合公众号、社交图文、活动和课程文案、科学传播及短视频口播。

## 写文案时怎么调用

在支持 Agent Skills 的工具中载入本仓库，入口为 [SKILL.md](SKILL.md)。加载后，可以直接描述任务，也可以在指令里写 `$science-spoken-writer` 明确调用。把已有素材附在同一条指令里。

| 手上有什么 | 可以直接这样说 |
|---|---|
| 一个主题 | 用 `$science-spoken-writer` 写一篇面向高中生的科普短文，讲讲同一张图为什么会有不同的计数结果。 |
| 一组素材 | 用 `$science-spoken-writer` 把下面的活动记录写成一篇公众号回顾。开头从现场细节进入，无营销引导。 |
| 一版草稿 | 用 `$science-spoken-writer` 把这篇稿的开头改得自然一点，保留事实和后面各段。 |
| 一篇待分发的稿 | 用 `$science-spoken-writer` 把这篇文章改成小红书图文和一条 60 秒口播，两版分别交付。 |

指定读者、渠道、字数或语气后，稿件会按这些要求调整。写作任务默认先交文案，关键待核事实放在稿外。

[图文与改稿示例](references/copywriting.md) · [口播写作参考](references/writing.md)

## 转写校对

素材来自录音或字幕时，也可使用内置候选扫描。脚本需要 Python 3.8 或以上，输出位置、上下文与处理建议，供人工复核。

```bash
python3 scripts/scan_asr.py --limit 30 subtitles.srt
```

[转写复核与扫描说明](references/transcript-review.md)
