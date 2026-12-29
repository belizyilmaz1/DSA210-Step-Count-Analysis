# DSA210-Step-Count-Analysis
A statistical analysis of my daily step counts across different lifestyle contexts, including exam periods, regular academic weeks, holidays, and time spent at home.
### Do I walk faster when headphone audio is playing?

**Beliz Yılmaz · Sabancı University · DSA 210**  
[Read the eight-slide story](Final_Presentation.pdf) · [Daily pairs](walking.csv)

## Explore the notebooks

1. [Exploratory Data Analysis](Beliz_Exploratory_Data_Analysis.ipynb)
2. [Hypothesis Testing](Beliz_Hypothesis_Testing.ipynb)
3. [Machine Learning](Beliz_Machine_Learning.ipynb)

## Motivation

I can imagine two reasons for a faster walk with headphones. Audio might change my pace. Or I might put my headphones on when I already have somewhere to be. My Apple Health history gives me a way to explore the second possibility.

**On 225 of 359 days, I walked faster during samples with logged audio.** Across those 359 days, my daily median speeds averaged 4.43 km/h with audio and 4.23 km/h with no nearby audio log. The gap was **+0.196 km/h** (95% cluster bootstrap interval +0.126 to +0.266), about 4.6% of the no-log average.

## What is a fair comparison?

I combined walking speed, step length and headphone audio intervals from my own Apple Health export (2020–2026). I kept days with both conditions, took the median speed in each condition and subtracted the no-log median from the audio median. A day with 50 readings gets the same weight as a day with five.

The recording windows differed. Daily median sample lengths averaged **39 seconds with audio and 23 seconds without a nearby log**. A walk across a room and a walk down a street could look very different in these data. I tried stricter comparisons.

## Did the gap shrink because I dropped days?

Only 186 days had both conditions in the same three-hour window and recording-duration range. I recalculated the original comparison on those exact days.

The gap actually rose to **+0.222** when I restricted the sample to those days. Matching within them brought it down to **+0.106 km/h** (95% interval −0.007 to +0.217). That is a **52% reduction**. The estimated reduction was 0.116 km/h (95% interval 0.021 to 0.208).

The result depends on which samples I compare. Timing, recording length and the weighting of samples matter. The stricter estimate is compatible with zero and with a modest positive difference.

## Two more clues

- **Step length.** On the original 359 days, the mean paired difference was +1.84 cm (95% interval +0.97 to +2.73). The device estimates both measures, so shared measurement errors are possible.
- **Year.** The gap was +0.168 km/h through 2025 and +0.301 in 2026. The first year has just one paired day. These exploratory splits cannot establish a trend.

## What I can conclude

I tend to record faster walks with headphone audio. I cannot tell whether listening made me speed up. Route, urgency, company and device coverage could explain the association. An audio log cannot identify music or confirm that I was listening. A better follow-up would randomize audio across repeated walks on the same route at the same hour.

## Can I predict my pace?

I used only summaries of no-log walks to estimate the same day's median speed with audio. I trained on 283 days through 2025 and evaluated on 76 days in 2026. Ridge regression had the lowest mean absolute error (0.441 km/h versus 0.481 for the training mean and 0.484 for a random forest). Its test R² was just 0.006, so most day-to-day variation remained unexplained.

## Run the notebooks

Keep walking.csv beside the three notebooks. Each notebook runs independently from top to bottom with Python 3.12 and the following packages.

```bash
python -m pip install numpy pandas matplotlib scipy scikit-learn jupyter
```

All charts and outputs are embedded. The public CSV supports the calculations from daily summaries onward. The raw Apple Health export is private. Exact timestamps and device identifiers are omitted.

## Question and hypothesis

For days with observations under both conditions, let D be the median speed with recorded headphone audio minus the median speed with no nearby audio log. My primary null is that the expected D is zero. The two-sided alternative is that it differs from zero. I expected a positive gap. This is an exploratory, observational study of one person. The analysis was developed with access to the data.

## From intervals to days

| Stage | Count | Rule |
|---|---:|---|
| Walking speed | 38,146 | km/h |
| Step length | 38,143 | cm |
| Headphone audio exposure | 28,174 | only timestamps used for classification |
| Paired speed and length | 38,143 | exact start and end match |
| Eligible walking samples | 38,136 | positive duration, same calendar day |
| Full audio coverage | 2,109 | one merged interval covers the full sample |
| Clear of nearby logs | 34,628 | no overlapping log and at least five minutes from adjacent logs |
| Excluded | 1,399 | partial overlap or too close to a boundary |
| Samples on paired days | 9,265 | 2,052 audio and 7,213 clear |
| Paired days | 359 | at least one sample per condition |

I converted timestamps to Istanbul time throughout, removed duplicate measurement rows, and merged overlapping or touching audio intervals. The buffer reduces ambiguous labels near playback boundaries, at the cost of discarding some valid controls. A sample is a device interval, potentially one of many during a walk. Travel can shift a sample relative to local clock time.

## Example calculation

The first shared row has a median of 2.988 km/h with audio and 4.086 km/h without a nearby log. Its contribution is 2.988 − 4.086 = −1.098 km/h. There is just one audio sample that day. Requiring three observations per condition leaves 198 days and a mean difference of +0.251 km/h.

## Uncertainty

I grouped dates into non-overlapping seven-day periods starting at the first eligible walking date. For the primary estimate I sampled 180 occupied periods with replacement 10,000 times (seed 210). Each draw includes all paired days in each selected period, with repeats. I divided the sum of differences by the number of sampled days and used the 2.5th and 97.5th percentiles. Other analyses use their own occupied clusters. The paired reduction uses the day-level difference between the original and matched gaps.

The primary interval excludes zero. Dependence within periods is preserved, but dependence across periods and long-term shifts could make the intervals too narrow. The intervals describe variability among observed periods, without accounting for systematic logging errors. As a secondary check, an exact two-sided sign test of equal chances of positive and negative differences gives p ≈ 0.0000018 (225 positive, 134 negative, zero ties). This tests direction, assumes independent days and does not test the mean. I prioritize the clustered interval. Secondary comparisons are exploratory with no multiplicity adjustment.

## Matching rules

- Time uses the sample start in eight three-hour windows starting at midnight.
- Duration uses seconds in [0,10), [10,30), [30,60), [60,120) and [120,∞). Duration measures the sample, not the whole trip.
- Within each day, keep cells containing both conditions, subtract their median speeds, then average the cell differences equally. The strictest comparison crosses time and duration. Days with no valid cell are missing. Matching changes weights and can condition on a feature affected by pace.
- The 10-second check instead drops shorter samples and repeats the daily calculation. The step-length analysis uses the original daily groups.

## Files and units

| File or field | Meaning |
|---|---|
| walking.csv | One row per paired day, in chronological order |
| speed, length, seconds | Daily medians in km/h, cm and seconds |
| n | Number of samples |
| _audio, _clear | Full coverage and no nearby log, respectively |
| time_match, duration_match, both_match, long_only | Daily speed differences in km/h under each rule. Blank means ineligible |
| year, cluster | Calendar year and sequential occupied period ID. Missing periods are skipped |
