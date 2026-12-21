# Zomato-Restaurant-Analysis

An Excel-based data analysis project exploring restaurant distribution, customer ratings, pricing, cuisines, and service availability to identify potential markets and restaurant concepts for further investigation.

## Project Overview

The objective of this project was to analyse restaurant data and understand what the available information could tell us about possible restaurant expansion opportunities.

The analysis focuses on three main areas:

- **Location:** Which countries and cities could be considered for further exploration?
- **Customer response:** What do restaurant ratings and votes indicate?
- **Restaurant offering:** Which cuisines, price ranges, and services are worth considering?

The project uses Microsoft Excel to clean, analyse, visualise, and present the data through an interactive dashboard.

## Dashboard Preview

![Zomato Restaurant Analysis Dashboard](dashboard.png)

## Dataset Overview

The dataset contains **9,551 restaurant records across 15 countries**.

It includes information such as:

- Restaurant ID and restaurant name
- Country and city
- Address and locality
- Cuisines
- Restaurant ratings and votes
- Price range and average cost for two
- Online delivery availability
- Table booking availability
- Restaurant opening date

## Tools and Techniques Used

| Tool / Feature | How it was used |
|---|---|
| Microsoft Excel | Data preparation, calculations, analysis and reporting |
| Excel Formulas | Conditional calculations, lookups and data analysis |
| Excel Tables | Organising the restaurant dataset |
| PivotTables | Analysing restaurant counts, ratings, votes, cuisines and services |
| Power Query | Separating multiple cuisines into individual rows for cuisine-wise analysis |
| Charts | Presenting trends, comparisons and distributions |
| Slicers | Interactively filtering dashboard results |

## Data Cleaning and Preparation

Before performing the analysis, the dataset was inspected and prepared.

The main preparation steps included:

- Checking missing values and identifying missing cuisine entries.
- Checking the uniqueness of restaurant IDs and examining possible duplicate records.
- Validating numerical fields and correcting the opening-date format.
- Mapping country codes to country names using a lookup operation.
- Removing columns that were no longer required for the analysis.
- Standardising text values using Power Query.
- Replacing missing cuisine values with "Not Specified".
- Creating a separate cuisine analysis dataset by splitting multiple cuisine entries into individual rows using Power Query.

## Analysis Performed

The project covers the following business questions and analysis areas:

**1. Restaurant Distribution**
- Analysed the number of restaurants across countries and cities.
- Examined the distribution of restaurant listings to understand market concentration.

**2. Restaurant Opening Trends**
- Analysed restaurant records by opening year to understand the year-wise trend.

**3. Ratings and Customer Engagement**
- Compared average ratings and average votes across countries.
- Examined customer response across different restaurant categories.

**4. Price Range and Cost Analysis**
- Analysed the distribution of restaurants across price ranges.
- Compared average ratings across price ranges.
- Converted average cost for two into Indian Rupees for country-wise comparison.

**5. Service Availability**
- Compared restaurants with and without online delivery.
- Compared restaurants with and without table booking.
- Examined differences in their average ratings and votes.

**6. Cuisine Analysis**
- Used Power Query to transform the cuisine data.
- Compared cuisine categories based on restaurant counts, average ratings and average votes.
- Examined the relationship between cuisine-level average cost and average ratings.

**7. Competitor and Market Analysis**
- Examined competitor presence and customer engagement in selected cities.
- Used restaurant counts, ratings and votes to identify countries and cities for further investigation.

## Key Findings

Some important observations from the analysis:

- India accounts for 8,652 of the 9,551 restaurant records, showing that the dataset is highly concentrated in one country.
- Indonesia recorded the highest average votes among the shortlisted countries, while the Philippines recorded the highest average rating.
- Price Ranges 1 and 2 together account for approximately 79.1% of restaurant listings.
- Restaurants offering online delivery and table booking had higher average ratings than those without these services in this dataset.
- Mediterranean cuisine recorded an average rating of 4.0 among the shortlisted cuisine categories.
- The cuisine-level analysis showed a positive relationship between average cost and average rating. This is an association, not proof that higher prices cause higher ratings.

## Recommendations

Based on the analysis, the following countries were shortlisted for further exploration:

- Indonesia
- Philippines
- Turkey
- United Arab Emirates

Cities such as Tangerang, Jakarta, Makati City, Pasig City, Istanbul, Dubai and Abu Dhabi were also identified for further consideration.

Cuisine categories such as Mediterranean, European, Seafood, Asian, Japanese and Mexican could be explored when evaluating potential restaurant concepts.

These are data-based shortlisting suggestions, not confirmed profitable expansion opportunities. Local demand, competition, operating costs, customer preferences and regulations would need to be investigated before making an actual business decision.

## Project Files

The repository contains the following project deliverables:

- **Excel Workbook:** Contains the original and prepared data, analysis, PivotTables, charts and interactive dashboard.
- **Project Report:** Documents the objective and subjective questions, approaches, calculations, tables and findings.
- **Presentation:** Summarises the business problem, analysis, key findings and recommendations.
- **Dashboard Image:** Provides a preview of the final Excel dashboard.

## Conclusion

This project helped me apply Excel-based data analysis techniques to a real-world-style restaurant dataset. It involved data preparation, formula-based analysis, PivotTables, Power Query transformations, visualisation and business interpretation.

The analysis demonstrates how restaurant data can be used to understand market patterns and shortlist opportunities for further research.
