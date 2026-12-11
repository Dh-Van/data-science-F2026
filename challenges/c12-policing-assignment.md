Massachusetts Highway Stops
================
(Your name here)
2020-

- [Grading Rubric](#grading-rubric)
  - [Individual](#individual)
  - [Submission](#submission)
- [Setup](#setup)
  - [**q1** Go to the Stanford Open Policing Project page and download
    the Massachusetts State Police records in `Rds` format. Move the
    data to your `data` folder and match the `filename` to load the
    data.](#q1-go-to-the-stanford-open-policing-project-page-and-download-the-massachusetts-state-police-records-in-rds-format-move-the-data-to-your-data-folder-and-match-the-filename-to-load-the-data)
- [EDA](#eda)
  - [**q2** Do your “first checks” on the dataset. What are the basic
    facts about this
    dataset?](#q2-do-your-first-checks-on-the-dataset-what-are-the-basic-facts-about-this-dataset)
  - [**q3** Check the set of factor levels for `subject_race` and
    `raw_Race`. What do you note about overlap / difference between the
    two
    sets?](#q3-check-the-set-of-factor-levels-for-subject_race-and-raw_race-what-do-you-note-about-overlap--difference-between-the-two-sets)
  - [**q4** Check whether `subject_race` and `raw_Race` match for a
    large fraction of cases. Which of the two hypotheses above is most
    likely, based on your
    results?](#q4-check-whether-subject_race-and-raw_race-match-for-a-large-fraction-of-cases-which-of-the-two-hypotheses-above-is-most-likely-based-on-your-results)
  - [Vis](#vis)
    - [**q5** Compare the *arrest rate*—the fraction of total cases in
      which the subject was arrested—across different factors. Create as
      many visuals (or tables) as you need, but make sure to check the
      trends across all of the `subject` variables. Answer the questions
      under *observations*
      below.](#q5-compare-the-arrest-ratethe-fraction-of-total-cases-in-which-the-subject-was-arrestedacross-different-factors-create-as-many-visuals-or-tables-as-you-need-but-make-sure-to-check-the-trends-across-all-of-the-subject-variables-answer-the-questions-under-observations-below)
- [Modeling](#modeling)
  - [**q6** Run the following code and interpret the regression
    coefficients. Answer the the questions under *observations*
    below.](#q6-run-the-following-code-and-interpret-the-regression-coefficients-answer-the-the-questions-under-observations-below)
  - [**q7** Re-fit the logistic regression from q6 setting `"white"` as
    the reference level for `subject_race`. Interpret the the model
    terms and answer the questions
    below.](#q7-re-fit-the-logistic-regression-from-q6-setting-white-as-the-reference-level-for-subject_race-interpret-the-the-model-terms-and-answer-the-questions-below)
  - [**q8** Re-fit the model using a factor indicating the presence of
    contraband in the subject’s vehicle. Answer the questions under
    *observations*
    below.](#q8-re-fit-the-model-using-a-factor-indicating-the-presence-of-contraband-in-the-subjects-vehicle-answer-the-questions-under-observations-below)
  - [**q9** Go deeper: Pose at least one more question about the data
    and fit at least one more model in support of answering that
    question.](#q9-go-deeper-pose-at-least-one-more-question-about-the-data-and-fit-at-least-one-more-model-in-support-of-answering-that-question)
  - [Further Reading](#further-reading)

*Purpose*: In this last challenge we’ll focus on using logistic
regression to study a large, complicated dataset. Interpreting the
results of a model can be challenging—both in terms of the statistics
and the real-world reasoning—so we’ll get some practice in this
challenge.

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

*Background*: We’ll study data from the [Stanford Open Policing
Project](https://openpolicing.stanford.edu/data/), specifically their
dataset on Massachusetts State Patrol police stops.

``` r
library(tidyverse)
```

    ## ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ## ✔ dplyr     1.2.1     ✔ readr     2.2.0
    ## ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ## ✔ ggplot2   4.0.3     ✔ tibble    3.3.1
    ## ✔ lubridate 1.9.5     ✔ tidyr     1.3.2
    ## ✔ purrr     1.2.2     
    ## ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ## ✖ dplyr::filter() masks stats::filter()
    ## ✖ dplyr::lag()    masks stats::lag()
    ## ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
library(broom)
```

# Setup

<!-- -------------------------------------------------- -->

### **q1** Go to the [Stanford Open Policing Project](https://openpolicing.stanford.edu/data/) page and download the Massachusetts State Police records in `Rds` format. Move the data to your `data` folder and match the `filename` to load the data.

*Note*: An `Rds` file is an R-specific file format. The function
`readRDS` will read these files.

``` r
## TODO: Download the data, move to your data folder, and load it
filename <- "./data/ma_statewide_2020_04_01.rds"
df_data <- readRDS(filename)
```

# EDA

<!-- -------------------------------------------------- -->

### **q2** Do your “first checks” on the dataset. What are the basic facts about this dataset?

``` r
df_data %>% glimpse()
```

    ## Rows: 3,416,238
    ## Columns: 24
    ## $ raw_row_number             <chr> "1", "2", "3", "4", "5", "6", "7", "8", "9"…
    ## $ date                       <date> 2007-06-06, 2007-06-07, 2007-06-07, 2007-0…
    ## $ location                   <chr> "MIDDLEBOROUGH", "SEEKONK", "MEDFORD", "MED…
    ## $ county_name                <chr> "Plymouth County", "Bristol County", "Middl…
    ## $ subject_age                <int> 33, 36, 56, 37, 22, 34, 54, 31, 21, 56, 56,…
    ## $ subject_race               <fct> white, white, white, white, hispanic, white…
    ## $ subject_sex                <fct> male, male, female, male, female, male, mal…
    ## $ type                       <fct> vehicular, vehicular, vehicular, vehicular,…
    ## $ arrest_made                <lgl> FALSE, FALSE, FALSE, FALSE, FALSE, FALSE, F…
    ## $ citation_issued            <lgl> TRUE, FALSE, FALSE, FALSE, TRUE, TRUE, TRUE…
    ## $ warning_issued             <lgl> FALSE, TRUE, TRUE, TRUE, FALSE, FALSE, FALS…
    ## $ outcome                    <fct> citation, warning, warning, warning, citati…
    ## $ contraband_found           <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ contraband_drugs           <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ contraband_weapons         <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ contraband_alcohol         <lgl> FALSE, FALSE, FALSE, FALSE, FALSE, FALSE, F…
    ## $ contraband_other           <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ frisk_performed            <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ search_conducted           <lgl> FALSE, TRUE, FALSE, FALSE, FALSE, FALSE, FA…
    ## $ search_basis               <fct> NA, other, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ reason_for_stop            <chr> "Speed", NA, NA, NA, NA, "Speed", NA, NA, N…
    ## $ vehicle_type               <chr> "Passenger", "Commercial", "Passenger", "Co…
    ## $ vehicle_registration_state <fct> MA, MA, MA, MA, MA, MA, MA, MA, MA, MA, MA,…
    ## $ raw_Race                   <chr> "White", "White", "White", "White", "Hispan…

``` r
df_data %>%
  summarize(
    n_stops = n(),
    first_date = min(date, na.rm = TRUE),
    last_date = max(date, na.rm = TRUE),
    arrest_rate = mean(arrest_made, na.rm = TRUE)
  )
```

    ## # A tibble: 1 × 4
    ##   n_stops first_date last_date  arrest_rate
    ##     <int> <date>     <date>           <dbl>
    ## 1 3416238 2007-01-01 2015-12-31      0.0269

**Observations**:

- What are the basic facts about this dataset?
- 3,416,238 rows and 24 columns. One row is one traffic stop by the
  Massachusetts State Police.
- The stops run from 2007-01-01 to 2015-12-31, so nine years.
- The overall arrest rate is 2.69%, so arrests are rare.
- Many columns are logical flags for what happened in the stop:
  arrest_made, citation_issued, warning_issued, search_conducted,
  frisk_performed, and five contraband columns.
- contraband_found is NA for about 98% of rows. It is only recorded when
  a search happened.
- subject_race, subject_sex, type, outcome and search_basis are factors.
  subject_age is an integer running 10 to 94.

Note that we have both a `subject_race` and `race_Raw` column. There are
a few possibilities as to what `race_Raw` represents:

- `race_Raw` could be the race of the police officer in the stop
- `race_Raw` could be an unprocessed version of `subject_race`

Let’s try to distinguish between these two possibilities.

### **q3** Check the set of factor levels for `subject_race` and `raw_Race`. What do you note about overlap / difference between the two sets?

``` r
## TODO: Determine the factor levels for subject_race and raw_Race
levels(df_data$subject_race)
```

    ## [1] "asian/pacific islander" "black"                  "hispanic"              
    ## [4] "white"                  "other"                  "unknown"

``` r
df_data %>% distinct(raw_Race) %>% arrange(raw_Race)
```

    ## # A tibble: 9 × 1
    ##   raw_Race                                     
    ##   <chr>                                        
    ## 1 A                                            
    ## 2 American Indian or Alaskan Native            
    ## 3 Asian or Pacific Islander                    
    ## 4 Black                                        
    ## 5 Hispanic                                     
    ## 6 Middle Eastern or East Indian (South Asian)  
    ## 7 None - for no operator present citations only
    ## 8 White                                        
    ## 9 <NA>

**Observations**:

- What are the unique values for `subject_race`?
- asian/pacific islander, black, hispanic, white, other, unknown. Six
  levels.
- What are the unique values for `raw_Race`?
- A, American Indian or Alaskan Native, Asian or Pacific Islander,
  Black, Hispanic, Middle Eastern or East Indian (South Asian), None -
  for no operator present citations only, White. Eight values.
- What is the overlap between the two sets?
- Black, Hispanic and White appear in both, differing only in
  capitalization.
- What is the difference between the two sets?
- raw_Race has finer categories that subject_race does not: American
  Indian or Alaskan Native, Middle Eastern or East Indian, and the None
  placeholder. subject_race has other and unknown, which raw_Race does
  not.

### **q4** Check whether `subject_race` and `raw_Race` match for a large fraction of cases. Which of the two hypotheses above is most likely, based on your results?

*Note*: Just to be clear, I’m *not* asking you to do a *statistical*
hypothesis test.

``` r
## TODO: Devise your own way to test the hypothesis posed above.
df_data %>%
  count(subject_race, raw_Race, sort = TRUE)
```

    ## # A tibble: 9 × 3
    ##   subject_race           raw_Race                                            n
    ##   <fct>                  <chr>                                           <int>
    ## 1 white                  White                                         2529780
    ## 2 black                  Black                                          351610
    ## 3 hispanic               Hispanic                                       338317
    ## 4 asian/pacific islander Asian or Pacific Islander                      102292
    ## 5 asian/pacific islander Middle Eastern or East Indian (South Asian)     64550
    ## 6 unknown                None - for no operator present citations only   17017
    ## 7 other                  American Indian or Alaskan Native               11006
    ## 8 <NA>                   <NA>                                             1664
    ## 9 other                  A                                                   2

``` r
df_data %>%
  filter(!is.na(subject_race), !is.na(raw_Race)) %>%
  summarize(
    match_rate = mean(tolower(as.character(subject_race)) == tolower(raw_Race))
  )
```

    ## # A tibble: 1 × 1
    ##   match_rate
    ##        <dbl>
    ## 1      0.943

**Observations**

Between the two hypotheses:

- `race_Raw` could be the race of the police officer in the stop
- `race_Raw` could be an unprocessed version of `subject_race`

which is most plausible, based on your results?

- raw_Race is an unprocessed version of subject_race.
- The two columns match exactly, ignoring capitalization, in 94.3% of
  stops.
- The cross-tab is the stronger evidence. There are only 9 distinct
  combinations of the two columns, and each raw_Race value maps to
  exactly one subject_race value. Middle Eastern or East Indian goes to
  asian/pacific islander, American Indian goes to other, and the None
  placeholder goes to unknown.
- If raw_Race were the officer’s race, officer and driver race would
  vary independently and I would see most of the 48 possible
  combinations, not 9.

## Vis

<!-- ------------------------- -->

### **q5** Compare the *arrest rate*—the fraction of total cases in which the subject was arrested—across different factors. Create as many visuals (or tables) as you need, but make sure to check the trends across all of the `subject` variables. Answer the questions under *observations* below.

(Note: Create as many chunks and visuals as you need)

``` r
df_data %>%
  filter(!is.na(arrest_made), !is.na(subject_age)) %>%
  group_by(subject_age) %>%
  summarize(n = n(), arrest_rate = mean(arrest_made)) %>%
  filter(n > 500) %>%
  ggplot(aes(subject_age, arrest_rate)) +
  geom_line() +
  labs(x = "Subject age", y = "Arrest rate")
```

![](c12-policing-assignment_files/figure-gfm/q5-age-1.png)<!-- -->

``` r
df_data %>%
  filter(!is.na(arrest_made), !is.na(subject_sex), !is.na(subject_race)) %>%
  group_by(subject_race, subject_sex) %>%
  summarize(n = n(), arrest_rate = mean(arrest_made), .groups = "drop") %>%
  ggplot(aes(subject_race, arrest_rate, fill = subject_sex)) +
  geom_col(position = "dodge") +
  coord_flip() +
  labs(x = NULL, y = "Arrest rate", fill = "Sex")
```

![](c12-policing-assignment_files/figure-gfm/q5-sex-race-1.png)<!-- -->

``` r
df_data %>%
  filter(!is.na(arrest_made), !is.na(subject_sex)) %>%
  group_by(subject_sex) %>%
  summarize(n = n(), arrest_rate = mean(arrest_made))
```

    ## # A tibble: 2 × 3
    ##   subject_sex       n arrest_rate
    ##   <fct>         <int>       <dbl>
    ## 1 male        2361589      0.0321
    ## 2 female      1038114      0.0154

``` r
df_data %>%
  filter(!is.na(arrest_made), !is.na(subject_race)) %>%
  group_by(subject_race) %>%
  summarize(n = n(), arrest_rate = mean(arrest_made))
```

    ## # A tibble: 6 × 3
    ##   subject_race                 n arrest_rate
    ##   <fct>                    <int>       <dbl>
    ## 1 asian/pacific islander  166794     0.0165 
    ## 2 black                   351536     0.0348 
    ## 3 hispanic                338213     0.0594 
    ## 4 white                  2529107     0.0224 
    ## 5 other                    11000     0.0282 
    ## 6 unknown                  17013     0.00406

**Observations**:

- How does `arrest_rate` tend to vary with `subject_age`?
  - It rises then falls. The rate climbs from about 2.2% in the late
    teens to a peak near 3.6% around age 25 to 30, then declines
    steadily to under 1% past 60.
  - The relationship is not monotonic, which matters later because the
    model fits age as a single straight line.
- How does `arrest_rate` tend to vary with `subject_sex`?
  - Men are arrested at about twice the rate of women, 3.21% against
    1.54%.
- How does `arrest_rate` tend to vary with `subject_race`?
  - Hispanic drivers have the highest rate at 5.94%, then black at
    3.48%, white at 2.24%, asian/pacific islander at 1.65%.
  - The unknown group is lowest at 0.41%, but those are mostly citations
    with no operator present, so it is not comparable.

# Modeling

<!-- -------------------------------------------------- -->

We’re going to use a model to study the relationship between `subject`
factors and arrest rate, but first we need to understand a bit more
about *dummy variables*

### **q6** Run the following code and interpret the regression coefficients. Answer the the questions under *observations* below.

``` r
## NOTE: No need to edit; inspect the estimated model terms.
fit_q6 <-
  glm(
    formula = arrest_made ~ subject_age + subject_race + subject_sex,
    data = df_data %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic")
      ),
    family = "binomial"
  )

fit_q6 %>% tidy()
```

    ## # A tibble: 5 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -2.67    0.0132      -202.  0        
    ## 2 subject_age           -0.0142  0.000280     -50.5 0        
    ## 3 subject_racehispanic   0.513   0.0119        43.3 0        
    ## 4 subject_racewhite     -0.380   0.0103       -37.0 3.12e-299
    ## 5 subject_sexfemale     -0.755   0.00910      -83.0 0

**Observations**:

- Which `subject_race` levels are included in fitting the model?
  - white, black and hispanic. The filter drops the other three levels.
- Which `subject_race` levels have terms in the model?
  - Only hispanic and white. black is missing because it is the
    reference level, so its effect is folded into the intercept.

You should find that each factor in the model has a level *missing* in
its set of terms. This is because R represents factors against a
*reference level*: The model treats one factor level as “default”, and
each factor model term represents a change from that “default” behavior.
For instance, the model above treats `subject_sex==male` as the
reference level, so the `subject_sexfemale` term represents the *change
in probability* of arrest due to a person being female (rather than
male).

The this reference level approach to coding factors is necessary for
[technical
reasons](https://www.andrew.cmu.edu/user/achoulde/94842/lectures/lecture10/lecture10-94842.html#why-is-one-of-the-levels-missing-in-the-regression),
but it complicates interpreting the model results. For instance; if we
want to compare two levels, neither of which are the reference level, we
have to consider the difference in their model coefficients. But if we
want to compare all levels against one “baseline” level, then we can
relevel the data to facilitate this comparison.

By default `glm` uses the first factor level present as the reference
level. Therefore we can use
`mutate(factor = fct_relevel(factor, "desired_level"))` to set our
`"desired_level"` as the reference factor.

### **q7** Re-fit the logistic regression from q6 setting `"white"` as the reference level for `subject_race`. Interpret the the model terms and answer the questions below.

``` r
## TODO: Re-fit the logistic regression, but set "white" as the reference
## level for subject_race
fit_q7 <-
  glm(
    formula = arrest_made ~ subject_age + subject_race + subject_sex,
    data = df_data %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic")
      ) %>%
      mutate(subject_race = fct_relevel(subject_race, "white")),
    family = "binomial"
  )

fit_q7 %>% tidy()
```

    ## # A tibble: 5 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -3.05    0.0109      -279.  0        
    ## 2 subject_age           -0.0142  0.000280     -50.5 0        
    ## 3 subject_raceblack      0.380   0.0103        37.0 3.12e-299
    ## 4 subject_racehispanic   0.893   0.00859      104.  0        
    ## 5 subject_sexfemale     -0.755   0.00910      -83.0 0

**Observations**:

- Which `subject_race` level has the highest probability of being
  arrested, according to this model? Which has the lowest probability?
  - Hispanic is highest, coefficient 0.893 against white. Exponentiating
    gives odds about 2.44 times white.
  - White is lowest of the three. black sits between at 0.380, or odds
    about 1.46 times white.
- What could explain this difference in probabilities of arrest across
  race? List **multiple** possibilities.
  - Officers may apply a lower threshold when deciding to arrest drivers
    of some races.
  - The stops themselves may differ. If drivers of different races are
    pulled over for different reasons, the underlying rate of arrestable
    offenses would differ between groups.
  - Search behavior may differ. If some drivers are searched more often,
    more contraband gets found, and more arrests follow.
  - The groups may differ on variables the model leaves out, such as
    location, time of day, or reason for the stop.
  - Age and sex are controlled, but crudely. Age enters as a straight
    line even though the raw rate rises then falls.
- Look at the set of variables in the dataset; do any of the columns
  relate to a potential explanation you listed?
  - search_conducted, frisk_performed and search_basis cover the search
    explanation.
  - contraband_found and the four contraband type columns indicate
    whether an arrestable offense was present.
  - reason_for_stop, location and county_name cover why the stop
    happened and where.

One way we can explain differential arrest rates is to include some
measure indicating the presence of an arrestable offense. We’ll do this
in a particular way in the next task.

### **q8** Re-fit the model using a factor indicating the presence of contraband in the subject’s vehicle. Answer the questions under *observations* below.

``` r
## TODO: Repeat the modeling above, but control for whether contraband was found
## during the police stop
fit_q8 <-
  glm(
    formula = arrest_made ~ subject_age + subject_race + subject_sex + contraband_found,
    data = df_data %>%
      filter(
        !is.na(arrest_made),
        !is.na(contraband_found),
        subject_race %in% c("white", "black", "hispanic")
      ) %>%
      mutate(subject_race = fct_relevel(subject_race, "white")),
    family = "binomial"
  )

fit_q8 %>% tidy()
```

    ## # A tibble: 6 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -1.72    0.0339      -50.8  0        
    ## 2 subject_age            0.0225  0.000866     26.0  2.19e-149
    ## 3 subject_raceblack     -0.0511  0.0270       -1.90 5.80e-  2
    ## 4 subject_racehispanic   0.221   0.0237        9.31 1.32e- 20
    ## 5 subject_sexfemale     -0.306   0.0257      -11.9  1.06e- 32
    ## 6 contraband_foundTRUE   0.609   0.0192       31.7  4.29e-221

``` r
## How many stops does each model actually use?
tibble(
  model = c("q7", "q8"),
  n = c(nobs(fit_q7), nobs(fit_q8))
)
```

    ## # A tibble: 2 × 2
    ##   model       n
    ##   <chr>   <int>
    ## 1 q7    3082260
    ## 2 q8      53230

**Observations**:

- How does controlling for found contraband affect the `subject_race`
  terms in the model?
  - Both shrink a lot. black goes from 0.380 to -0.051 and is no longer
    significant at the 0.05 level. hispanic goes from 0.893 to 0.221,
    still significant but much smaller.
  - The sample also shrinks, from 3,082,260 stops to 53,230.
    contraband_found is only recorded when a search happened, so adding
    it restricts the model to searched stops, under 2% of the data.
  - So this is not only controlling for contraband, it is also changing
    which stops are being modeled. The age coefficient even flips sign,
    from -0.014 to +0.023, which is a sign the population changed rather
    than the control working cleanly.
- What does the *finding of contraband* tell us about the stop? What
  does it *not* tell us about the stop?
  - It tells us an arrestable offense was probably present, which is a
    legitimate reason for the arrest rate to differ.
  - It does not tell us why the stop happened, why a search was
    conducted, or whether contraband would have been found had other
    drivers been searched. Contraband can only be found if someone
    searched, so the column measures officer decisions as much as driver
    behavior.

### **q9** Go deeper: Pose at least one more question about the data and fit at least one more model in support of answering that question.

My question: q8 showed that searched stops look different. So are
drivers of different races searched at different rates, and when they
are searched, is contraband found at the same rate?

``` r
df_data %>%
  filter(
    subject_race %in% c("white", "black", "hispanic"),
    !is.na(search_conducted)
  ) %>%
  group_by(subject_race) %>%
  summarize(
    stops = n(),
    search_rate = mean(search_conducted),
    searches = sum(search_conducted),
    hit_rate = mean(contraband_found[search_conducted], na.rm = TRUE)
  )
```

    ## # A tibble: 3 × 5
    ##   subject_race   stops search_rate searches hit_rate
    ##   <fct>          <int>       <dbl>    <int>    <dbl>
    ## 1 black         351610      0.0240     8428    0.484
    ## 2 hispanic      338317      0.0323    10944    0.445
    ## 3 white        2529780      0.0136    34435    0.519

``` r
fit_q9 <-
  glm(
    formula = search_conducted ~ subject_age + subject_race + subject_sex,
    data = df_data %>%
      filter(
        !is.na(search_conducted),
        subject_race %in% c("white", "black", "hispanic")
      ) %>%
      mutate(subject_race = fct_relevel(subject_race, "white")),
    family = "binomial"
  )

fit_q9 %>% tidy()
```

    ## # A tibble: 5 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -2.76    0.0141      -195.  0        
    ## 2 subject_age           -0.0379  0.000406     -93.2 0        
    ## 3 subject_raceblack      0.460   0.0124        37.1 2.50e-301
    ## 4 subject_racehispanic   0.685   0.0113        60.8 0        
    ## 5 subject_sexfemale     -0.729   0.0114       -63.8 0

**Observations**:

- Document your question and findings
- Search rates differ a lot. White drivers are searched in 1.36% of
  stops, black in 2.40%, hispanic in 3.23%. The model gives odds of
  being searched about 1.58 times white for black drivers and 1.98 times
  for hispanic drivers, after controlling for age and sex.
- Hit rates go the other way. Of the stops where a search happened,
  contraband was found 51.9% of the time for white drivers, 48.4% for
  black, 44.5% for hispanic.
- So black and hispanic drivers are searched more often but contraband
  turns up less often. If officers were applying the same evidentiary
  bar to everyone, I would expect searches to succeed at about the same
  rate across groups.
- This is consistent with a lower threshold for searching black and
  hispanic drivers, and it offers one explanation for the arrest gap in
  q7: more searches produce more found contraband in absolute terms,
  which produces more arrests.
- What I cannot do here is rule out other explanations. The data has no
  information on what the officer observed before deciding to search,
  and stops may differ systematically by location and time in ways I
  have not controlled for. Reason_for_stop and county_name would be the
  next things to add.

## Further Reading

<!-- -------------------------------------------------- -->

- Stanford Open Policing Project
  [findings](https://openpolicing.stanford.edu/findings/).
