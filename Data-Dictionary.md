# Credit Card Study — Data Dictionary

Every field the interactive payment webpage records for one participant, its
definition, type, and the Qualtrics column it maps to. The webpage bundles all of
these into a single JSON object and sends it to Qualtrics; `cc_raw` is that full
object, and the `cc_*` columns are the individual, spreadsheet‑friendly copies.

**Column naming rule:** each column is named `cc_` + the JSON key, so a column
maps 1‑to‑1 to a key inside `cc_raw` (e.g. column `cc_interactionCount` = the
`interactionCount` key in `cc_raw`). The only exceptions are `layout` (assigned by
the Qualtrics randomizer) and the four `cc_hover*` columns (unpacked from the
`optionHoverCounts` object).

> **Why some columns were blank in the 8/27 test:** the survey had declared field
> names that the older script wasn't writing to (`cc_interactionCount`,
> `cc_totalTimeSeconds`, `cc_usedCustomInput`, `cc_firstSliderUseSeconds`,
> `cc_firstCustomInputSeconds`), and `cc_sliderMoves` never existed. The corrected
> `saveData()` at the bottom writes every field under the matching name, so those
> columns now fill in. Delete the stale `cc_sliderMoves` and `cc_totalTimeSec`
> (short form) fields from Survey Flow.

---

## 1. Identity & condition

| Variable (JSON key) | Column | Type | Definition |
|---|---|---|---|
| `sessionId` | `cc_sessionId` | integer | Random 6‑digit ID generated for this page visit. Lets you match a row to its `cc_raw`; not linked to any personal identity. |
| `layout` | `layout` | 1–7 | The condition/information level shown (assigned by the Qualtrics randomizer, echoed back by the page). |
| `conditionVersion` | *(raw only)* | integer | Internal legacy copy of `layout` (same value). Ignore. |
| `strategyIndex` | *(raw only)* | integer | Internal chart‑type index (a researcher display setting, not participant behavior). |

## 2. Decision (what they chose)

