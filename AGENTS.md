# TRMNL Weather Plugin (Pirate Weather Migration) - Agent Context Log

This document encapsulates the lessons, structural conventions, and API schema quirks identified during the migration of the Trmnl weather plugin from Open-Meteo to Pirate Weather. 

## TRMNL V2 Framework Guidelines

### 1. Grid layouts & Columns
- The TRMNL grid naturally equates to a **12-column total**.
- To perfectly balance items cleanly inside a row, the sum of `col--span-X` values should reliably hit `12` (e.g., `4` + `2` + `3` + `3` = `12`).
- The `grow` layout class is used locally to flex-assign remaining structural space. 

### 2. Physical Layout Classes
- **The `.meta` divider:** In the `<div class="item">` wrapper, `<div class="meta"></div>` translates to the physical gray vertical line stroke beside grid blocks. When writing logic to dynamically hide the content inside a column (e.g., hiding rain if under 5%), **keep `.meta` outside the logic block** to maintain visually separated empty space rather than collapsing into a giant structural gap.
- **Rich Text blocks over `<span class="description">`:** Flex properties aggressively squish text width if combined with grid placement and line-clamping logic (`layout--center-x` + `clamp--3`). Bypassing standard layout and using explicit `<div class="richtext"><div class="content"><p>...</p></div></div>` blocks ensures text flows cleanly to the absolute width available without horizontally collapsing.
- The `description` class applies a very tiny caption typography. Use standard `<p>` nodes explicitly wrapped inside `.content` variants to naturally acquire normal readable text sizes.

## Pirate Weather API Structure

### 1. Liquid Time Calculations
- Output elements fetched from Pirate Weather are delivered natively as Unix epochs. The Liquid `| round` pipe **must** be applied strictly to math operations (like offsets and values) before formatting them to timestamp strings, or Liquid will drop them entirely or evaluate them as mismatched floats.
- **DST & Future Dates:** Appending standard `timezone` offsets onto future days creates shifting bugs around DST lines. Ensure offset math evaluating structural dates for *future* indexes receives `offset + half-day` (+43200 seconds) payload additions before parsing them via Liquid `%A` or `%b %-d` to prevent forecasts from bleeding backward onto the wrong dates.

### 2. Precipitation Logic
- Pirate Weather expects `precipProbability` returned mathematically as a floating `0.x` fraction instead of `x%`. Pipe it strictly to `| times: 100 | round`.
- For `precipType`, Pirate Weather natively drops the field (or returns missing state metadata) when there is no precipitation. A Liquid default pipe `| default: 'rain'` safely shields against null type injections.
- **API `&version=2` Argument:** Expanding the webhook request string explicitly with `&version=2` unlocks precise API weather delineations over Dark Sky standard; specifically introducing granular `mixed` and `ice` descriptors which map natively to TRMNL's `wi-rain-mix.svg` and `wi-hail.svg` icons.

### 3. "NWS" vs. "International" High/Lows
- The API delivers strict midnight-to-midnight meteorological boundaries in raw variables (`temperatureMin` and `temperatureMax`).
- To deliver *Perceptual Extreme forecasts* mirroring domestic National Weather Service broadcasts (i.e. 'Highest expected temperature this afternoon' and 'Lowest expected overnight reading'), we mapped the logic dynamically to the specific V2 endpoints: `temperatureHigh` and `temperatureLow` appropriately.
