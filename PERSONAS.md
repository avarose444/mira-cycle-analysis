# Tide synthetic personas

Tide is our cycle-aware nutrition prototype. We use four synthetic user personas to show how the app should behave when the data behind it is rich, partial, irregular or missing.

**Every person, date and measurement here is made up.** No persona is based on, copied from or traceable to a real MCPHASES participant. The personas are shaped by the aggregate patterns we found while preparing the dataset (see the main README), not by any individual record.

The machine-readable version is in [`personas.json`](personas.json). It is meant to be the single shared source for the active profile when the personas are wired into the prototype. The current prototype demonstrates these states (no device, no CGM, irregular cycle, new user) through its demo controls in Settings.

## Why these four

While preparing MCPHASES we ran into a few things that changed how we think about the app:

- **Data coverage is uneven.** The 2022 interval has symptom diaries, bleeding reports and CGM data. The 2024 interval has hormone and wearable data, but almost no diary entries, no recorded menstrual flow and no CGM records. Real users will look like this too: some have a glucose sensor and a wearable, some have one, many have neither.
- **Missing is not zero.** Our handoff notes say not to read missing 2024 CGM as zero glucose. The app has to follow the same rule: if there is no reading, it says so instead of showing a 0 or a made-up value.
- **Phase labels are uncertain.** Our LH-based phase labeling is exploratory and not clinically validated. Of 70 cycles inspected, 59 had a provisional LH peak and 11 didn't. Of 5,659 participant-days, 1,746 got an LH-derived phase and 3,913 were left unclassified. Where labels existed, about 88% (1,536 of 1,746) agreed with Mira's labels, which is descriptive, not proof of accuracy. An LH peak doesn't confirm ovulation on its own.
- **Cycle boundaries depend on bleeding reports.** Missing bleeding entries can create false cycle boundaries, and we only inspected cycles of 18 to 45 days.
- **A wearable record isn't proof of wear.** The Fitbit indicator in our coverage report shows that step records exist, not verified wear time.

So the personas cover a range: one person with full data, one with a wearable but no CGM, one whose cycles vary too much to label phases with confidence, and one brand-new user with nothing yet.

## The personas

| | Maya Chen | Nina Patel | Alex Morgan | Sophie Williams |
|---|---|---|---|---|
| Cycle | Regular, 28 days | Regular, 30 days | Variable, 24 to 39 days | No history yet |
| Today (Dec 16) | Day 22, luteal | Day 8, follicular | Day 17 since period, phase uncertain | Unknown |
| Synthetic history | 3 cycles | 2 cycles | 3 variable cycles (24, 33, 39 days) | None |
| Devices | Oura Ring, Dexcom Stelo CGM | Fitbit | Oura Ring | None |
| Glucose | Example reading 103 mg/dL | Not available | Not available | Not available |
| Diet | Omnivore, peanut allergy | Vegetarian | Pescatarian | Omnivore |
| Cooking time | About 35 minutes | About 15 minutes | About 20 minutes | 10 to 20 minutes |
| Energy | Moderate | Good | Low | Not reported yet |
| Example wearable reading | Sleep 6h 48m | Sleep 7.2 hours | Sleep 6h 15m | None |
| Recommended meal | Dinner: black bean and sweet potato chili | Lunch: chickpea and quinoa bowl | Dinner: salmon, rice and roasted vegetables | Breakfast: overnight oats with berries |

### Maya Chen: the full-data case
Maya is the default prototype experience. She has a regular 28-day cycle, three cycles of synthetic history, an Oura Ring and a CGM. Tide can show her estimated phase, a single predicted period date, wearable trends and glucose context next to meals. Her peanut allergy keeps peanuts out of every suggestion.

**What she shows:** how the app works when the data is good, and that even then the phase is called an estimate.

### Nina Patel: wearable, no CGM
Nina has a regular 30-day cycle and a Fitbit, but no glucose sensor. Glucose sections are hidden or say no sensor is connected, and her guidance leans on sleep, resting heart rate and check-ins instead. Only vegetarian recipes are suggested.

**What she shows:** a partial-coverage user, like the 2024 interval in MCPHASES. Missing glucose is shown as unavailable, never as zero.

### Alex Morgan: variable cycles
Alex's cycles have ranged from 24 to 39 days. Tide doesn't label a phase for Alex and shows the next period as a window (Dec 24 to Jan 8) instead of a single date. Guidance puts general advice and Alex's own check-ins first, ahead of phase-based reasoning. Only pescatarian recipes are suggested.

**What Alex shows:** the limits of phase labeling. Our LH-based method left many days unclassified, and a consumer app should be at least that cautious.

### Sophie Williams: brand new
Sophie has no cycle history, no devices and hasn't reported her energy yet. Tide shows onboarding, explains how estimates work, asks her to log a period, and gives general guidance only. Insights say there isn't enough data yet instead of showing empty or invented charts.

**What she shows:** first-run and missing-data states.

## Rules all personas follow

1. **Synthetic and labeled.** Every health reading in the prototype is marked as simulated.
2. **No zeros for missing data.** `null` in `personas.json` means not available. The app shows "not available" or "no sensor connected", never 0.
3. **No precise predictions without enough information.** Variable cycles get a window. No history gets no prediction at all.
4. **Phases are estimates.** Even for regular cycles, the app says "likely" and "estimated" and explains what the estimate is based on.
5. **Diet and allergies come first.** Meal plans, swap options and recommendations only include recipes that fit the persona's diet and allergies.
6. **No medical claims.** Tide gives general food guidance. It doesn't diagnose anything.

## What's in `personas.json`

Each persona has:

- `cycle`: mode (`regular`, `variable` or `none`), typical length, synthetic period start days, and history lengths
- `devices`: which simulated devices are connected
- `prefs`: diet, allergies, cooking time and goals
- `energy`, `glucose`: example self-report and example reading (`null` if unavailable)
- `rec`: the recommended meal and which meal slot it fills
- `plan`: a five-day synthetic meal plan that fits the persona's diet
- `diary`: a synthetic week of food and check-in entries
- `health`: example wearable readings and notes (`null` for no wearable)
- `insights`: how many cycles of history exist, the headline takeaway, and which insight charts have enough data to show

Dates in the file are day numbers counted from Nov 1, 2026, and the prototype's "today" is Dec 16, 2026.
