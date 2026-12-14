# 中文科学口播

把论文、活动记录和零散资料变成能直接读的中文口播。也可以修改现成稿、控制时长、拆成系列，或校对自动转写和字幕。

## 快速开始

在支持 Agent Skills 的工具里载入本仓库，入口为 [SKILL.md](SKILL.md)。使用时把材料和交付要求附在指令后面。

> 用 `$science-spoken-writer` 把这份活动材料写成一条约 60 秒的口播，面向高中生，语气自然，避免营销。需要核实的数字放在稿外。

> 只校订这份 SRT 的同音错字。保留时间轴和分行，不能确认的数字维持原文，并列出位置。

## 本地检查转写

需要 Python 3.8 或以上。扫描脚本逐条输出候选的位置、上下文和处理建议，供回看原稿。

```bash
python3 scripts/scan_asr.py --limit 30 subtitles.srt
python3 scripts/scan_asr.py transcript.txt subtitles.vtt
```

[口播结构与原创示例](references/writing.md) · [转写复核与扫描说明](references/transcript-review.md)
