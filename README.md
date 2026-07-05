# Amex Marketing Campaign ROI Dashboard

## Business Problem
Marketing teams need to know which campaigns, channels, and audience segments deliver the best return on investment — and which are burning budget without converting. This project analyzes marketing campaign performance data to surface ROI by channel and segment, and builds a dashboard to support budget allocation decisions.

## Dataset
**Source:** [Marketing Campaign Performance Dataset](https://www.kaggle.com/datasets/manishabhatt22/marketing-campaign-performance-dataset) (Kaggle, by manishabhatt22)
200,000 rows spanning two years, covering campaign type, target audience, channel, conversion rate, acquisition cost, and ROI. See `data/README.md` for download instructions.

## Objective
Identify which campaign type and channel combination delivers the highest ROI and lowest cost per acquisition, segmented by target audience — and build an interactive Power BI dashboard for marketing leadership to explore performance.

## Tools Used
- Power BI (interactive dashboard, slicers, DAX measures)
- Python / Pandas (data cleaning and prep before loading into Power BI)

## Approach
1. Cleaned and explored campaign performance data
2. Calculated ROI, cost per acquisition, and conversion rate by channel and campaign type
3. Built Power BI dashboard with slicers for campaign type, channel, and audience segment
4. Identified top and bottom performing combinations

## Key Insight
> *[Fill in once analysis is done — e.g., "Email campaigns targeting 25–34 age group deliver 3x higher ROI than display ads for the same audience segment, despite lower overall reach."]*

## Recommendation to Stakeholders
> *[Fill in — e.g., "Reallocate 20% of display ad budget to email campaigns targeting the 25–34 segment; reduce spend on influencer campaigns showing negative ROI in Q3 and Q4."]*

## Repo Structure
```
├── data/            → dataset source info
├── dashboard/        → Power BI .pbix file
├── notebooks/        → Python data cleaning scripts
├── images/           → dashboard screenshots
└── README.md
```
