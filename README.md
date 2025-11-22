# Egypt Real Estate Market Data Analysis in 2025

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Project Overview

Welcome to the Egypt Real Estate Market Data Analysis project! This repository contains a comprehensive analysis of the Egyptian real estate market using a rich dataset of property listings from 2025. The primary goal of this project is to uncover key trends, identify significant pricing patterns, and extract actionable market insights that can inform investment strategies, guide property buyers, and enhance understanding for market stakeholders.

Leveraging a robust methodology encompassing data cleaning, outlier handling, and extensive exploratory data analysis (EDA), this project aims to provide a data-driven perspective on:
* Average property prices across major cities.
* Dominant property types and their distribution.
* Prevalent payment methods and their correlation with property segments.
* Overall price distribution, reflecting the diverse range of properties available.

This analysis serves as a foundational step towards understanding the complexities and opportunities within the dynamic Egyptian real estate landscape.

## Table of Contents

-   [Project Overview](#project-overview)
-   [Dataset](#dataset)
-   [Methodology](#methodology)
    -   [Data Cleaning & Preparation](#data-cleaning--preparation)
    -   [Handling Outliers](#handling-outliers)
    -   [Exploratory Data Analysis (EDA)](#exploratory-data-analysis-eda)
-   [Key Findings](#key-findings)
-   [Visualizations](#visualizations)
    -   [Average Property Price by City](#average-property-price-by-city)
    -   [Top 5 Property Types by Payment Method](#top-5-property-types-by-payment-method)
    -   [Price Distribution](#price-distribution)
-   [Next Steps & Recommendations](#next-steps--recommendations)
-   [Installation & Usage](#installation--usage)
-   [Contributing](#contributing)
-   [License](#license)
-   [Contact](#contact)

---

## Dataset

The core of this analysis is built upon a substantial dataset comprising **19,317 real estate listings** collected in 2025. Each listing provides detailed information across various dimensions, enabling a granular view of the market:

* **`price`**: The asking price of the property (in local currency, likely EGP).
* **`property_type`**: Categorization of the property (e.g., `Chalet`, `Villa`, `Apartment`, `Studio`).
* **`size_sqm`**: The area of the property in square meters.
* **`bedrooms_clean`**: The number of bedrooms in the property.
* **`bathrooms_clean`**: The number of bathrooms in the property.
* **`city`**: The specific city or region where the property is located (e.g., `Cairo`, `Giza`, `North Coast`).
* **`payment_method`**: The accepted payment arrangement (e.g., `Cash`, `Installments`).
* **`down_payment`**: The initial payment required, if applicable.
* **`available_from`**: The date from which the property is available for purchase or occupancy.

This rich dataset allows for a multi-faceted analysis, providing insights into various aspects of property valuation, availability, and market segmentation.

## Methodology

Our analytical approach follows a structured pipeline to ensure data quality, robustness, and meaningful insights.

### Data Cleaning & Preparation

The initial phase focused on transforming raw data into a clean and usable format:

* **Missing Values Imputation:**
    * Rows with missing `price` values were considered critical and thus removed.
    * Missing categorical values (`type` and `payment_method`) were imputed using the *mode* to preserve common market characteristics.
    * Missing numerical values (`size_sqm`, `bedrooms_clean`, `bathrooms_clean`, `down_payment`) were filled with the *median* specific to each `property_type` to maintain type-specific characteristics.
* **Feature Engineering:**
    * A new crucial metric, `price_per_sqm`, was calculated to normalize price comparisons.
    * The `available_from` timestamp was simplified to a date-only format for easier temporal analysis.
* **Challenges & Resolutions:**
    * Addressed `SettingWithCopyWarning` in Pandas by consistently using `.loc` for explicit indexing and assignments, preventing unexpected data modification behavior.
    * Managed `Dtype` conflicts encountered during missing value imputation in date/time columns by ensuring consistent data types post-processing.

### Handling Outliers

Given the nature of real estate data, extreme values (outliers) are common. Our strategy involved:

* **Log Transformation:** Applied to highly skewed numeric columns (e.g., `price`, `size_sqm`, `down_payment`) to reduce the impact of extreme values and achieve a more normal distribution, thereby improving the performance of statistical models and visualizations.
* **Informed Retention:** While outliers were identified, properties representing both very high-end luxury and extremely low-cost segments were *retained*. This decision was made to ensure the analysis accurately reflects the full spectrum of the Egyptian real estate market, rather than artificially narrowing the market view.

### Exploratory Data Analysis (EDA)

The EDA phase was crucial for understanding the underlying structure of the data and generating initial hypotheses:

* **Univariate Analysis:**
    * Examined the distributions of key numeric variables: `price` (in millions), `price_per_sqm`, `size_sqm`, `down_payment`, `bedrooms_clean`, and `bathrooms_clean`. Histograms, box plots, and descriptive statistics were utilized.
    * Analyzed the frequencies and proportions of categorical variables: `type`, `payment_method`, and `city`. Bar charts and count plots were instrumental here.
* **Bivariate and Multivariate Analysis:**
    * Investigated the relationship between `payment_method` and `price` to understand how financing options vary across price points.
    * Explored the distribution of different `property_types` across various `cities` to identify regional preferences and market compositions.
    * Visualized relationships using scatter plots, grouped bar charts, and heatmaps where appropriate.

## Key Findings

The comprehensive analysis yielded several significant insights into the Egyptian real estate market in 2025:

* **Premium Investment Zones:** Cities such as **Cairo, Giza, North Coast, and Red Sea** consistently exhibit the highest average property prices, positioning them as prime areas for luxury real estate investment and development.
* **Dominant Property Categories:** **Chalet, Villa, and Apartment** emerge as the most common and sought-after property types, indicating their strong market presence and consumer demand.
* **Payment Dynamics:** While **cash payments** are widely prevalent across the market, **installment options** are more frequently observed for higher-end and larger units, catering to a segment of buyers requiring flexible financing.
* **Diverse Price Spectrum:** The market demonstrates a **wide range of property prices**, accommodating both highly affordable entry-level properties and exclusive luxury estates. This diverse distribution highlights a robust market with offerings for various socio-economic segments.

---

## Visualizations

Below are some of the key visualizations generated during the EDA phase, providing graphical summaries of our findings. Each visualization is accompanied by the code snippet used to generate it and a brief insight into what it reveals.

### Average Property Price by City

http://googleusercontent.com/image_generation_content/4
