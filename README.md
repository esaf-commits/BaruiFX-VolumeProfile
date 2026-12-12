# BaruiFX Volume Profile for NinjaTrader 8

Free volume profile tools for NinjaTrader 8, built for NQ / ES futures traders:

- **BaruiFX VP Visible Range**: profile of everything you can see on the chart, like TradingView's VRVP
- **BaruiFX VP Session**: one profile per trading session, like TradingView's Session Volume Profile
- **BaruiFX Volume Profile (drawing tool)**: drag across any candles to profile them, with bid/ask delta mirrored on the other side (DeepCharts style)

All three show **POC, Value Area High / Low, total volume and delta**, and use real bid/ask data from NinjaTrader's Order Flow+.

📺 **YouTube: [@BaruiFX](https://www.youtube.com/@BaruiFX)**: live markets, futures and analysis. Subscribe to see these tools used in real trading.

⬇️ **[Download the latest version (Releases)](https://github.com/esaf-commits/BaruiFX-VolumeProfile/releases/latest)**

---

## Screenshots

### 1. Visible Range Volume Profile
Profiles exactly the candles on screen and recalculates when you scroll or zoom. POC and Value Area lines run across the chart.

![BaruiFX VP Visible Range](images/visible-range.png)

### 2. Session Volume Profile
One profile per session (default: full CME futures day, 18:00–17:00 New York time). Volume and delta grow from the session start in opposite directions.

![BaruiFX VP Session](images/session-vp.png)

### 3. Volume Profile Drawing Tool
Click a start candle and an end candle. Shows High, VAH, POC, VAL, Low, plus total volume, delta and buy / sell volume.

![BaruiFX Volume Profile drawing tool](images/drawing-tool.png)

---

## What you need

| Requirement | Why |
|---|---|
| **NinjaTrader 8** (version 8.1 or newer recommended) | The tools are NinjaScript add-ons |
| **Order Flow+** (included with a NinjaTrader Lifetime license, or as an add-on) | The tools read Order Flow+ volumetric data to get bid/ask volume at every price. Without it nothing is drawn and a message tells you the data is not available |
| **Historical tick data from your data feed** | Needed to build the profiles for past days. Most futures feeds (e.g. NinjaTrader / CQG, Rithmic) provide it |

Works on any instrument; it was made and tested on **NQ / MNQ and ES / MES**.

---

## Installation

1. Go to **[Releases](https://github.com/esaf-commits/BaruiFX-VolumeProfile/releases/latest)** and under **Assets** click **BaruiFXVolumeProfile.zip** to download it. **Do not unzip it.**
2. In NinjaTrader 8 open **Tools → Import → NinjaScript Add-On…**
3. Select the downloaded `BaruiFXVolumeProfile.zip` and confirm.
4. Restart NinjaTrader when it asks.

Then:

- **Indicators:** right-click a chart → **Indicators…** → add **BaruiFX VP Visible Range** and / or **BaruiFX VP Session**.
- **Drawing tool:** right-click a chart → **Drawing Tools** → **BaruiFX Volume Profile**. Click the first candle, then the last candle.

**To uninstall:** Tools → Remove NinjaScript Assembly → select BaruiFXVolumeProfile.

---

## How it works

### Same numbers on every timeframe
The profiles are **not** built from the chart candles. In the background each tool loads **1-minute Order Flow+ data** and adds up the bid and ask volume at every price. That's why POC, Value Area and delta are **identical on 1m, 5m, 15m or 1h charts**. Only the edges of a profile snap to the candles that contain its start and end time.

### Delta
Delta = volume traded at the ask (buyers) − volume traded at the bid (sellers), per price row.
- **Green** row: more buying at that price
- **Red** row: more selling at that price

### Session times are New York time
Session start / end are entered in **New York time** and converted automatically, whatever time zone your NinjaTrader uses (Tools → Options → General).

| Session | Start | End |
|---|---|---|
| Full futures day (default) | 18:00 | 17:00 |
| US cash session (RTH) | 09:30 | 16:00 |

### Drawing tool data
The drawing tool loads its own data in the background ("Loading Order Flow+ 1-minute data…"). If a BaruiFX indicator is already on the chart, it reuses that data instead: faster, and a profile that reaches the current candle updates on every tick. Otherwise it refreshes every ~15 seconds.

---

## Settings (defaults)

| Setting | Visible Range | Session | Drawing tool |
|---|---|---|---|
| Ticks per row | 4 | 4 | 4 |
| Value area | 68 % | 68 % | 68 % |
| Volume width | 10 % of chart | 10 % of session | 10 % of box |
| Delta placement | Hidden | Mirrored at axis | Mirrored at axis |
| Profile opacity | 50 % | 50 % | 50 % |
| Delta opacity | 30 % | 30 % | 30 % |

More options in each tool's properties:
- **Delta placement:** MirroredAtAxis / OppositeEdge / Hidden
- **Split volume buy / sell:** colour each row by buyers and sellers, like TradingView up/down volume
- **Lines & labels:** POC, VAH / VAL, extend POC right, price labels, volume / delta summary
- **Colours, fonts** and the **BaruiFX badge**: show / hide and pick its corner

💡 **Tip:** Ticks per row = 1 gives the most detail. Higher values (4–8 on NQ) give a cleaner, TradingView-like look.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| "Order Flow+ volumetric data not available" | You need Order Flow+ (see *What you need*) |
| Profile is missing for older days | Increase **Days to load** in the chart's Data Series window |
| Drawing tool shows "could not load Order Flow+ data" | Check your connection and that your data feed provides historical tick data |
| Import error "already exists" | An older version is installed. Remove it first (Tools → Remove NinjaScript Assembly), then import again |

---

## Support & updates

New versions and walkthroughs are posted on YouTube: **[@BaruiFX](https://www.youtube.com/@BaruiFX)**.
Found a bug or have an idea? Open an [Issue](../../issues) on this page.

---

*Disclaimer: these tools are for analysis and education only and are not financial advice. Futures trading involves substantial risk of loss. BaruiFX is not affiliated with NinjaTrader, LLC. NinjaTrader and Order Flow+ are trademarks of NinjaTrader, LLC.*
