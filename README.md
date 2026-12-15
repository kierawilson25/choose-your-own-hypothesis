# Mental Health Survey: Anxiety Scores by Sex

## 1. Research Question
 Do self-reported GAD-7 anxiety screening scores differ between male and female student respondents? This matters because prior research suggests women have a higher prevalence of diagnosed anxiety disorders than men. This analysis checks whether that pattern shows up in self-reported screening scores within a student sample, too.


## 2. Hypothesis
**Null Hypothesis:** There is no difference in mean GAD-7 scores between males and females in this sample; the observed difference is due to chance.

**Alternative Hypothesis:** There is a difference in mean GAD-7 scores between males and females in this sample.

Note: two-sided test, alpha = 0.05 threshold used for the permutation test below.

## 3. Data Description
* **Source:** University of Maryland BSOS data library — [dataset/source page](https://bsos-data.umd.edu/dataset/social-media-and-mental-health/resource/047eac54-fcce-406a-89e4-9dde700f1703?inner_span=True)
* **Unit of analysis:** one row in this data set represents one student survey respondent, across 48 U.S. states, born 1971–2003.
* **Observations/variables:** 579 respondents total; original file has 118 columns (PHQ-9 and GAD-7 item-level responses + composites). Filtered down to 10 key columns for this analysis: `year_1`, `state_1`, `sex`, `fulltime`, `international`, `general_health`, `phq9_COMP`, `phq9_severity`, `gad7_COMP`, `gad7_severity` (saved to `mental_health_summary.csv`).
* **Cleaning/transformation steps:**
  * Converted `year_1` to integer type.
  * Stripped leading/trailing whitespace from column names.
  * Found and dropped 1 duplicate row (579 → 578 rows).
  * Verified PHQ-9 and GAD-7 composite scores fall within valid ranges (0–27 and 0–21 respectively) — no invalid values found.


## 4. Methods
* **Metric / test statistic for permutation test:** difference in mean GAD-7 (anxiety) score, Female − Male.
* **Observed difference:** 2.75 (Female mean = 9.21, Male mean = 6.46; both fall in the "mild anxiety" band per the GAD-7 severity scale, with female near the edge of "moderate").
* **Permutation procedure:** shuffled the `sex` labels 9,999 times, recomputed the Female − Male mean difference each time, then added the true observed difference as the 10,000th value so the reference distribution includes it (avoids a p-value of exactly 0). Two-sided test.
* **Bootstrap metrics:**
  1. **Mean** GAD-7 score among females — CLT applies here.
  2. **Median** GAD-7 score among females — CLT does **not** apply; a median has no simple closed-form sampling distribution, especially for discrete, bounded data like GAD-7 scores (integers 0–21). 
* **Bootstrap procedure (both metrics):** resampled with replacement from the 393 female respondents, keeping resample size fixed at 393 (matching the original sample size — this matters because resample size controls how much sampling variability you see), repeated 10,000 times. 95% CI taken as the 2.5th/97.5th percentiles of the resulting distribution.

## 5. Results
* **By sex:** females scored higher on both PHQ-9 (median 9, mean 9.6) and GAD-7 (median 8, mean 9.21) than males (PHQ-9 median 8, mean 8.91; GAD-7 median 5, mean 6.46).
* **Permutation test result:** none of the 9,999 simulated differences were as extreme as the observed 2.75 (simulated range: -2.14 to 1.86). **p-value = 0.0001**, below the 0.05 threshold → reject the null hypothesis. There is a statistically significant difference in mean GAD-7 scores between males and females in this sample.
![Permutation test distribution](images/permutation.png)
* **Bootstrap CI, mean GAD-7 (females):** [8.66, 9.77] — 95% confident the true mean female anxiety score falls in this range (mild anxiety band).
![Bootstrap mean distribution](images/bootstrap_mean.png)
* **Bootstrap CI, median GAD-7 (females):** [7, 9] — 95% confident the true median female anxiety score falls in this range (mild anxiety band). Note the bootstrap distribution of medians was lumpy (only landed on 7, 8, 9, 10 due to the discrete, integer-valued nature of GAD-7 scores) rather than smooth like the mean's distribution.
![Bootstrap median distribution](images/bootstrap_median.png)



## 6. Uncertainty Estimation
* **Resamples used:** 9,999 permutation shuffles (+1 observed = 10,000 total reference points) for the hypothesis test; 10,000 bootstrap resamples for each of the two CIs.
* **Shape of distributions:** permutation distribution centered near 0 (as expected under the null) and roughly symmetric; bootstrap mean distribution was smooth and unimodal, centered on the original sample mean of 9.21; bootstrap median distribution was discrete/lumpy (a handful of possible values) rather than smooth, centered near the original sample median, 8.
* **Interpretation:** The p value for the permutation test was 0.0001, meaning there was a 0.01% chance of seeing a value as extreme as our observed value under the null hypothesis. This caused us to reject our null hypothesis that there was no difference in anxiety levels between the sexes. Although our result was statistically siginificant it still landed both sexes within the mild anxiety buckets and isn't necessarily a clinically meaninful result. The Boostrap test on the mean gave us a range of 8.66 - 9.77, meaning we are 95% confident that the actual mean self reported anxiety levels of females is between 8.66 and 9.77. For the median, out boostrap interval was 7.00 - 9.00. This means we are 95% confident that the true median self reported anxiety level for women is between 7.00 and 9.00.

## 7. Limitations
* Observational survey data, not an experiment — can show association between sex and anxiety scores, not causation.
* Uneven group sizes: 393 female vs. 186 male respondents.
* Central tendency bias: respondents may default to middle-of-scale answers rather than extremes.
* Response fatigue: 15+ mental health questions in a row may reduce response quality/accuracy.
* No social media usage variable despite dataset's framing around social media and mental health — can't answer questions linking the two.
* Self-reported screening scores are not clinical diagnoses.


## 8. References
* Dataset: University of Maryland BSOS Data Library — Social Media and Mental Health. [https://bsos-data.umd.edu/dataset/social-media-and-mental-health/resource/047eac54-fcce-406a-89e4-9dde700f1703?inner_span=True](https://bsos-data.umd.edu/dataset/social-media-and-mental-health/resource/047eac54-fcce-406a-89e4-9dde700f1703?inner_span=True)
* PHQ-9 and GAD-7 screening scales and severity bands (as documented in the dataset's codebook).
* AI assistance: Claude was used to help write plotting code (matplotlib/seaborn visualizations) and to help structure the permutation and bootstrap simulation code. Analysis choices, interpretation, and written conclusions are my own.

