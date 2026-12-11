Michelson Speed-of-light Measurements
================
(Your name here)
2020-

- [Grading Rubric](#grading-rubric)
  - [Individual](#individual)
  - [Submission](#submission)
    - [**q1** Re-create the following table (from Michelson (1880),
      pg. 139) using `df_michelson` and `dplyr`. Note that your values
      *will not* match those of Michelson *exactly*; why might this
      be?](#q1-re-create-the-following-table-from-michelson-1880-pg-139-using-df_michelson-and-dplyr-note-that-your-values-will-not-match-those-of-michelson-exactly-why-might-this-be)
    - [**q2** Create a new variable `VelocityVacuum` with the $+92$ km/s
      adjustment to `Velocity`. Assign this new dataframe to
      `df_q2`.](#q2-create-a-new-variable-velocityvacuum-with-the-92-kms-adjustment-to-velocity-assign-this-new-dataframe-to-df_q2)
    - [**q3** Compare Michelson’s speed of light estimate against the
      modern speed of light value. Is Michelson’s estimate of the error
      (his uncertainty) greater or less than the true
      error?](#q3-compare-michelsons-speed-of-light-estimate-against-the-modern-speed-of-light-value-is-michelsons-estimate-of-the-error-his-uncertainty-greater-or-less-than-the-true-error)
    - [**q4** Inspect the following plot with the `Real` Michelson data
      and `Simulated` data from a probability model. Document the
      similarities and differences between the data under *observe*
      below.](#q4-inspect-the-following-plot-with-the-real-michelson-data-and-simulated-data-from-a-probability-model-document-the-similarities-and-differences-between-the-data-under-observe-below)
    - [**q5** You have access to a few other variables. Construct **at
      least three** visualizations of `VelocityVacuum` against these
      other factors. Are there other patterns in the data that might
      help explain the difference between Michelson’s estimate and
      `LIGHTSPEED_VACUUM`?](#q5-you-have-access-to-a-few-other-variables-construct-at-least-three-visualizations-of-velocityvacuum-against-these-other-factors-are-there-other-patterns-in-the-data-that-might-help-explain-the-difference-between-michelsons-estimate-and-lightspeed_vacuum)
  - [Bibliography](#bibliography)

*Purpose*: When studying physical problems, there is an important
distinction between *error* and *uncertainty*. The primary purpose of
this challenge is to dip our toes into these factors by analyzing a real
dataset.

*Reading*: [Experimental Determination of the Velocity of
Light](https://play.google.com/books/reader?id=343nAAAAMAAJ&hl=en&pg=GBS.PA115)
(Optional)

<!-- include-rubric -->

# Grading Rubric

<!-- -------------------------------------------------- -->

Unlike exercises, **challenges will be graded**. The following rubrics
define how you will be graded, both on an individual and team basis.

## Individual

<!-- ------------------------- -->

| Category | Needs Improvement | Satisfactory |
|----|----|----|
| Effort | Some task **q**’s left unattempted | All task **q**’s attempted |
| Observed | Did not document observations, or observations incorrect | Documented correct observations based on analysis |
| Supported | Some observations not clearly supported by analysis | All observations clearly supported by analysis (table, graph, etc.) |
| Assessed | Observations include claims not supported by the data, or reflect a level of certainty not warranted by the data | Observations are appropriately qualified by the quality & relevance of the data and (in)conclusiveness of the support |
| Specified | Uses the phrase “more data are necessary” without clarification | Any statement that “more data are necessary” specifies which *specific* data are needed to answer what *specific* question |
| Code Styled | Violations of the [style guide](https://style.tidyverse.org/) hinder readability | Code sufficiently close to the [style guide](https://style.tidyverse.org/) |

## Submission

<!-- ------------------------- -->

Make sure to commit both the challenge report (`report.md` file) and
supporting files (`report_files/` folder) when you are done! Then submit
a link to Canvas. **Your Challenge submission is not complete without
all files uploaded to GitHub.**

``` r
# Libraries
library(tidyverse)
library(googlesheets4)

url <- "https://docs.google.com/spreadsheets/d/1av_SXn4j0-4Rk0mQFik3LLr-uf0YdA06i3ugE6n-Zdo/edit?usp=sharing"

# Parameters
LIGHTSPEED_VACUUM    <- 299792.458 # Exact speed of light in a vacuum (km / s)
LIGHTSPEED_MICHELSON <- 299944.00  # Michelson's speed estimate (km / s)
LIGHTSPEED_PM        <- 51         # Michelson error estimate (km / s)
```

*Background*: In 1879 Albert Michelson led an experimental campaign to
measure the speed of light. His approach was a development upon the
method of Foucault\[3\], and resulted in a new estimate of
$v_0 = 299944 \pm 51$ kilometers per second (in a vacuum). This is very
close to the modern *exact* value of 2.9979246^{5}. In this challenge,
you will analyze Michelson’s original data, and explore some of the
factors associated with his experiment.

I’ve already copied Michelson’s data from his 1880 publication; the code
chunk below will load these data from a public googlesheet.

*Aside*: The speed of light is *exact* (there is **zero error** in the
value `LIGHTSPEED_VACUUM`) because the meter is actually
[*defined*](https://en.wikipedia.org/wiki/Metre#Speed_of_light_definition)
in terms of the speed of light!

``` r
## Note: No need to edit this chunk!
gs4_deauth()
ss <- gs4_get(url)
df_michelson <-
  read_sheet(ss) %>%
  select(Date, Distinctness, Temp, Velocity) %>%
  mutate(Distinctness = as_factor(Distinctness))
```

    ## ✔ Reading from "michelson1879".

    ## ✔ Range 'Sheet1'.

``` r
df_michelson %>% glimpse()
```

    ## Rows: 100
    ## Columns: 4
    ## $ Date         <dttm> 1879-06-05, 1879-06-07, 1879-06-07, 1879-06-07, 1879-06-…
    ## $ Distinctness <fct> 3, 2, 2, 2, 2, 2, 3, 3, 3, 3, 2, 2, 2, 2, 2, 1, 3, 3, 2, …
    ## $ Temp         <dbl> 76, 72, 72, 72, 72, 72, 83, 83, 83, 83, 83, 90, 90, 71, 7…
    ## $ Velocity     <dbl> 299850, 299740, 299900, 300070, 299930, 299850, 299950, 2…

*Data dictionary*:

- `Date`: Date of measurement
- `Distinctness`: Distinctness of measured images: 3 = good, 2 = fair, 1
  = poor
- `Temp`: Ambient temperature (Fahrenheit)
- `Velocity`: Measured speed of light (km / s)

### **q1** Re-create the following table (from Michelson (1880), pg. 139) using `df_michelson` and `dplyr`. Note that your values *will not* match those of Michelson *exactly*; why might this be?

| Distinctness | n   | MeanVelocity |
|--------------|-----|--------------|
| 3            | 46  | 299860       |
| 2            | 39  | 299860       |
| 1            | 15  | 299810       |

``` r
## TODO: Compute summaries
df_q1 <- df_michelson |> 
  group_by(Distinctness) |> 
  summarise(
    n = n(),
    MeanVelocity = mean(Velocity)
  )

df_q1 %>%
  arrange(desc(Distinctness)) %>%
  knitr::kable()
```

| Distinctness |   n | MeanVelocity |
|:-------------|----:|-------------:|
| 3            |  46 |     299861.7 |
| 2            |  39 |     299858.5 |
| 1            |  15 |     299808.0 |

**Observations**: - Write your observations here!:

- This table groups together the data from Michelsons experiments. It
  groups the data together by distinctness, which is a measure of how
  good the images were for a specific measurement. We can see that
  Michelson has a low number of poor measurements, most of his
  measurements were pretty good (2-3).

- The mean velocity of the good (2-3) distinctness groups was quite
  similar, only a difference of around 3 km/s

  - Weirdly the poor images (distinctness 1) have a mean that is a bit
    closer to the true speed of light than the good ones. There are only
    15 of them though so I don’t read too much into it.

- Why might your table differ from Michelson’s?:

- My table values differ slightly from Michelson’s. Looking closer at
  Michelson’s table, all of the values are seem to be nice, rounded
  numbers to the closest multiple of 10. I think Michelson might have
  taken the true mean velocities and rounded them to make math a little
  easier down the road. If I were to round the numbers I got to the
  nearest 10 (or 5), then my table would match Michelson’s exactly.

The `Velocity` values in the dataset are the speed of light *in air*;
Michelson introduced a couple of adjustments to estimate the speed of
light in a vacuum. In total, he added $+92$ km/s to his mean estimate
for `VelocityVacuum` (from Michelson (1880), pg. 141). While the
following isn’t fully rigorous ($+92$ km/s is based on the mean
temperature), we’ll simply apply this correction to all the observations
in the dataset.

### **q2** Create a new variable `VelocityVacuum` with the $+92$ km/s adjustment to `Velocity`. Assign this new dataframe to `df_q2`.

``` r
## TODO: Adjust the data, assign to df_q2
df_q2 <- df_michelson |> 
  mutate(VelocityVacuum = Velocity + 92)

df_q2
```

    ## # A tibble: 100 × 5
    ##    Date                Distinctness  Temp Velocity VelocityVacuum
    ##    <dttm>              <fct>        <dbl>    <dbl>          <dbl>
    ##  1 1879-06-05 00:00:00 3               76   299850         299942
    ##  2 1879-06-07 00:00:00 2               72   299740         299832
    ##  3 1879-06-07 00:00:00 2               72   299900         299992
    ##  4 1879-06-07 00:00:00 2               72   300070         300162
    ##  5 1879-06-07 00:00:00 2               72   299930         300022
    ##  6 1879-06-07 00:00:00 2               72   299850         299942
    ##  7 1879-06-09 00:00:00 3               83   299950         300042
    ##  8 1879-06-09 00:00:00 3               83   299980         300072
    ##  9 1879-06-09 00:00:00 3               83   299980         300072
    ## 10 1879-06-09 00:00:00 3               83   299880         299972
    ## # ℹ 90 more rows

As part of his study, Michelson assessed the various potential sources
of error, and provided his best-guess for the error in his
speed-of-light estimate. These values are provided in
`LIGHTSPEED_MICHELSON`—his nominal estimate—and
`LIGHTSPEED_PM`—plus/minus bounds on his estimate. Put differently,
Michelson believed the true value of the speed-of-light probably lay
between `LIGHTSPEED_MICHELSON - LIGHTSPEED_PM` and
`LIGHTSPEED_MICHELSON + LIGHTSPEED_PM`.

Let’s introduce some terminology:\[2\]

- **Error** is the difference between a true value and an estimate of
  that value; for instance `LIGHTSPEED_VACUUM - LIGHTSPEED_MICHELSON`.
- **Uncertainty** is an analyst’s *assessment* of the error.

Since a “true” value is often not known in practice, one generally does
not know the error. The best they can do is quantify their degree of
uncertainty. We will learn some means of quantifying uncertainty in this
class, but for many real problems uncertainty includes some amount of
human judgment.\[2\]

### **q3** Compare Michelson’s speed of light estimate against the modern speed of light value. Is Michelson’s estimate of the error (his uncertainty) greater or less than the true error?

``` r
## TODO: Compare Michelson's estimate and error against the true value
LIGHTSPEED_VACUUM - LIGHTSPEED_MICHELSON
```

    ## [1] -151.542

``` r
LIGHTSPEED_PM
```

    ## [1] 51

**Observations**:

\- Is Michelson’s estimate of the error (his uncertainty) greater or
less than the true error?:

- MIchelson’s estimate of the error is less than the true error.

- Make a quantitative comparison between Michelson’s uncertainty and his
  error:

- Michelson thought that the maximum error in either direction (plus or
  minus) was 51 km/s. If we subtract Michelson’s estimated speed of
  light from the true value of the speed of light, we get about -150.
  This means that Michelson estimated a speed of light that was about
  150 km/s greater than the true speed of light. His error estimate was
  about 3 times smaller than his actual error. His stated uncertainty
  was 51 km/s and his actual error was about 150 km/s.

The following plot shows all of Michelson’s data as a [control
chart](https://en.wikipedia.org/wiki/Control_chart); this sort of plot
is common in manufacturing, where it is used to help determine if a
manufacturing process is under [statistical
control](https://en.wikipedia.org/wiki/Statistical_process_control).
Each dot is one of Michelson’s measurements, and the grey line connects
the mean taken for each day. The same plot also shows simulated data
using a probability model. We’ll get into statistics later in the
course; for now, let’s focus on understanding what real and simulated
data tend to look like.

### **q4** Inspect the following plot with the `Real` Michelson data and `Simulated` data from a probability model. Document the similarities and differences between the data under *observe* below.

``` r
## Note: No need to edit this chunk!
## Calibrate simulated data
v_mean <-
  df_q2 %>%
  summarize(m = mean(VelocityVacuum)) %>%
  pull(m)
v_sd <-
  df_q2 %>%
  summarize(s = sd(VelocityVacuum)) %>%
  pull(s)

## Visualize
set.seed(101)
df_q2 %>%
  mutate(Simulated = rnorm(n(), mean = v_mean, sd = v_sd)) %>%
  rename(Real = VelocityVacuum) %>%
  pivot_longer(
    cols = c(Simulated, Real),
    names_to = "source",
    values_to = "velocity"
  ) %>%

  ggplot(aes(Date, velocity)) +
  geom_hline(
    yintercept = LIGHTSPEED_MICHELSON,
    linetype = "dotted"
  ) +
  geom_hline(
    yintercept = LIGHTSPEED_MICHELSON - LIGHTSPEED_PM,
    linetype = "dashed"
  ) +
  geom_hline(
    yintercept = LIGHTSPEED_MICHELSON + LIGHTSPEED_PM,
    linetype = "dashed"
  ) +

  geom_line(
    data = . %>%
      group_by(Date, source) %>%
      summarize(velocity_mean = mean(velocity)),
    mapping = aes(y = velocity_mean),
    color = "grey50"
  ) +
  geom_point(
    mapping = aes(y = velocity),
    size = 0.8
  ) +

  facet_grid(source~.) +
  theme_minimal() +
  labs(
    x = "Date of Measurement (1879)",
    y = "Velocity (in Vacuum)"
  )
```

    ## `summarise()` has regrouped the output.
    ## ℹ Summaries were computed grouped by Date and source.
    ## ℹ Output is grouped by Date.
    ## ℹ Use `summarise(.groups = "drop_last")` to silence this message.
    ## ℹ Use `summarise(.by = c(Date, source))` for per-operation grouping
    ##   (`?dplyr::dplyr_by`) instead.

![](c02-michelson-assignment_files/figure-gfm/q4-cf-real-simulated-1.png)<!-- -->

**Observations**:

- Similarities
  - Both panels are centered on the dotted line. That’s kind of a given
    since the simulated data was made using the mean and sd of the real
    data, so it has to land in the same place.
  - The range is about the same. Roughly half the points are inside the
    dashed band in both, and both reach about 150 km/s from the line at
    the extremes.
  - Neither one trends with date. A line fit through either panel would
    be close to flat, so Michelson’s measurements were not drifting
    further from the true value as the month went on.
- Differences
  - The real points line up in horizontal rows. It looks like the real
    measurements were rounded (to the nearest 10 km/s or so) so a lot of
    them land on the exact same value. The simulated dots are all at
    slightly different heights because rnorm doesn’t round.
  - The real data is correlated within days. Points from the same day
    sit close to each other, so the grey line jumps around more in the
    real panel. There are days where every real point is above the
    dotted line and days where every point is below it. That doesn’t
    really happen in the simulated panel. I think something about the
    setup on a given day (temp, alignment, whatever) shifted all of that
    day’s readings together. rnorm has no idea what a day is so it can’t
    do that.
  - The real data has a couple bigger outliers. The lowest real point is
    down near 299700 and the highest is over 300150, the simulated data
    doesn’t reach quite that far either way.
  - The first couple weeks of real data look noisier than the rest.
    After around mid June the real points hug the line more. The
    simulated data is equally noisy the whole time. My guess is he got
    better at running the experiment.
- Also worth pointing out that the true speed of light (about 299792)
  isn’t on this plot at all. It would be about 150 km/s below the dotted
  line, way outside the dashed band. You can’t tell that from either
  panel because both are centered on Michelson’s number, so the scatter
  here tells you about his uncertainty and nothing about his actual
  error.

### **q5** You have access to a few other variables. Construct **at least three** visualizations of `VelocityVacuum` against these other factors. Are there other patterns in the data that might help explain the difference between Michelson’s estimate and `LIGHTSPEED_VACUUM`?

``` r
df_q2 |>
  ggplot(mapping = aes(x = Temp, y = VelocityVacuum, colour = Distinctness)) +
  geom_point(size = 2) +
  geom_hline(yintercept = LIGHTSPEED_VACUUM, linetype = "dotted") +
  geom_hline(yintercept = LIGHTSPEED_MICHELSON, linetype = "dashed")
```

![](c02-michelson-assignment_files/figure-gfm/q5-temp-1.png)<!-- -->

``` r
df_q2 |>
  ggplot(mapping = aes(x = Distinctness, y = VelocityVacuum)) +
  geom_point(alpha = 0.4) +
  geom_point(
    data = df_q2 |>
      group_by(Distinctness) |>
      summarise(VelocityVacuum = mean(VelocityVacuum)),
    size = 4,
    colour = "red"
  ) +
  geom_hline(yintercept = LIGHTSPEED_VACUUM, linetype = "dotted") +
  geom_hline(yintercept = LIGHTSPEED_MICHELSON, linetype = "dashed")
```

![](c02-michelson-assignment_files/figure-gfm/q5-distinctness-1.png)<!-- -->

``` r
df_q2 |>
  ggplot(mapping = aes(x = Distinctness, y = Temp)) +
  geom_point(alpha = 0.4) +
  geom_point(
    data = df_q2 |>
      group_by(Distinctness) |>
      summarise(Temp = mean(Temp)),
    size = 4,
    colour = "red"
  )
```

![](c02-michelson-assignment_files/figure-gfm/q5-temp-distinctness-1.png)<!-- -->

``` r
df_q2 |>
  group_by(Date) |>
  summarise(
    n = n(),
    MeanTemp = mean(Temp),
    MeanVelocity = mean(VelocityVacuum)
  ) |>
  ggplot(mapping = aes(x = Date, y = MeanVelocity)) +
  geom_line(colour = "grey50") +
  geom_point(mapping = aes(size = n, colour = MeanTemp)) +
  geom_hline(yintercept = LIGHTSPEED_VACUUM, linetype = "dotted") +
  geom_hline(yintercept = LIGHTSPEED_MICHELSON, linetype = "dashed")
```

![](c02-michelson-assignment_files/figure-gfm/q5-daily-1.png)<!-- -->

**Observations**:

- In all the plots, dotted line = true speed of light, dashed line =
  Michelson’s estimate.
- Velocity vs temp
  - I would not claim a trend from this plot. The points on the cold end
    (60s F) sit slightly lower and the hot end (85-90 F) slightly
    higher, but the vertical scatter at any single temperature is well
    over 100 km/s, which is larger than the apparent shift across the
    whole temperature range. The cloud looks like noise to me.
  - Grouping into temperature bands does give a higher average at the
    hot end, but with this much scatter and only 100 measurements I
    cannot tell that apart from chance by eye.
  - This is kind of interesting because the +92 km/s air correction was
    based on the mean temp. If the correction actually depends on temp
    (hotter air is thinner so it should slow light down less) then using
    one number for every measurement leaves some temp dependent error
    behind. Even the cold readings are still mostly 100+ km/s too high
    though, so temp only explains a small chunk of the gap.
- Velocity vs distinctness
  - Weirdly the poor images (1) have a lower mean (the red dot is around
    299900 vs around 299950 for the other two) and are a bit closer to
    the true value than the good ones. Opposite of what I expected. But
    there’s way fewer points in the 1 column and the individual points
    overlap a ton between the groups, so I don’t buy it as a real
    effect. All three groups are still almost entirely above the true
    value anyway.
  - The third plot is why I’m skeptical. Distinctness and temp are tied
    together, the poor image days were colder on average (red dot around
    70 F) and the good image days were hotter (red dot near 80 F). So
    the “poor images are lower” thing could just be the temp trend
    showing up again. I can’t untangle them with this data. I’d need
    distinctness 1 readings on hot days and distinctness 3 readings on
    cold days to separate the two.
- Daily means
  - Every single day’s mean is above the true value. Even the days with
    10 measurements. The lowest day (around June 12) is still about 40
    km/s too high. If this was random noise you’d expect roughly as many
    days under as over. So the error is systematic, it’s not just
    scatter.
  - The hotter days (lighter dots) do tend to sit higher which matches
    the temp plot, but the cold days are biased high too.
- Overall none of the variables I have explain the 150 km/s gap. Temp
  moves things by a few tens of km/s and distinctness doesn’t seem to
  matter once you account for temp, but every day, every temp, every
  distinctness level is too high. So whatever is wrong was the same for
  the whole experiment and isn’t in this dataset, something like the
  measured distance between the mirrors or the tuning fork he used to
  get the mirror rotation speed. That’s also why his +-51 was too small.
  The scatter in the data only tells you about the random part of the
  error, a bias in the apparatus is invisible from inside the data.
  Taking more of the same measurements wouldn’t help, he’d need to
  independently re-check those calibrations (like re-measuring the
  baseline distance a different way).

## Bibliography

- \[1\] Michelson, [Experimental Determination of the Velocity of
  Light](https://play.google.com/books/reader?id=343nAAAAMAAJ&hl=en&pg=GBS.PA115)
  1880) 
- \[2\] Henrion and Fischhoff, [Assessing Uncertainty in Physical
  Constants](https://www.cmu.edu/epp/people/faculty/research/Fischoff-Henrion-Assessing%20uncertainty%20in%20physical%20constants.pdf)
  1986) 
- \[3\] BYU video about a [Fizeau-Foucault
  apparatus](https://www.youtube.com/watch?v=Ik5ORaaeaME), similar to
  what Michelson used.
