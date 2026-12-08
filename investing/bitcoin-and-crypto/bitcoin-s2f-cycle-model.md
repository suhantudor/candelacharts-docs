---
icon: btc
---

# Bitcoin S2F Cycle Model

{% hint style="info" %}
Available on:<a href="https://www.candelacharts.com/algorithms" class="button secondary small" data-icon="chart-scatter-bubble">CandelaCharts</a>
{% endhint %}

> Anchor Bitcoin's 4-year halving issuance schedule directly onto price structure with guarded cycle peaks and bottoms, extended Accumulation/Distribution zones, duration symmetry pills, and a phase-colored logistic S-curve projection.

<figure><img src="../../.gitbook/assets/docs-bitcoin-s2f-cycle-model-001.png" alt=""><figcaption></figcaption></figure>

### Introduction

Bitcoin trades in multi-year macro waves shaped by its programmatic supply issuance schedule, yet raw price charts give little visual context for where the market stands inside each four-year halving epoch. Without structural cycle anchors, short-term rallies get mistaken for late-cycle blow-offs, and multi-month bear market bottoms feel endless without historical time symmetry.

The **CandelaCharts – Bitcoin S2F Cycle Model** maps Bitcoin's halving schedule (`50 → 25 → 12.5 → 6.25 → 3.125 → 1.5625 BTC`) directly onto your chart. It automatically detects post-halving cycle tops and bear market bottoms, shades full-height **Distribution** and **Accumulation** zones, frames accumulation floors with target boxes, measures exact elapsed weeks and days across every cycle leg, and projects a smooth phase-colored **logistic S-curve** toward the next post-halving peak.

Built for **Bitcoin position traders, long-term crypto investors, and macro cycle analysts**, it pairs clean on-chart structural overlays with a compact **BTC S2F CYCLE** dashboard and confirmed bar-close alerts.

{% hint style="info" %}
**TL;DR:** **Red** shaded columns (`DISTRIBUTION`) mark post-halving cycle peaks (`TOP Mon YYYY`), **Teal** shaded columns (`ACCUMULATION`) and outlined floor boxes mark cycle bottoms (`Mon YYYY` / `MON YYYY BOT`), **Blue** pill arrows track exact bear and bull leg durations (`Xw, X,XXXd`), and the dashed multi-color **S-curve** projects forward to the next cycle target (`YYYY PROJ $Price`).
{% endhint %}

### How It Works

**CandelaCharts – Bitcoin S2F Cycle Model** tracks Bitcoin's 4-year halving epochs (`2012`, `2016`, `2020`, `2024`, `2028`, `2032`) alongside programmatic circulating stock and annual issuance flow (`S2F Ratio`). Each epoch uses guarded search windows so pre-halving rallies never overwrite true cycle tops:

* **Guarded Cycle Top Window (`[H + 180d, H + 730d]`):** Searches strictly between 6 and 24 months after each halving to register the epoch's cycle high (`top_price`, `top_time`).
* **Bear Bottom Window:** Begins strictly after `top_time` up to `min(H + 1180d, Next Halving - 210d)`, confirming a bottom once at least **Min Bear Days** (default `150` days) have elapsed—or at least `90` days with a `>= 35%` drawdown.
* **Canonical Short-Chart Seeding:** When **Seed Prior Tops on Short Charts** is enabled on newer exchange or perpetual feeds whose history starts after an earlier cycle top, canonical historical BTC peaks (`2013`, `2017`, `2021`) are seeded so duration arrows and regressions remain accurate.
* **Forward Projection Modes:** Choose between **Power-Law Tops (Auto)** (log-log OLS regression with diminishing-slope damping over recent cycle peaks), **Diminishing Multiple** (decayed peak-to-peak growth), **S2F Scarcity Model** (programmatic Stock-to-Flow valuation at the projected peak date), or **Custom Target**.

#### Reading the Indicator

Combine the on-chart structural overlays with the **BTC S2F CYCLE** dashboard:

