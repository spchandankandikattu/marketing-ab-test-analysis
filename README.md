# A/B Test Analysis: New Landing Page

An e-commerce company tested a new landing page against the old one on ~290k users. This project goes through
the checks needed before trusting an A/B result, and ends with a clear ship / don't ship decision.

**Tools:** Python, SciPy, statsmodels, pandas, matplotlib

## Steps
1. **Data quality** - users who saw the wrong page for their group, duplicate users.
2. **Sample ratio mismatch** - chi-square test that the split really is 50/50.
3. **The test** - two-proportion z-test, 95% confidence interval of the difference, and a bootstrap as a check
   that doesn't depend on the normal approximation.
4. **Power** - sample size needed for 1% / 2% / 5% / 10% relative lifts, and the power this test actually had.
5. **Stability** - daily and cumulative conversion, first week vs later (novelty effect), weekday vs weekend.
6. **Decision** written in business terms.

## Data
Udacity / Kaggle "A/B testing" dataset (`ab_data.csv`): https://www.kaggle.com/datasets/zhangluyuan/ab-testing
Save it in `data/raw/`.

## Result
<!-- paste the main tables / charts from your run here (reports/figures has the saved charts) -->

## Run
```python
!git clone https://github.com/spchandankandikattu/marketing-ab-test-analysis.git
%cd marketing-ab-test-analysis
!pip install -q -r requirements.txt
```

## Author

**S P Chandan Kandikattu** - [LinkedIn](https://www.linkedin.com/in/<your-profile>)
