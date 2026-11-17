# AI Fraud Detection Cost-Benefit Model for Pakistani EMIs

> Archived. Not updated since March 2026.


## What This Is

An interactive financial model that estimates fraud exposure for Pakistani Electronic Money Institutions (EMIs), compares the cost of AI-based fraud detection against fraud losses, and calculates the break-even transaction volume at which the investment becomes cost-positive.

## Why It Was Built

Pakistan's EMI transaction volume doubled to PKR 471 billion in FY25, yet no public model exists that quantifies when AI fraud detection pays for itself in this market. This model fills that gap by combining official SBP volume data with global fraud benchmarks and real cloud compute pricing to produce a crossover analysis that any EMI operator or fintech strategist can use.

## How to Use It

Open `AI_Fraud_Detection_Dashboard.html` in any modern browser. No installation or dependencies required.

The dashboard has six sections accessible from the left sidebar:

1. **Inputs & Assumptions** — Adjust fraud rate, detection rates, false positive rates, exchange rate, and cost parameters using the sliders. Every input is tagged with its data source.
2. **Fraud Loss Estimation** — View annual fraud exposure and how much each scenario prevents. Includes a sensitivity table across four fraud rate assumptions.
3. **Implementation Cost** — Itemized ML cost breakdown (low/mid/high) built from AWS pricing and Pakistani market salaries.
4. **Scenario Comparison** — Side-by-side NPV and annual cost-benefit for Baseline, Rule Engine, and ML over a 3-year horizon.
5. **Break-Even Analysis** — The headline metric: the monthly transaction volume where ML becomes cost-positive. Includes a waterfall chart and sensitivity by fraud rate.
6. **Summary Dashboard** — Key metrics, charts, an ROI sensitivity heatmap, and a complete table of all data sources with clickable links.

All calculations update in real time as you move the sliders.

## Who Should Use It

- EMI operators evaluating fraud detection investment
- Fintech product managers building business cases for ML adoption
- Risk and compliance teams quantifying fraud exposure
- Investors assessing the unit economics of digital payment platforms in Pakistan
- Anyone researching the intersection of AI and financial services in emerging markets

## Data Sources

- [SBP Annual Payment Systems Review FY25](https://www.sbp.org.pk/PS/PDF/Annual-Payment-Systems-Review-FY25.pdf)
- [ACFE Report to the Nations 2024](https://legacy.acfe.com/report-to-the-nations/2024/)
- [AWS EC2 Pricing (g4dn.xlarge)](https://instances.vantage.sh/aws/ec2/g4dn.xlarge)
- [ERI Data Engineer Salary — Pakistan](https://www.erieri.com/salary/job/data-engineer/pakistan)
- [USD/PKR Exchange Rate, March 2026](https://pakobserver.net/usd-pkr-rate-other-currency-rates-in-pakistan-today-27-march-2026/)

Full source list available in the Summary Dashboard tab.

## Author

Fawad Liaqat — March 2026