| Visual / Dashboard Element                    | Display / Colors                                                                         | How to Read It                                                                                                                                                  |
| --------------------------------------------- | ---------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Halving Vertical Lines**                    | Dashed **Blue** (past) / **Teal** (future) lines + `HALVING`                             | Marks historical and estimated future halvings with block-subsidy cut tooltips (`6.25 → 3.125 BTC`, etc.)                                                       |
| **Accumulation & Distribution Zones**         | Full-height **Red** (`DISTRIBUTION`) & **Teal** (`ACCUMULATION`) fills + centerlines     | Highlights \~6-month structural windows (`± Zone Half-Width (d)`) around confirmed tops and bottoms without distorting price scale                              |
| **Bottom Target Boxes**                       | Outlined **Teal** rectangles + `Mon YYYY` / `MON YYYY BOT`                               | Frames each cycle's accumulation floor (`0.84×` to `1.48×` bottom low); active ongoing bottoms display uppercase `BOT`                                          |
| **Cycle Duration Arrows & Pills**             | **Gray** horizontal arrows + **Blue** `Xw, X,XXXd` badges                                | Measures exact calendar duration for every Top→Bottom bear leg, Bottom→Top bull leg, and active Bottom→Projection leg (`→ Mon YYYY`)                            |
| **Forward Logistic S-Curve**                  | Multi-color dashed curve + **Teal** `YYYY PROJ $Price` badge                             | Log-space S-curve from current price to `Target Halving + Top Offset Post-Halving`, colored continuously across the 8-stop halving phase spectrum               |
| **Optional Candle Coloring & S2F Fair Value** | Phase-colored candles / **Orange** step-free S2F curve                                   | Mirrors the halving-clock phase onto price bars (`Color Chart Candles by Phase`) or overlays programmatic S2F valuation (`Show S2F Fair Value Curve`)           |
| **Dashboard (`BTC S2F CYCLE`)**               | `Cycle Phase`, `Halving Clock`, `S2F Ratio`, `Last Cycle Top`, `Active Leg`, `NEXT PROJ` | Summarizes current epoch & block reward, elapsed/remaining halving days (`+Xd / -Yd`), live Stock-to-Flow ratio & mined supply, and the active leg & projection |

All timing windows, projection algorithms, individual visual toggles, colors, and **Dashboard** placement (default `Middle Right`) are customizable across the `General`, `Cycle`, `Projection`, `Components`, `Styling`, and `Dashboard` input groups.

### Features

* **Extended Vertical Phase Zones (`linefill`):** Shades historical and future **Accumulation** and **Distribution** windows across full chart height with centerlines and header tags without resizing or flattening price candles.
* **Guarded Post-Halving Peak & Bottom Engine:** Prevents pre-halving highs from overwriting cycle tops and validates bear lows only after meaningful time and drawdown criteria are met.
* **Bottom Accumulation Boxes:** Outlines cycle accumulation floors with log-proportional rectangles and automatic historical (`Dec 2018`, `Nov 2022`) versus active (`BOT`) tags.
* **Bear, Bull & Projected Duration Symmetry:** Displays exact week and day counts (`Xw, X,XXXd`) across every completed cycle leg plus the live projected leg to the next cycle peak.
* **Four-Mode Logistic S-Curve Projection:** Models the forward path in log-price space colored seamlessly along the 4-year halving clock using `Power-Law Tops (Auto)`, `Diminishing Multiple`, `S2F Scarcity Model`, or `Custom Target`.
* **BTC S2F CYCLE HUD & Optional Overlays:** Includes a clean high-contrast summary table alongside optional **Color Chart Candles by Phase**, **Current Price Reference Line**, and **Show S2F Fair Value Curve** toggles.

### How To Use

#### 1. Framing Macro Positioning Around Accumulation & Distribution Zones

Use the **ACCUMULATION** (Teal) and **DISTRIBUTION** (Red) zones alongside the **Cycle Phase** row in the **BTC S2F CYCLE** dashboard:

