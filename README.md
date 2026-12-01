# Healthcare Market Intelligence

## Project Overview

This project combines financial market performance and financial news sentiment analysis to evaluate five healthcare industries relative to the broader stock market. The goal is to provide a concise visual overview of healthcare market trends and identify differences between actual market performance and the sentiment reflected in financial news coverage.

The project integrates Python, financial data APIs, generative AI, automated data collection, and Power BI to demonstrate an end-to-end analytics workflow.

## Power BI Dashboard

The dashboard compares 30-day stock market returns and financial news sentiment across five healthcare industries and the S&P 500 benchmark:

- S&P 500 (market benchmark)
- Drug Manufacturers
- Biotechnology
- Diagnostics & Research
- Medical Devices
- Medical Instruments & Supplies

![Healthcare Market Intelligence Dashboard](Healthcare_Market_Intelligence.png)

## Business Questions

- How are individual healthcare industries performing relative to the broader stock market?
- Which healthcare industries are receiving the most positive or negative financial news coverage?
- Does financial news sentiment align with actual stock market performance?
- Which industries demonstrate meaningful differences between market performance and news sentiment?
- Can combining financial performance and news sentiment help identify emerging market trends or areas that warrant further investigation?

## Tools & Skills

- Python
- API Integration
- AI Agent Development
- Large Language Models (LLMs)
- Natural Language Processing (NLP)
- Sentiment Analysis
- Automated Data Collection
- Power BI
- Power Query
- DAX
- Custom Visualizations
- Financial and Healthcare Analytics

## Project Development & Methodology

### 1. Financial Data Collection Using Python and API Integration

Python code was developed to retrieve financial market data through APIs with Yahoo Finance and generate a structured dataset for analysis in Power BI.

The resulting financial dataset contains 30-day returns for the five healthcare industries and the S&P 500, along with the corresponding reporting dates.

### 2. AI Agent Development for Financial News Sentiment

An AI-based workflow was developed to automate the collection, evaluation, and sentiment scoring of financial news articles.

Rather than relying on a proprietary financial sentiment API, the project uses a large language model to evaluate financial news coverage and assign sentiment scores based on the content and financial implications of each article.

The agent was designed with reusable instructions to:

- Search for relevant financial news published within the preceding 30 days.
- Collect 10 unique articles for each of the five healthcare industries and the S&P 500.
- Incorporate articles from at least five independent publishers per category where possible.
- Exclude advertisements, duplicate articles, and inaccessible paywalled content.
- Evaluate each article's financial sentiment on a continuous scale from -1 to +1.
- Provide a written rationale supporting each sentiment score.
- Export the results into a structured CSV file for analysis in Power BI.

Each completed dataset contains 60 articles, with publication dates, publishers, article titles, source URLs, sentiment scores, and scoring rationales.

The continuous sentiment scale provides greater differentiation than a simple positive, neutral, or negative classification.

### 3. Custom Power BI Visualization Development

A third-party Dial Gauge visualization developed by CloudFronts Technologies was incorporated into Power BI to create a financial dashboard resembling an instrument panel.

The standard Power BI gauge did not provide the desired combination of a needle pointer, symmetrical negative and positive ranges, and customizable color zones.

The custom visualization was configured to include:

- Needle-based indicators.
- Red, yellow, and green performance zones.
- Zero-centered measurement scales.
- Consistent scales across industries.
- Customized fonts, backgrounds, and gauge components.
- A dark-mode financial dashboard design.

This approach ensured that all financial performance gauges remain directly comparable, even when market conditions change.

The sentiment gauges use a fixed scale of -1 to +1, with each needle representing the average sentiment score of the articles collected for that industry.

## Analysis & Findings

The dashboard is designed as an exploratory market intelligence tool that combines quantitative financial performance with qualitative information extracted from financial news. Combining market returns with news sentiment provides additional context that may not be apparent when evaluating either measure independently. Differences between the two indicators can help identify industries that warrant additional research.

For example, an industry experiencing positive news sentiment but relatively weak financial performance may be benefiting from favorable developments that have not yet translated into stronger returns. Conversely, an industry experiencing strong financial performance but relatively weak sentiment may be facing emerging challenges or uncertainty about future growth.

These differences are not necessarily predictive of future stock market performance. Instead, they provide a starting point for investigating market expectations, industry developments, and potential risks.

## Potential Business Applications

The dashboard could support several business and market intelligence activities:

- Healthcare industry monitoring and competitive intelligence.
- Identification of emerging industry opportunities and risks.
- Market research and strategic planning.
- Executive-level reporting on healthcare market conditions.
- Prioritization of industries for more detailed financial or competitive analysis.
- Monitoring changes in industry sentiment over successive reporting periods.

The combination of financial data and AI-generated sentiment analysis provides a framework for incorporating both structured and unstructured information into business intelligence reporting.

## Project Files

### Power BI Report

[Download the Power BI project file (.pbix)](Healthcare_Market_Intelligence.pbix)

**Requirements:** Microsoft Power BI Desktop is required to open the PBIX file.

### Python Code

[View the Python Notebook](Financial_Data_Collection.ipynb)

Python Notebook documenting the development of financial data collection and API integration.

### AI Agent Instructions

[View the AI Agent Instructions](AI_Agent_Instructions.md)

Reusable instructions for collecting financial news articles, performing AI-based sentiment analysis, and generating a structured dataset for Power BI.

### Source Datasets

- [Healthcare 30-Day Financial Returns](Healthcare_30_Day_Returns.csv)
- [Healthcare Financial News Sentiment](Healthcare_News_Sentiment.csv)

## Sources

### Yahoo Finance Healthcare

[Yahoo Finance Healthcare Sector](https://finance.yahoo.com/sectors/healthcare/)

Financial market data was collected through financial data resources and API-based retrieval workflows evaluated during project development.

### Financial News

Financial news articles were collected from multiple independent financial news publishers. Individual article sources, publication dates, URLs, sentiment scores, and scoring rationales are documented in the accompanying sentiment dataset.

### AI-Generated Sentiment Analysis

OpenAI's ChatGPT was used to evaluate financial news articles and generate numerical sentiment scores and supporting rationales using standardized agent instructions.

### Power BI Custom Visualization

The Dial Gauge visualization developed by CloudFronts Technologies was used to create customized, zero-centered financial performance and sentiment indicators.
