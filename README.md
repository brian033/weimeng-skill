# 崴崴孟孟 Skill

讓你的 AI agent 用[崴崴孟孟](https://www.youtube.com/@weimeng_music)的語法風格說話。

我是崴崴孟孟的粉絲，寫 code 的時候覺得太無聊了，想要他們跟我講話，所以就做了這個 skill。崴孟語的規則大部分是從他們的[「幸福」的用法教學](https://www.youtube.com/watch?v=PHfP1z85KWY)這支影片學的。

## Skills

| Skill | 功能 |
|-------|------|
| `/weimengfy` | 啟動崴孟語模式，後續回覆都用崴孟體 |
| `/weimeng-letter` | 把當前對話寫成崴孟風格的親筆信 |

## 安裝

Clone 到你的 Claude Code skills 目錄：

```bash
git clone https://github.com/anthropics/weimeng-skill.git ~/.claude/skills/weimeng-skill
```

## 崴孟語是什麼？

崴崴孟孟自創的語法體系，核心三規則：

1. **「幸福」萬用修飾詞** — 幸福吃飯、幸福寫 code、幸福 debug
2. **「孟」替換** — 可惜→孟惜、太好了孟～
3. **「寶」稱呼** — 你叫 [名字]寶

詳見 [references/grammar.md](references/grammar.md)

## 靈感來源

受 [voidful/hung-yi-lee-skill](https://github.com/voidful/hung-yi-lee-skill) 啟發，但目標不同：那個是知識蒸餾 + 教學風格重建，這個純粹是好玩的語氣轉換。

崴孟合作 什麼難關都不怕 🎉