* Inside **ACCUMULATION** and the outlined **Bottom Target Box**, prioritize staged long-term spot accumulation rather than chasing downside breakdowns.
* Inside **DISTRIBUTION** (`30%`–`45%` through a halving epoch or near `TOP` headers), shift toward systematic profit-taking and risk reduction instead of adding late-cycle leverage.

#### 2. Gauging Cycle Maturity with Bear & Bull Duration Symmetry

Compare the active **Blue** duration pill against prior completed epochs:

* Historical bear legs from cycle top to cycle bottom have clustered around **52–61 weeks**, while bottom-to-top bull expansions have spanned roughly **145–152 weeks**.
* Tracking both **Halving Clock** (`+Xd / -Yd`) and **Active Leg** in the dashboard helps anchor expectations when price chops sideways during mid-cycle transitions.

#### 3. Stress-Testing Next-Cycle Targets Across Projection Modes

Switch **Projection Target** under **Projection** settings to compare forward scenarios on Daily or Weekly logarithmic charts:

* **Power-Law Tops (Auto)** anchors to the latest cycle peak using a damped log-log regression over recent tops.
* **Diminishing Multiple** and **S2F Scarcity Model** let you cross-check structural decay vs. programmatic scarcity, while **Custom Target** lets you test your own thesis against the same **Top Offset Post-Halving** timeline (default `520` days).

### Alerts

**CandelaCharts – Bitcoin S2F Cycle Model** includes five built-in TradingView alert conditions evaluated strictly on confirmed bar closes (`barstate.isconfirmed`):

1. **Entered Accumulation Zone:** Fires when price enters a cycle Accumulation window (`± Zone Half-Width (d)`).
2. **Entered Distribution Zone:** Fires when price enters a cycle Distribution window (`± Zone Half-Width (d)`).
3. **Halving Event:** Fires on the confirmed bar crossing a Bitcoin halving milestone timestamp.
4. **New Cycle Top Detected:** Fires when a new post-halving cycle high is registered inside the active epoch's top window.
5. **New Cycle Bottom Detected:** Fires when a bear market low satisfies the bottom confirmation criteria (`Min Bear Days` or `>= 90` days with `>= 35%` drawdown).

### FAQs

#### 1. Which timeframes and chart scales work best?

Use **Daily (`1D`)**, **3-Day**, or **Weekly (`1W`)** timeframes on Bitcoin spot or perpetual pairs (`BTCUSD`, `BTCUSDT`) with **Logarithmic** price scale enabled so multi-year exponential moves and S-curve projections display cleanly.

#### 2. Why did a pre-halving all-time high (like March 2024) not register as the new cycle top?

Each epoch's top search is strictly guarded inside `[Halving + 180d, Halving + 730d]`. That ensures pre-halving rallies (which belong to the prior cycle's late recovery) do not overwrite the prior post-halving peak or distort bear-market duration counts.

#### 3. What is the difference between the four `Projection Target` modes?

* **Power-Law Tops (Auto):** Fits a log-log OLS slope across the latest cycle peaks with diminishing-slope damping (`0.91×`) anchored to the most recent top.
* **Diminishing Multiple:** Decays the most recent peak-to-peak growth multiple (`0.62×` excess return factor).
* **S2F Scarcity Model:** Evaluates Bitcoin's programmatic Stock-to-Flow formula (`1.8 × S2F^2.28`) at `proj_top_time`.
* **Custom Target:** Lets you specify an exact USD price target manually.

#### 4. Why should I keep `Seed Prior Tops on Short Charts` enabled?

Many exchange feeds and perpetual contracts begin in 2018, 2020, or later. Enabling **Seed Prior Tops on Short Charts** supplies canonical historical BTC peaks (`2013`, `2017`, `2021`) for epochs that ended before your chart's first bar so duration arrows and regressions stay intact.

#### 5. Do the signals or cycle labels repaint?

All five built-in alerts evaluate on `barstate.isconfirmed` and never repaint once a bar closes. Historical top and bottom markers update dynamically only while the active cycle is still forming a new higher high inside its top window or a lower low inside its bear window—once that window closes, the markers lock permanently.
