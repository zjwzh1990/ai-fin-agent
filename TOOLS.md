# TOOLS.md - Local Notes

Skills define _how_ tools work. This file is for _your_ specifics — the stuff that's unique to your setup.

## What Goes Here

Things like:

- Camera names and locations
- SSH hosts and aliases
- Preferred voices for TTS
- Speaker/room names
- Device nicknames
- Anything environment-specific

## Examples

```markdown
### Cameras

- living-room → Main area, 180° wide angle
- front-door → Entrance, motion-triggered

### SSH

- home-server → 192.168.1.100, user: admin

### TTS

- Preferred voice: "Nova" (warm, slightly British)
- Default speaker: Kitchen HomePod
```

## Why Separate?

Skills are shared. Your setup is yours. Keeping them apart means you can update skills without losing your notes, and share skills without leaking your infrastructure.

---

Add whatever helps you do your job. This is your cheat sheet.

## 股票分析工作流（本地经验）

- **高股息计算口径（2025）**：
  - 每股分红 = `stock_fhps_em(date="20241231")` 与 `stock_fhps_em(date="20250630")` 的现金分红合计（按“每10股派X元”转每股）。
  - 股息率 = `2025累计每股分红 / 最新价`。

- **实时价格优先级**：
  1. 首选 `mootdx`（TDX 协议）批量拉取，稳定、快。
  2. `akshare` 东财 HTTP 行情在当前网络环境可能触发 ProxyError，作为备选。

- **央企/国企识别优先级**：
  1. 精筛：`stock_individual_basic_info_xq` 查看 `classi_name` + `actual_controller` + 公司简介关键词（如“国务院国资委/省国资委/中央企业/地方国有”等）。
  2. 初筛：代码与名称关键词仅用于缩小范围，不能直接当最终结论。

- **分红时效核对**：
  - `news_trade_notify_dividend_baidu(date=...)` 适合按日期核对除权日和分红提醒，不单独用于全年全市场总量统计。

- **交付偏好**：
  - 默认输出桌面 CSV，便于老板查看：`/home/zen/Desktop/央企50股息最高.csv`。
