---
icon: moon-first-quarter
---

# Market Cycle Model

{% hint style="info" %}
Available on:<a href="https://www.candelacharts.com/algorithms" class="button secondary small" data-icon="chart-scatter-bubble">CandelaCharts</a>
{% endhint %}

> Map deterministic, zero-repainting harmonic market cycles onto any chart with nested cycle arcs, swing-low turning-point triangles, 24-mode overlap confluence circles, and forward trough projections.

<figure><img src="../../.gitbook/assets/docs-market-cycle-model-001 (1).png" alt=""><figcaption></figcaption></figure>

### Introduction

Price charts show where a market has traded, but rarely show _when_ the next structural turning window is due. Traders and investors relying solely on lagging momentum oscillators often get whipsawed during late-cycle shakeouts or miss multi-month and multi-year cycle troughs lining up right in front of them.

The **CandelaCharts – Market Cycle Model** brings a **deterministic static cycle-clock engine** to **equity index futures (`ES`, `NQ`), indexes (`SPX`, `NDX`), semiconductors (`SOX`), stocks, gold & commodities, credit, crypto, and FX**. It renders normalized primary and nested sub-cycle sine arcs in a lower pane while projecting vertical timing lines, swing-low turning-point triangles, and multi-cycle overlap markers directly onto the main price chart.

Built around **twenty-five Clock Modes** (24 pre-anchored institutional cycles spanning `352 days` to `18.6 years` plus **Custom Period**) and a **Multi-Mode Overlap Confluence** scanner, every line, date pill, arc, and overlap timestamp stays permanently fixed in time with zero repainting—running on any ticker or timeframe with zero external data feeds.

{% hint style="info" %}
**TL;DR:** **Blue** and **Teal** dotted sine arcs map primary and nested sub-cycles (`2–4`, default `3`) in the lower pane; vertical dotted lines and **Slate / Purple** date pills mark trough windows; upward triangles snap beneath price swing lows (**Blue** Primary, **Teal** Pre-Trough / Sub-Cycle, **Purple** Next Projected Primary Trough); and **Amber** (`Start Overlap`) / **Sky Blue** (`Inner Overlap`) circles flag where multiple Clock Modes converge within `±10d`.
{% endhint %}

### How It Works

**CandelaCharts – Market Cycle Model** computes exact periodic phase from fixed `UTC` origin anchors rather than adaptive curve-fitting:

* **25 Deterministic Clock Modes:** Includes 24 pre-anchored institutional clocks—covering tactical (`Annual 50-Week (352d)` default, `Annual (365d)`, `Midterm (2Y)`), policy & liquidity (`Fed Policy / Rate (2.75Y)`, `Corporate Refinancing (3Y)`, `Dewey 40-Month (3.33Y)`, `Kitchin Liquidity (3.5Y)`, `Presidential (4Y)`, `Wall Street 52-Month (4.33Y)`, `Hurst 54-Month (4.5Y)`, `Global Liquidity (5.4Y)`, `HY Credit Default (6.5Y)`, `7-Year Credit / Shemitah (7Y)`), sector/commodity/crypto (`Semiconductor Inventory (3.75Y)`, `Halving / Crypto (4Y)`, `Gold 8-Year (8Y)`, `Armstrong Pi ECM (8.6Y)`), and secular waves (`Juglar Capex (9Y)`, `Dewey 9.2-Year (9.2Y)`, `Decennial (10Y)`, `US Dollar Secular (15.5Y)`, `Secular Equity (17Y)`, `Kuznets Credit (18Y)`, `Land / Real Estate (18.6Y)`)—plus **Custom Period** (`2–7,000d` with custom anchor).
* **Nested Harmonic Sub-Cycles & Swing-Low Alignment:** Subdivides each primary cycle into `2–4` inner sub-arcs (default `3`, `0.45` height ratio) and scans within `±8%` of each cycle boundary (minimum `±3` bars) on the price chart to anchor turning-point triangles directly beneath actual swing lows (`Pre-Trough + Primary`, `Primary Only`, or `All Sub-Cycle Troughs`).
* **Multi-Mode Overlap Confluence Engine:** Cross-checks every primary Start and Inner Sub-Cycle boundary against all **24 built-in Clock Modes** within `±Overlap Window (d)` (default `±10d`). When at least `Min Overlapping Modes` (default `2`) align, **Amber** or **Sky Blue** overlap circles plot on `Cycle Pane`, `Price Chart`, or `Both` with detailed hover tooltips listing each converging mode and offset.

#### Reading the Indicator

Combine the lower harmonic cycle pane with the main-chart overlays and optional dashboard:

| Visual / Dashboard Element       | Display / Colors                                                     | How to Read It                                                                                    |
| -------------------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| **Primary & Sub-Cycle Arcs**     | Dotted **Blue** (`Primary Arc`) & **Teal** (`Sub-Arc`) waves         | Visualizes normalized phase progression from trough (`0.0`) through crest (`1.0`) to next trough  |
| **Vertical Lines & Date Pills**  | Dotted **Slate** / **Purple** lines & baseline `DD MMM 'YY` pills    | Projects exact static primary trough dates across both panes (with `HH:mm` on intraday charts)    |
| **Turning-Point Triangles**      | **Blue** (Primary), **Teal** (Pre-Trough / Sub), **Purple** (Future) | Anchors to main-chart swing lows near trough windows; hover for price, offset, and next turn date |
| **Overlap Circles**              | **Amber** (`Start Overlap`) & **Sky Blue** (`Inner Overlap`)         | Marks dates where `2+` Clock Modes converge (`3+` adds a halo when `Count` is off)                |
| **Compact Dashboard (Optional)** | `Static · <Mode>`, `Primary (%)`, `Sub 1/N (%)`, `Last/Next Turn`    | Tracks live primary and sub-cycle phase percentages, period lengths, and exact turn countdowns    |

