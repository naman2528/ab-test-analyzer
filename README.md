# A/B Test Analyzer

Enter visitors and conversions to get a z-test, confidence interval and Bayesian win probability, plan sample size, and see by simulation how peeking at results inflates false positives.

**Live demo:** https://YOUR-GITHUB-USERNAME.github.io/ab-test-analyzer/  *(works after you enable GitHub Pages, see below)*

## What it shows
- Example experiment: 10.0% vs 11.3% conversion, p = 0.035, Bayesian P(B > A) about 98%
- Sample size planner: 14,751 visitors per group to detect a 10% relative lift at 80% power
- Simulation of 1,000 A/A tests: about 5% false positives when tested once vs about 23% when peeking daily

> **Data note:** the data is synthetic, generated in the browser with a fixed random seed, so every number is reproducible. This project demonstrates the method, not results from a real company.

## How it works
- Two-proportion z-test with pooled SE; unpooled SE for the confidence interval
- Beta posteriors with a uniform prior, 40,000 Monte Carlo draws
- Peeking simulation uses a normal approximation to the binomial for speed

## Run it locally
It is a single self-contained file with no build step and no dependencies. Open `index.html` in any modern browser.

## Host it free with GitHub Pages
Repository **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save**. After a minute the demo is live at the link above.

## Tech
Plain HTML, CSS and JavaScript. Charts are drawn on canvas. Topics: statistics, ab-testing, hypothesis-testing, bayesian, experimentation, javascript.

## Author
YOUR NAME · [LinkedIn](https://www.linkedin.com/in/your-handle) · [Portfolio](https://your-portfolio-url)

Licensed under the MIT License.
