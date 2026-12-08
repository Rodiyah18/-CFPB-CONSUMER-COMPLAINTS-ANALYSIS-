# -CFPB-CONSUMER-COMPLAINTS-ANALYSIS-
The Consumer Financial Protection Bureau (CFPB) is an independent US government agency established in 2011 to protect consumers in the financial marketplace.
# CFPB Consumer Complaints Analysis

## Project Overview

The Consumer Financial Protection Bureau (CFPB) is an independent US government agency established in 2011 to protect consumers in the financial marketplace.

This project analyses consumer complaints submitted to the CFPB to identify patterns in financial product complaints, examine recurring consumer issues, evaluate company response performance and investigate complaint forwarding timelines.

The analysis aims to uncover meaningful insights that can help financial institutions identify service gaps, improve complaint management processes and enhance consumer experiences.

## Project Objectives

The major objectives of this project are to:

- Analyse complaint distribution across different financial products.
- Identify the most frequently reported consumer issues.
- Examine company responses and complaint outcomes.
- Evaluate company response timeliness.
- Analyse complaint forwarding intervals.
- Identify annual and seasonal trends in complaint volumes.
- Develop actionable recommendations based on the findings.

## Dataset Overview

The dataset contains **62,516 consumer complaints** covering **9 financial product categories** and **76 unique complaint issues**.

It includes information about complaint submission channels, financial products, reported issues, companies, response categories and complaint timelines.

### Key Dataset Columns

| Column | Description |
|---|---|
| Complaint ID | Unique identifier assigned to each complaint. |
| Submitted Via | Channel through which the complaint was submitted. |
| Date Submitted | Date the consumer submitted the complaint. |
| Date Received | Date the CFPB received the complaint. |
| Product | Financial product associated with the complaint. |
| Sub-product | More specific classification of the financial product. |
| Issue | Main problem reported by the consumer. |
| Sub-issue | More detailed description of the reported issue. |
| Company | Company associated with the complaint. |
| Company Public Response | Public response recorded by the company. |
| Company Response to Consumer | Recorded company response to the complaint. |
| Timely Response | Indicates whether the company responded within the expected timeframe. |

## Data Inspection and Cleaning

Data inspection and cleaning were performed to improve data quality and prepare the dataset for analysis.

Key activities included:

- Checked the Complaint ID column for duplicates and confirmed that each complaint had a unique identifier.
- Inspected date fields and checked for missing values.
- Examined categorical columns for missing information.
- Replaced empty cells in the Sub-issue column with **"Not Specified"**.
- Replaced empty cells in the Company Public Response column with **"Not Recorded"**.
- Replaced missing values in the Timely Response column with **"Unknown"** to distinguish unavailable information from recorded responses.

### Calculated Columns

**1. Submission Delay**

Calculated the difference between Date Received and Date Submitted to determine the number of days between the consumer's submission and the CFPB's recorded receipt of the complaint.

**2. Forwarding Interval**

Categorised complaint forwarding delays into different groups using Excel's IF function to make timeline analysis easier.

## Dashboard Development

Four interactive dashboards were developed to answer specific analytical questions.

### 1. Executive Overview
Provides a high-level summary of consumer complaints.

Key metrics:
- Total Complaints: 62,516
- Number of Products: 9
- Timely Response Rate: 96.06%

### 2. Product and Issue Analysis
Examines complaint distribution across financial products and identifies the most frequently reported consumer issues.

Key metric:
- Unique Issues Reported: 76

### 3. Company Response Analysis
Examines company response patterns, recorded complaint outcomes and outstanding complaints.

Key metric:
- Total In-Progress Complaints: 1,494

### 4. Timeline Analysis
Investigates complaint forwarding intervals, identifies delays and examines annual and monthly complaint trends.

Key metrics:
- Average Forwarding Interval: 1 day
- Complaints Forwarded After 30 Days: 435

## Key Business Insights

**1. Complaints are concentrated in a few financial products.**

Checking and savings accounts (24,814; 39.7%) and credit cards (16,197; 25.9%) account for 65.6% of all complaints. The top four products account for 88.5% of total complaints.

**2. Account management is the leading complaint issue.**

Managing an account recorded 15,109 complaints (24.2%), approximately three times the volume of the next leading issue. The top 10 issues account for approximately 66% of all complaints.

**3. Credit reporting complaints are largely related to information accuracy.**

Incorrect information on credit reports (4,931) and problems with investigations (1,876) account for approximately 88% of credit reporting complaints (7,710).

**4. Explanation-only responses dominate company complaint outcomes.**

Approximately 65.7% of complaints resulted in an explanation, while 31.9% resulted in monetary or non-monetary relief. Additionally, 96.5% of complaints had no recorded public response.

**5. Most complaints are forwarded quickly, although some experience significant delays.**

Approximately 79.4% were forwarded on the same day, while 92.9% were forwarded within three days. Only 435 complaints (0.7%) took more than 30 days.

**6. Complaint volumes show annual and seasonal patterns.**

Complaints increased by approximately 140% between 2017 (5,394) and the 2022 peak (12,953), before declining by 29.5% in 2023. July recorded the highest monthly complaint volume (6,474), while February recorded the lowest (4,602).

**7. Fraud and mortgage-related difficulties remain notable concerns.**

Fraud or scams (1,987) and difficulties in paying mortgages (1,904) both feature among the top 10 reported issues.

## Business Recommendations

Based on the findings, the following recommendations were proposed:

1. **Prioritise account management complaints:** Investigate recurring problems involving fees, statements, account access and digital banking services.

2. **Improve complaint resolution outcomes:** Review explanation-only cases to determine whether consumers' underlying concerns were adequately addressed and provide appropriate relief where necessary.

3. **Address forwarding delays:** Investigate complaints taking more than 30 days to be forwarded and prioritise older outstanding cases.

4. **Improve resource planning:** Adjust customer service capacity during periods of higher complaint volumes, particularly around July.

5. **Strengthen fraud prevention:** Invest in fraud prevention measures, customer education and effective investigation processes.

## Tools and Technical Skills

The following tools and skills were applied throughout the project:

| Tools | Application |
|---|---|
| Microsoft Excel | Data inspection, cleaning, calculations and analysis |
| Power Query | Data cleaning and transformation |
| Pivot Tables | Data summarisation and exploration |
| Data Visualisation | Dashboard development and insight communication |

### Technical Skills Demonstrated
- Data Cleaning and Preparation
- Exploratory Data Analysis (EDA)
- Data Transformation
- KPI Development
- Pivot Table Analysis
- Dashboard Development
- Data Visualisation
- Insight Generation
- Business Recommendations

## Conclusion

This project provided an opportunity to explore consumer complaint patterns, understand company response behaviour and investigate complaint forwarding timelines within the US financial marketplace.

The analysis revealed that complaints are concentrated in a few financial products, with account management emerging as the leading reported issue. It also highlighted opportunities for improving complaint handling, addressing recurring consumer problems and strengthening fraud prevention.

Beyond developing interactive dashboards, this project strengthened my ability to transform raw data into meaningful insights and translate analytical findings into actionable business recommendations.
