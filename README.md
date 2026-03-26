# Customer Behavioral and Financial Analysis

## Overview

This project focuses on analyzing customer behavioral and financial activity to understand usage patterns, segment customers, and identify potential candidates for financial services such as loans.

Using behavioral indicators (calls, SMS, data usage) and financial activity (mobile money transactions), the analysis develops **proxy measures of financial stability** in the absence of explicit loan outcome data.

The goal is to support **data-driven decision-making for customer targeting and risk assessment**.

---

## Objectives

* Understand and clean customer behavioral and financial data
* Explore patterns in usage and transaction activity
* Segment customers into meaningful behavioral groups
* Develop proxy indicators for financial stability
* Build a stability scoring system for potential loan eligibility

---

## 1. Data Understanding and Cleaning

* Examine variable definitions and distributions
* Handle missing values and inconsistencies
* Convert date and categorical variables into usable formats
* Validate and standardize financial and behavioral metrics

This step ensures the dataset is reliable and suitable for downstream analysis.

---

## 2. Exploratory Data Analysis (EDA)

* Summarize key statistics of customer activity and financial behavior
* Visualize distributions and identify usage patterns
* Compare short-term (_1m) vs long-term (_3m) behavior
* Detect outliers and anomalies in transaction and usage data

The objective is to uncover trends and relationships that inform segmentation and scoring.

---

## 3. Segmentation Analysis

* Group customers based on behavioral and financial patterns
* Apply clustering or similar techniques to identify distinct profiles
* Example segments may include:

  * High activity users
  * Frequent mobile money users
  * Low engagement customers

Each segment is profiled based on activity levels and financial behavior to support targeted strategies.

---

## 4. Stability and Proxy Default Analysis

Since the dataset does not include explicit loan outcomes, default cannot be modeled directly.

Instead, this project develops **proxy indicators of financial stability**, including:

* Consistency of mobile money deposits and withdrawals
* Regularity of bill payments
* Engagement in calls, SMS, and data usage

Customers exhibiting consistent and structured behavior are interpreted as more financially stable and therefore stronger candidates for loan offerings.

---

## 5. Stability Score Calculation

A scoring function was developed to quantify customer stability based on behavioral and financial inputs.

### Key Components

* Deposit consistency
* Withdrawal consistency
* Bill payment regularity
* Mobile usage engagement

### Methodology

* Compute individual component scores
* Combine into a composite stability score
* Normalize and cap the score for comparability
* Assign customers into stability categories

This provides a scalable and interpretable metric for evaluating customer reliability.

---

## Results

* Identified clear behavioral patterns across customers
* Developed meaningful customer segments
* Created a proxy-based stability scoring framework
* Enabled identification of customers suitable for financial products

---

## Usage

1. Load the dataset into the working environment
2. Run the data cleaning and preprocessing steps
3. Perform exploratory analysis and segmentation
4. Apply the stability scoring function to classify customers

---

## Conclusion

This project demonstrates how behavioral and transactional data can be leveraged to approximate financial reliability in the absence of direct credit history.

The resulting framework can support:

* Customer segmentation strategies
* Targeted financial product offerings
* Risk-aware decision-making in lending contexts

---
