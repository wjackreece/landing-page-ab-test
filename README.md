# Landing Page A/B Test: Website Engagement Analysis

## Project overview
This project evaluates whether an alternate website landing page improves user engagement by reducing bounce rate. The analysis compares `/lander-1` and `/home` using a prepared A/B test summary from a Maven Analytics guided project.

## Business question
Does either landing page produce a meaningfully lower bounce rate?

## Executive findings
- **Lander-1:** 1,233 bounced sessions out of 2,316; **53.24% bounce rate**.
- **Home:** 1,596 bounced sessions out of 2,993; **53.32% bounce rate**.
- **Observed difference (Home − Lander-1):** approximately **0.086 percentage points**.
- **95% confidence interval:** approximately **−2.620 to +2.792 percentage points**.
- **Margin of error:** approximately **2.706 percentage points**.
- **Conclusion:** The confidence interval includes zero. The results do not provide sufficient evidence that either landing page has a different bounce rate.

## Business recommendation
Do not declare a winner or roll out a page change based on this result alone. Continue with the current experience while designing a follow-up experiment with a pre-defined primary metric, minimum detectable effect, and adequate sample size. Validate traffic allocation and examine device and acquisition-channel segments.

## Methodology
1. Calculate bounce rate as bounced sessions divided by total sessions.
2. Compare the two observed bounce rates.
3. Estimate the difference in proportions and its 95% confidence interval.
4. Use the interval and margin of error to assess whether the observed difference is distinguishable from zero.

## Data validation note
The supplied workbook includes a prepared `landing_page_test` summary and separate `website_sessions` and `website_pageviews` raw-data tabs. The raw tabs have different date coverage and do not directly reconcile to the prepared summary counts. The dashboard therefore reports the prepared summary values and does not claim to have independently reproduced them from the raw tabs. Reconcile the source data and experiment inclusion criteria before extending the analysis.

## Tools and skills
- Microsoft Excel
- A/B testing and experiment interpretation
- Bounce-rate analysis
- Confidence intervals and margin of error
- Business recommendations and executive reporting
- HTML and CSS (portfolio dashboard)

## Repository structure
```text
landing-page-ab-test/
├── index.html
└── README.md
```

## Publish with GitHub Pages
1. Create a GitHub repository named `landing-page-ab-test`.
2. Add the dashboard file and name it `index.html`.
3. Add this `README.md` at the repository root.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, select **Deploy from a branch**.
6. Select branch **main** and folder **/(root)**, then save.
7. After deployment, open the GitHub Pages URL shown in Settings → Pages.

## Source
Maven Analytics Guided Project: https://app.mavenanalytics.io/guided-projects/8c4fe9d3-e71c-4333-82a6-0c06ff1557a1#projectBrief
