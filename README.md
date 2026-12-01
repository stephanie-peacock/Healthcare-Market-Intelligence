# Healthcare Market Intelligence

## Project Overview

This project combines financial market performance and financial news sentiment analysis to evaluate five healthcare industries relative to the broader stock market. The goal is to provide a concise visual overview of healthcare market trends and identify differences between actual market performance and the sentiment reflected in financial news coverage.

## Power BI Dashboard

The dashboard compares 30-day stock market returns and financial news sentiment across five healthcare industries and the S&P 500 benchmark:

- S&P 500 (market benchmark)
- Drug Manufacturers
- Biotechnology
- Diagnostics & Research
- Medical Devices
- Medical Instruments & Supplies

![Healthcare Market Intelligence Dashboard](SentimentDashboard.png)

## Business Questions

- How are individual healthcare subsectors performing relative to the broader stock market?
- Which healthcare industries are receiving the most positive or negative financial news coverage?
- Does financial news sentiment align with actual stock market performance?
- Can combining financial performance and news sentiment help identify emerging market trends or areas that warrant further investigation?

## Tools & Skills

- Python
- API Integration
- AI Agent Development
- Large Language Models (LLMs)
- Natural Language Processing (NLP)
- Sentiment Analysis
- Automated Data Collection
- Custom Visualizations

## Project Development & Methodology

### 1. Financial Data Collection Using Python and API Integration

Python code was developed to retrieve financial market data through APIs with Yahoo Finance and generate a structured dataset for analysis in Power BI. The resulting financial dataset contains 30-day returns for the five healthcare industries and the S&P 500, along with the corresponding reporting dates.

### 2. AI Agent Development for Financial News Sentiment

An AI-based workflow was developed to automate the collection, evaluation, and sentiment scoring of financial news articles. Each completed dataset contains 60 articles, with publication dates, publishers, article titles, source URLs, sentiment scores, and scoring rationales.

### 3. Custom Power BI Visualization Development

A third-party Dial Gauge visualization developed by CloudFronts Technologies was incorporated into Power BI to create a financial dashboard resembling an instrument panel. The standard Power BI gauge did not provide the desired combination of a needle pointer, symmetrical negative and positive ranges, and customizable color zones.

## Analysis & Findings

The dashboard is designed as an exploratory market intelligence tool that combines quantitative financial performance with qualitative information extracted from financial news. Combining market returns with news sentiment provides additional context that may not be apparent when evaluating either measure independently. Differences between the two indicators can help identify industries that warrant additional research.

For example, an industry experiencing positive news sentiment but relatively weak financial performance may be benefiting from favorable developments that have not yet translated into stronger returns. Conversely, an industry experiencing strong financial performance but relatively weak sentiment may be facing emerging challenges or uncertainty about future growth.

These differences are not necessarily predictive of future stock market performance. Instead, they provide a starting point for investigating market expectations, industry developments, and potential risks.

## Project Files

### Power BI Report

[Download the Power BI project file (.pbix)](Stock%20Sentiment%20v%20Results%20Tracker.pbix)

**Requirements:** Microsoft Power BI Desktop is required to open the PBIX file.

### Python Code

[View the Python Notebook](Yahoo_Healthcare_Stock_Pull.ipynb)

Python Notebook documenting the development of financial data collection and API integration.

### AI Agent Instructions

[View the AI Agent Instructions](Sentiment%20Agent%20Instructions.docx)

Reusable instructions for collecting financial news articles, performing AI-based sentiment analysis, and generating a structured dataset for Power BI.

### Source Datasets

- [Healthcare 30-Day Financial Returns](Healthcare_30_Day_Returns.csv)
- [Healthcare Financial News Sentiment](healthcare_financial_news_sentiment_2026-10-19_to_11-17_60_articles.csv)

## Sources

### Yahoo Finance Healthcare

[Yahoo Finance Healthcare Sector](https://finance.yahoo.com/sectors/healthcare/)

Financial market data was collected through financial data resources and API-based retrieval workflows evaluated during project development.

### Financial News

Financial news articles were collected from multiple independent financial news publishers. Individual article sources, publication dates, URLs, sentiment scores, and scoring rationales are documented in the accompanying sentiment dataset.

### Sentiment Analysis

OpenAI's ChatGPT was used to evaluate financial news articles and generate numerical sentiment scores and supporting rationales using standardized agent instructions.

### Power BI Custom Visualization

The Dial Gauge visualization developed by CloudFronts Technologies was used to create customized, zero-centered financial performance and sentiment indicators.