| Variable | Column | Type | Definition |
|---|---|---|---|
| `firstChoice` | `cc_firstChoice` | text | Raw value of the **first** option the participant selected: `2136.90` (statement), `2675.11` (current), `43.00` (minimum), or `other`. |
| `firstChoiceLabel` | `cc_firstChoiceLabel` | text | Human‑readable label of `firstChoice` (e.g. "Minimum Payment ($43.00)"). |
| `finalChoice` | `cc_finalChoice` | text | Raw value of the option they **submitted** (same value set as above). |
| `finalChoiceLabel` | `cc_finalChoiceLabel` | text | Human‑readable label of `finalChoice`. |
| `customAmount` | `cc_customAmount` | number/blank | The dollar amount typed into "Other Amount" (blank if they didn't use it). |
| `allChoices` | `cc_allChoices` | text (list) | Ordered sequence of every payment amount the participant touched (radio selections + logged slider stops), pipe‑separated, e.g. `43.00 \| 500.00 \| 2136.90`. Shows how their choice evolved. |

## 3. Engagement & tool usage

| Variable | Column | Type | Definition |
|---|---|---|---|
| `interactionCount` | `cc_interactionCount` | integer | Total logged decision interactions (radio changes + custom‑input edits + committed slider stops). A rough "how much did they fiddle" count. |
| `usedSlider` | `cc_usedSlider` | Yes/No | Whether they moved the slider at all. |
| `usedCustomInput` | `cc_usedCustomInput` | Yes/No | Whether they typed anything into the "Other Amount" box. |
| `sliderValues` | `cc_sliderValues` | text (list) | Every slider value where the participant paused or released, pipe‑separated in order — the full slider‑exploration path (the `sliderStops/Min/Max/Last` columns are summaries of this). |
| `sliderStops` | `cc_sliderStops` | integer | Number of deliberate slider stops (length of `sliderValues`). |
| `sliderMin` | `cc_sliderMin` | number/blank | Lowest slider value explored. |
| `sliderMax` | `cc_sliderMax` | number/blank | Highest slider value explored. |
| `sliderLast` | `cc_sliderLast` | number/blank | Last slider value before leaving/submitting. |

## 4. Timing (seconds from page load)

| Variable | Column | Type | Definition |
|---|---|---|---|
| `totalTimeSeconds` | `cc_totalTimeSeconds` | seconds | Total time on the payment page, load → submit. |
| `firstInteractionSeconds` | `cc_firstInteractionSeconds` | seconds | Time to the participant's **first action of any kind** (click, move, key, etc.). A latency/hesitation measure. |
| `firstSliderUseSeconds` | `cc_firstSliderUseSeconds` | seconds/blank | Time until they first moved the slider (blank if never). |
| `firstCustomInputSeconds` | `cc_firstCustomInputSeconds` | seconds/blank | Time until they first typed in "Other Amount" (blank if never). |
| `firstChoiceSeconds` | `cc_firstChoiceSeconds` | seconds/blank | Time until the participant first selected a payment option (radio or Other Amount). |
| `startTimestamp` | `cc_startTimestamp` | ISO datetime | Clock time the page loaded. |
| `endTimestamp` | `cc_endTimestamp` | ISO datetime | Clock time they submitted. |

## 5. Mouse & keyboard activity

| Variable | Column | Type | Definition |
|---|---|---|---|
| `mouseClicks` | `cc_mouseClicks` | integer | Total mouse clicks anywhere on the page. On phones/tablets this also counts taps (browsers fire a click after each tap) — use `cc_tapCount` for touch. |
| `mouseDistancePx` | `cc_mouseDistancePx` | pixels | Total distance the cursor traveled (sum of movement), a measure of overall mouse activity. |
| `mouseMoveSamples` | `cc_mouseMoveSamples` | integer | Number of cursor‑position samples recorded (~1 per 150 ms of movement); a proxy for how long the mouse was in motion. |
| `keyPresses` | `cc_keyPresses` | integer | Total key presses (mostly typing in "Other Amount"). |
| `sliderGrabs` | `cc_sliderGrabs` | integer | Number of times the slider handle was actually grabbed (pointer/mouse/touch down on it). |
| `clickLog` | `cc_clickLog` | text (list) | Ordered sequence of meaningful clicks with timing, pipe‑separated as `timeMs:label` (labels: `option:*`, `submit`, `notch`, `slider`, `chart`, `results`), e.g. `3200ms:option:43.00 \| 8100ms:submit`. A compact behavioral timeline. |
| `mousePath` | *(raw only)* | array | Down‑sampled cursor trail: `[timeMs, x, y]` (≤600 points). Kept raw‑only because it's hundreds of coordinates — best read from `cc_raw` programmatically, not as a spreadsheet cell. |
| `hoverEvents` | *(raw only)* | array | `[timeMs, target]` each time an option was hovered. The per‑option **counts** are already columns (§7); this is the raw timed sequence. |

## 6. Attention & scrolling

| Variable | Column | Type | Definition |
|---|---|---|---|
| `scrollDepthMax` | `cc_scrollDepthMax` | 0–1 | Deepest point of the page reached, as a fraction of total page height (1 = scrolled to the very bottom). |
| `scrollCount` | `cc_scrollCount` | integer | Number of scroll events (throttled). |
| `timeHiddenSeconds` | `cc_timeHiddenSeconds` | seconds | Total time the browser tab was hidden/inactive (switched away, minimized) — a distraction/off‑task measure. |
| `tabBlurCount` | `cc_tabBlurCount` | integer | Number of times the participant switched away from the survey tab. |
| `focusBlurEvents` | *(raw only)* | array | `[timeMs, 'blur'|'focus']` log of each tab hide/return. |

## 7. Hovering per option (unpacked from `optionHoverCounts`)

`optionHoverCounts` in `cc_raw` is an object counting hovers per option; it's
unpacked into four columns. Useful for "which options did they consider?"

| Column | Type | Definition |
|---|---|---|
| `cc_hoverStatement` | integer | Times the **Statement Balance** ($2,136.90) option was hovered. |
| `cc_hoverCurrent` | integer | Times the **Current Balance** ($2,675.11) option was hovered. |
| `cc_hoverMinimum` | integer | Times the **Minimum Payment** ($43.00) option was hovered. |
| `cc_hoverOther` | integer | Times the **Other Amount** option was hovered. |

## 7a. Touch activity (phones & tablets)

The mouse measures above stay near zero on phones, so these record the touch
equivalents. A **tap** is a touch under 0.5 s that doesn't move; a **swipe** is a
touch that moves 10 px or more (finger scrolling); slider drags are logged
separately so they don't count as swipes.

| Variable | Column | Type | Definition |
|---|---|---|---|
| `touchCapable` | `cc_touchCapable` | Yes/No | Device has a touchscreen (phones/tablets; also some laptops). |
| `usedTouch` | `cc_usedTouch` | Yes/No | Participant actually touched the screen at least once on the payment page. |
| `tapCount` | `cc_tapCount` | integer | Short touches (<500 ms) that did not move; the touch equivalent of clicks. Taps also register in cc_mouseClicks because browsers fire a click after each tap. |
| `swipeCount` | `cc_swipeCount` | integer | Touches that moved 10px or more outside the slider (scrolling by finger). |
| `pinchCount` | `cc_pinchCount` | integer | Two-finger gestures (pinch-zoom attempts); suggests text or graph was hard to read. |
| `chartTaps` | `cc_chartTaps` | integer | Taps on the graph or the summary cards above it *(layouts 6-7 only)*. |
| `sliderTouchCount` | `cc_sliderTouchCount` | integer | Number of separate finger drags on the slider *(layouts 4-7 only)*. |
| `sliderTouchTotalSeconds` | `cc_sliderTouchTotalSeconds` | seconds | Total seconds a finger was on the slider *(layouts 4-7 only)*. |
| `tapLog` | `cc_tapLog` | text (list) | Ordered tap timeline pipe-separated timeMs:label (labels: option:*, submit, notch, slider, chart, results). |
| `sliderTouches` | `cc_sliderTouches` | text (list) | One entry per slider drag pipe-separated as startMs,durationMs,startValue,endValue *(layouts 4-7 only)*. |

## 7b. What was on screen

For each key part of the page, whether it was ever actually **on screen**, for how
long, and whether that happened **before** the participant first picked a payment
option. A part counts as on screen when at least half of it is visible (or, for a
part taller than the screen, at least 250 px of it). Time isn't counted while the
tab/app is hidden. This works inside the Qualtrics iframe, whichever page scrolls.
Blank = that part isn't in the participant's layout (slider & message: layouts
4–7; summary cards & graph: layouts 6–7). Full per‑section detail, including the
account box and submit area, is in `sectionViews` inside `cc_raw`.

| Variable | Column | Type | Definition |
|---|---|---|---|
| `seenSlider` | `cc_seenSlider` | Yes/No/blank | Slider section was on screen at some point (blank if not in this layout) *(layouts 4-7 only)*. |
| `seenSliderMessage` | `cc_seenSliderMessage` | Yes/No/blank | The cost message under the slider was on screen at some point *(layouts 4-7 only)*. |
| `seenOptions` | `cc_seenOptions` | Yes/No | Payment option list was on screen at some point. |
| `seenResultCards` | `cc_seenResultCards` | Yes/No/blank | Summary cards above the graph (principal/interest/total/time) were on screen at some point *(layouts 6-7 only)*. |
| `seenChart` | `cc_seenChart` | Yes/No/blank | Graph was on screen at some point *(layouts 6-7 only)*. |
| `viewSliderSeconds` | `cc_viewSliderSeconds` | seconds/blank | Total seconds the slider section was on screen *(layouts 4-7 only)*. |
| `viewSliderMessageSeconds` | `cc_viewSliderMessageSeconds` | seconds/blank | Total seconds the slider cost message was on screen *(layouts 4-7 only)*. |
| `viewOptionsSeconds` | `cc_viewOptionsSeconds` | seconds | Total seconds the payment options were on screen. |
| `viewResultCardsSeconds` | `cc_viewResultCardsSeconds` | seconds/blank | Total seconds the summary cards were on screen *(layouts 6-7 only)*. |
| `viewChartSeconds` | `cc_viewChartSeconds` | seconds/blank | Total seconds the graph was on screen *(layouts 6-7 only)*. |
| `firstSeenChartSeconds` | `cc_firstSeenChartSeconds` | seconds/blank | Seconds from page load until the graph first came on screen (blank if never or not in layout) *(layouts 6-7 only)*. |
| `firstSeenSliderMessageSeconds` | `cc_firstSeenSliderMessageSeconds` | seconds/blank | Seconds from page load until the slider cost message first came on screen *(layouts 4-7 only)*. |
| `seenChartBeforeChoice` | `cc_seenChartBeforeChoice` | Yes/No/blank | Graph was on screen before the participant first selected a payment option *(layouts 6-7 only)*. |
| `seenSliderMessageBeforeChoice` | `cc_seenSliderMessageBeforeChoice` | Yes/No/blank | Slider cost message was on screen before the first option selection *(layouts 4-7 only)*. |
| `seenResultCardsBeforeChoice` | `cc_seenResultCardsBeforeChoice` | Yes/No/blank | Summary cards were on screen before the first option selection *(layouts 6-7 only)*. |

## 7c. Device conditions

| Variable | Column | Type | Definition |
|---|---|---|---|
| `defaultFontSizePx` | `cc_defaultFontSizePx` | number | Browser default text size; 16 is standard, larger means the participant enlarged text in their phone/browser settings. |
| `pageLoadSeconds` | `cc_pageLoadSeconds` | seconds/blank | Seconds for the payment page to finish loading. |
| `domReadySeconds` | `cc_domReadySeconds` | seconds/blank | Seconds until the page content was ready to use. |
| `connectionType` | `cc_connectionType` | text | Network speed class reported by the browser (Android/Chrome only; blank on iPhone and Safari). |

## 7d. Data‑quality flags

`dataQualityFlag` / `cc_dataQualityFlag` is `OK` or a semicolon list of the flags
below; each also has its own Yes/No column.

| Flag | Column | Meaning |
|---|---|---|
| `NO_CHOICE` | `cc_flagNoChoice` | No payment option was submitted. |
| `NO_INTERACTION` | `cc_flagNoInteraction` | Zero logged interactions. |
| `VERY_FAST` | `cc_flagVeryFast` | Finished in under 3 seconds. |
| `NEVER_PAYOFF` | `cc_flagNeverPayoff` | Chose an amount too low to ever pay off the balance. |
| `INFO_NOT_SEEN` | `cc_flagInfoNotSeen` | In layouts 4-7 none of the cost information (slider message / summary cards / graph) was ever on screen before submitting. |
| `LEFT_PAGE_LONG` | `cc_flagLeftPageLong` | Tab/app was hidden for 30 seconds or more in total (notifications or app-switching). |
| `LARGE_TEXT` | `cc_flagLargeText` | Browser default text size is 18px or more (layout may look different). |
| `SLOW_LOAD` | `cc_flagSlowLoad` | Page took more than 5 seconds to load (can inflate time measures). |

## 8. Backup

| Column | Definition |
|---|---|
| `cc_raw` | The complete JSON record for the participant — every field above, plus the handful kept raw‑only (below). Keep it as the last column; it's the fallback for anything you later decide to break out. |

**What is left inside `cc_raw` only, and why:**

- `mousePath` — hundreds of `[time, x, y]` coordinates; too large for a single
  useful cell. Analyze from `cc_raw` if you want to reconstruct movement.
- `sectionViews` — per‑section on‑screen detail (the key parts are already columns, §7b).
- `hoverEvents`, `focusBlurEvents` — the raw timed sequences; their useful
  summaries are already columns (`cc_hover*`, `cc_tabBlurCount`, `cc_timeHiddenSeconds`).
- `conditionVersion`, `strategyIndex` — internal/legacy values (not participant
  behavior); not worth a column.

Everything else — including `allChoices`, `sliderValues`, and `clickLog` — is now
its own column.

---

## How to capture these in Qualtrics

### A. Replace the `saveData()` function in the payment‑tool question's JavaScript

```javascript
function saveData(p) {
    if (!p) return;
    var hov = p.optionHoverCounts || {};
    var Q = Qualtrics.SurveyEngine;
    function yn(b) { return b ? "Yes" : "No"; }
    function ynb(b) { return (b == null ? "" : (b ? "Yes" : "No")); }   // blank when not in layout
    function n(v) { return (v == null ? "" : v); }              // preserve missing as blank
    function list(a) { return (a || []).join(" | "); }
    function stamps(a) { return (a || []).map(function (x) { return x[0] + "ms:" + x[1]; }).join(" | "); }
    function triples(a) { return (a || []).map(function (x) { return x.join(","); }).join(" | "); }

    // Meta / identity
    Q.setEmbeddedData("cc_sessionId", p.sessionId);
    // Experimental condition (explicit code + label + factors)
    Q.setEmbeddedData("cc_conditionCode", p.conditionCode);
    Q.setEmbeddedData("cc_conditionLabel", p.conditionLabel || "");
    Q.setEmbeddedData("cc_infoContent", p.infoContent || "");
    Q.setEmbeddedData("cc_visualDesign", p.visualDesign || "");
    // Decision (raw inputs)
    Q.setEmbeddedData("cc_firstChoice", n(p.firstChoice));
    Q.setEmbeddedData("cc_firstChoiceLabel", p.firstChoiceLabel || "");
    Q.setEmbeddedData("cc_finalChoice", n(p.finalChoice));
    Q.setEmbeddedData("cc_finalChoiceLabel", p.finalChoiceLabel || "");
    Q.setEmbeddedData("cc_customAmount", n(p.customAmount));
    Q.setEmbeddedData("cc_allChoices", list(p.allChoices));
    // Calculated outcome of the final choice (auditable against inputs)
    Q.setEmbeddedData("cc_finalMonthlyPayment", n(p.finalMonthlyPayment));
    Q.setEmbeddedData("cc_finalPayoffMonths", n(p.finalPayoffMonths));
    Q.setEmbeddedData("cc_finalTotalPaid", n(p.finalTotalPaid));
    Q.setEmbeddedData("cc_finalInterest", n(p.finalInterest));
    Q.setEmbeddedData("cc_finalPrincipal", n(p.finalPrincipal));
    // Task assumptions / parameters
    Q.setEmbeddedData("cc_apr", p.apr);
    Q.setEmbeddedData("cc_statementBalance", p.statementBalance);
    Q.setEmbeddedData("cc_currentBalance", p.currentBalance);
    Q.setEmbeddedData("cc_minPayment", p.minPayment);
    // Engagement / tool usage
    Q.setEmbeddedData("cc_interactionCount", p.interactionCount);
    Q.setEmbeddedData("cc_usedSlider", yn(p.usedSlider));
    Q.setEmbeddedData("cc_usedCustomInput", yn(p.usedCustomInput));
    Q.setEmbeddedData("cc_sliderStops", p.sliderStops);
    Q.setEmbeddedData("cc_sliderValues", list(p.sliderValues));
    Q.setEmbeddedData("cc_sliderMin", n(p.sliderMin));
    Q.setEmbeddedData("cc_sliderMax", n(p.sliderMax));
    Q.setEmbeddedData("cc_sliderLast", n(p.sliderLast));
    // Timing (seconds)
    Q.setEmbeddedData("cc_totalTimeSeconds", p.totalTimeSeconds);
    Q.setEmbeddedData("cc_firstInteractionSeconds", n(p.firstInteractionSeconds));
    Q.setEmbeddedData("cc_firstSliderUseSeconds", n(p.firstSliderUseSeconds));
    Q.setEmbeddedData("cc_firstCustomInputSeconds", n(p.firstCustomInputSeconds));
    Q.setEmbeddedData("cc_firstChoiceSeconds", n(p.firstChoiceSeconds));
    // Mouse / keyboard
    Q.setEmbeddedData("cc_mouseClicks", p.mouseClicks);
    Q.setEmbeddedData("cc_mouseMoveSamples", p.mouseMoveSamples);
    Q.setEmbeddedData("cc_mouseDistancePx", p.mouseDistancePx);
    Q.setEmbeddedData("cc_keyPresses", p.keyPresses);
    Q.setEmbeddedData("cc_sliderGrabs", p.sliderGrabs);
    Q.setEmbeddedData("cc_clickLog", stamps(p.clickLog));
    Q.setEmbeddedData("cc_mousePath", triples(p.mousePath));
    // Attention / scroll
    Q.setEmbeddedData("cc_scrollDepthMax", p.scrollDepthMax);
    Q.setEmbeddedData("cc_scrollCount", p.scrollCount);
    Q.setEmbeddedData("cc_timeHiddenSeconds", p.timeHiddenSeconds);
    Q.setEmbeddedData("cc_tabBlurCount", p.tabBlurCount);
    Q.setEmbeddedData("cc_focusBlurEvents", stamps(p.focusBlurEvents));
    // Hover per option
    Q.setEmbeddedData("cc_hoverStatement", hov["2136.90"] || 0);
    Q.setEmbeddedData("cc_hoverCurrent", hov["2675.11"] || 0);
    Q.setEmbeddedData("cc_hoverMinimum", hov["43.00"] || 0);
    Q.setEmbeddedData("cc_hoverOther", hov["other"] || 0);
    Q.setEmbeddedData("cc_hoverEvents", stamps(p.hoverEvents));
    // Touch (phones/tablets)
    Q.setEmbeddedData("cc_touchCapable", yn(p.touchCapable));
    Q.setEmbeddedData("cc_usedTouch", yn(p.usedTouch));
    Q.setEmbeddedData("cc_tapCount", n(p.tapCount));
    Q.setEmbeddedData("cc_swipeCount", n(p.swipeCount));
    Q.setEmbeddedData("cc_pinchCount", n(p.pinchCount));
    Q.setEmbeddedData("cc_chartTaps", n(p.chartTaps));
    Q.setEmbeddedData("cc_sliderTouchCount", n(p.sliderTouchCount));
    Q.setEmbeddedData("cc_sliderTouchTotalSeconds", n(p.sliderTouchTotalSeconds));
    Q.setEmbeddedData("cc_tapLog", stamps(p.tapLog));
    Q.setEmbeddedData("cc_sliderTouches", triples(p.sliderTouches));
    // What was on screen
    Q.setEmbeddedData("cc_seenSlider", ynb(p.seenSlider));
    Q.setEmbeddedData("cc_seenSliderMessage", ynb(p.seenSliderMessage));
    Q.setEmbeddedData("cc_seenOptions", yn(p.seenOptions));
    Q.setEmbeddedData("cc_seenResultCards", ynb(p.seenResultCards));
    Q.setEmbeddedData("cc_seenChart", ynb(p.seenChart));
    Q.setEmbeddedData("cc_viewSliderSeconds", n(p.viewSliderSeconds));
    Q.setEmbeddedData("cc_viewSliderMessageSeconds", n(p.viewSliderMessageSeconds));
    Q.setEmbeddedData("cc_viewOptionsSeconds", n(p.viewOptionsSeconds));
    Q.setEmbeddedData("cc_viewResultCardsSeconds", n(p.viewResultCardsSeconds));
    Q.setEmbeddedData("cc_viewChartSeconds", n(p.viewChartSeconds));
    Q.setEmbeddedData("cc_firstSeenChartSeconds", n(p.firstSeenChartSeconds));
    Q.setEmbeddedData("cc_firstSeenSliderMessageSeconds", n(p.firstSeenSliderMessageSeconds));
    Q.setEmbeddedData("cc_seenChartBeforeChoice", ynb(p.seenChartBeforeChoice));
    Q.setEmbeddedData("cc_seenSliderMessageBeforeChoice", ynb(p.seenSliderMessageBeforeChoice));
    Q.setEmbeddedData("cc_seenResultCardsBeforeChoice", ynb(p.seenResultCardsBeforeChoice));
    // Device conditions
    Q.setEmbeddedData("cc_defaultFontSizePx", n(p.defaultFontSizePx));
    Q.setEmbeddedData("cc_pageLoadSeconds", n(p.pageLoadSeconds));
    Q.setEmbeddedData("cc_domReadySeconds", n(p.domReadySeconds));
    Q.setEmbeddedData("cc_connectionType", n(p.connectionType));
    // Data quality
    Q.setEmbeddedData("cc_dataQualityFlag", p.dataQualityFlag);
    Q.setEmbeddedData("cc_flagNoChoice", yn(p.flagNoChoice));
    Q.setEmbeddedData("cc_flagNoInteraction", yn(p.flagNoInteraction));
    Q.setEmbeddedData("cc_flagVeryFast", yn(p.flagVeryFast));
    Q.setEmbeddedData("cc_flagNeverPayoff", yn(p.flagNeverPayoff));
    Q.setEmbeddedData("cc_flagInfoNotSeen", yn(p.flagInfoNotSeen));
    Q.setEmbeddedData("cc_flagLeftPageLong", yn(p.flagLeftPageLong));
    Q.setEmbeddedData("cc_flagLargeText", yn(p.flagLargeText));
    Q.setEmbeddedData("cc_flagSlowLoad", yn(p.flagSlowLoad));
    // Timestamps
    Q.setEmbeddedData("cc_startTimestamp", p.startTimestamp);
    Q.setEmbeddedData("cc_endTimestamp", p.endTimestamp);
    // Full backup (last column) — mirrors everything above, nothing extra hidden
    Q.setEmbeddedData("cc_raw", JSON.stringify(p));
}
```

Every payload field is now its own column; `cc_raw` is a mirror backup, not the
only home of any variable.

### B. Declare these fields in Survey Flow, in this order (= export column order)

```
cc_sessionId,
cc_conditionCode, cc_conditionLabel, cc_infoContent, cc_visualDesign,
cc_firstChoice, cc_firstChoiceLabel, cc_finalChoice, cc_finalChoiceLabel, cc_customAmount, cc_allChoices,
cc_finalMonthlyPayment, cc_finalPayoffMonths, cc_finalTotalPaid, cc_finalInterest, cc_finalPrincipal,
cc_apr, cc_statementBalance, cc_currentBalance, cc_minPayment,
cc_interactionCount, cc_usedSlider, cc_usedCustomInput, cc_sliderStops, cc_sliderValues, cc_sliderMin, cc_sliderMax, cc_sliderLast,
cc_totalTimeSeconds, cc_firstInteractionSeconds, cc_firstSliderUseSeconds, cc_firstCustomInputSeconds, cc_firstChoiceSeconds,
cc_mouseClicks, cc_mouseMoveSamples, cc_mouseDistancePx, cc_keyPresses, cc_sliderGrabs, cc_clickLog, cc_mousePath,
cc_scrollDepthMax, cc_scrollCount, cc_timeHiddenSeconds, cc_tabBlurCount, cc_focusBlurEvents,
cc_hoverStatement, cc_hoverCurrent, cc_hoverMinimum, cc_hoverOther, cc_hoverEvents,
cc_touchCapable, cc_usedTouch, cc_tapCount, cc_swipeCount, cc_pinchCount, cc_chartTaps, cc_sliderTouchCount, cc_sliderTouchTotalSeconds, cc_tapLog, cc_sliderTouches,
cc_seenSlider, cc_seenSliderMessage, cc_seenOptions, cc_seenResultCards, cc_seenChart, cc_viewSliderSeconds, cc_viewSliderMessageSeconds, cc_viewOptionsSeconds, cc_viewResultCardsSeconds, cc_viewChartSeconds, cc_firstSeenChartSeconds, cc_firstSeenSliderMessageSeconds, cc_seenChartBeforeChoice, cc_seenSliderMessageBeforeChoice, cc_seenResultCardsBeforeChoice,
cc_defaultFontSizePx, cc_pageLoadSeconds, cc_domReadySeconds, cc_connectionType,
cc_dataQualityFlag, cc_flagNoChoice, cc_flagNoInteraction, cc_flagVeryFast, cc_flagNeverPayoff, cc_flagInfoNotSeen, cc_flagLeftPageLong, cc_flagLargeText, cc_flagSlowLoad,
cc_startTimestamp, cc_endTimestamp,
cc_raw
```

Note: `layout` is still set by the Qualtrics randomizer and injected into the
iframe URL — leave that field in Survey Flow. The site just no longer re-writes
it as a data column; the condition lives in `cc_conditionCode` / `cc_conditionLabel`
(and `layout` is also inside `cc_raw`). `cc_schemaVersion`, `cc_conditionVersion`,
and `cc_strategyIndex` are no longer exported as columns — they remain in `cc_raw`.

### C. Delete these stale Survey Flow fields (they'll only ever be blank)

- `cc_sliderMoves` (never produced by the page)
- `cc_totalTimeSec` (superseded by `cc_totalTimeSeconds`)

### D. Republish the website

Push the current `script.js` to GitHub Pages so the newest fields (`sliderStops`,
`sliderMin/Max/Last`, `usedCustomInput`, the mouse/scroll/attention metrics) are
actually included in what the page sends.