All parameters are organized across `General`, `Cycle`, `UI`, `Overlap`, `Styling`, and `Dashboard` (optional, off by default at `Top Right`).

### Features

* **Twenty-Five Deterministic Clock Modes:** Covers tactical (`352d`), policy/liquidity (`2Y–6.5Y`), sector/crypto/gold (`3.75Y–8.6Y`), and long-wave secular cycles (`9Y–18.6Y`), plus `Custom Period`.
* **Zero External Data Dependencies:** Pure `UTC` time-harmonic math runs cleanly on any symbol, broker feed, or timeframe without `request.security()` errors.
* **Nested Harmonic Sub-Cycles:** Configurable `2–4` inner sub-arcs with adjustable sub-arc height (`0.20–0.70`), segment resolution (`12–48`), and `Past` / `Future` cycle counts.
* **24-Mode Overlap Confluence Scanner:** Flags Start and Inner convergence clusters across `Start + Inner` or `Cycle Starts Only` with auto-scaled circle sizes or numeric mode counts.
* **Optional 4×4 Cycle HUD & Five Confirmed Alerts:** Toggleable corner dashboard plus five `barstate.isconfirmed` TradingView alerts.

### How To Use

#### 1. Timing Primary & Pre-Trough Turns (`ES`, `NQ`, `SPX`, `NDX`)

Load the indicator on a **Daily** or **Weekly** chart using **Annual 50-Week (352d)** (default) or **Presidential (4Y)**:

* Watch the lower **Blue** arc approach `0.0` alongside a **Teal** pre-trough dip triangle (`2/3` phase when `Sub-Cycles = 3`) followed by the **Blue** primary trough window.
* Use the **Purple** projected triangle and date pill to mark the next primary cycle trough (`Next Primary Turn` in the dashboard).

#### 2. Hunting High-Confluence Multi-Cycle Overlaps

Keep **Overlap Circles** enabled (default `Both`) to spot dates where independent clocks align:

* **Amber** `Start Overlap` circles with `3+` modes (or a halo ring) mark rare clusters where your active cycle start coincides with multiple macro or liquidity clocks within `±10d`.
* Tighten **Overlap Window (d)** (`5–7d`) or raise **Min Overlapping Modes** (`3–4`) to isolate only the strongest multi-cycle turning windows.

#### 3. Matching Clock Modes to Other Markets

Switch **Mode** under **Cycle** to fit your market: **Semiconductor Inventory (3.75Y)** for `SOX`/`SMH`, **Halving / Crypto (4Y)** for `BTC`, **Gold 8-Year (8Y)** for precious metals, **Global Liquidity (5.4Y)** or **Kitchin Liquidity (3.5Y)** for macro liquidity, **US Dollar Secular (15.5Y)** for FX, or **Custom Period** for any custom horizon.

### Alerts

**CandelaCharts – Market Cycle Model** includes five built-in TradingView alert conditions evaluated on confirmed bar closes (`barstate.isconfirmed`):

1. **Static Primary Cycle Trough:** Fires when price crosses into a new primary static cycle trough boundary.
2. **Static Pre-Trough Turn:** Fires when price reaches the final sub-cycle pre-trough window (`(N - 1) / N` phase).
3. **Static Sub-Cycle Trough:** Fires when price crosses any nested sub-cycle trough boundary.
4. **Multi-Cycle Start Overlap:** Fires on a Primary Cycle Start boundary when at least `Min Overlapping Modes` converge within `±Overlap Window (d)`.
5. **Multi-Cycle Inner Overlap:** Fires on an Inner Sub-Cycle boundary when at least `Min Overlapping Modes` converge within `±Overlap Window (d)`.

### FAQs

#### 1. Does the indicator repaint?

No. Vertical cycle lines, date pills, arcs, projected dates, and overlap circles are fixed to `UTC` timestamps and never move. Main-chart swing-low triangles scan only within `±8%` of each trough boundary, locking permanently once the window closes.

#### 2. Why is `Annual 50-Week (352d)` the default Clock Mode?

The \~50-week (`352d`) rhythm captures the recurring annual equity and futures cycle while pairing cleanly with `Sub-Cycles = 3` (`~117d` tertians) for swing and position timing.

#### 3. How does the Multi-Mode Overlap scanner handle `Custom Period`?

When `Mode` is set to `Custom Period`, your custom period and anchor are checked against all **24 built-in static Clock Modes** to show where your custom cycle converges with institutional clocks.

#### 4. Why is the Dashboard off by default?

The lower cycle pane, date pills, triangles, and overlap circles already communicate timing visually. Enable **Dashboard** whenever you want a compact 4×4 `force_overlay` summary of phase percentages and exact countdowns.

#### 5. Does it require external macro symbols or special feeds?

No. The indicator uses zero external `request.security()` calls, so it loads instantaneously on any ticker, broker feed, or timeframe without missing-symbol errors.
