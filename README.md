# Global Layoffs: Data Cleaning and Exploratory Analysis (SQL)

A MySQL project that turns a raw dataset of company layoffs (2,361 records) into clean, consistent data, then analyses how layoffs changed over time and across companies.

## Objectives

1. Clean the raw data so that it is reliable for analysis.
2. Explore trends in layoffs over time.
3. Identify the companies with the most layoffs in each year.

## Tools

- **Database:** MySQL
- **Language:** SQL
- **Techniques:** common table expressions (CTEs), window functions, aggregation

## Dataset

- **Size:** 2,361 records before cleaning
- **Source:** [add the dataset name and link]

## Process

### 1. Data cleaning

| Step | Purpose |
| --- | --- |
| Remove duplicates | Avoid counting the same layoff event twice |
| Standardise text fields | Make sure the same value is always written the same way |
| Standardise date fields | Allow grouping and sorting by time |
| Handle missing values | Reduce gaps that could distort the results |

### 2. Exploratory data analysis

- **Monthly rolling total:** how the cumulative number of layoffs grew month by month
- **Yearly top 5 companies:** the companies ranked highest by layoffs in each year, using CTEs and window functions

## Key findings

- [Finding 1: the period with the sharpest increase, with the number]
- [Finding 2: the top company in one of the years, with the number]
- [Finding 3: the most affected industry or country, if you analysed it]

## How to run

1. Clone the repository:
   ```bash
   git clone https://github.com/ATIALLAHSOFIA/DATA_CLEANING_AND-_EXPLORATORY.git
   ```
2. Create a database in MySQL:
   ```sql
   CREATE DATABASE global_layoffs;
   USE global_layoffs;
   ```
3. Import the raw dataset, for example with the Table Data Import Wizard in MySQL Workbench.
4. Run the data cleaning script: `[cleaning file name].sql`
5. Run the exploratory analysis script: `[analysis file name].sql`

If your scripts use a different database or table name, use that name instead.

## Skills demonstrated

Data cleaning, exploratory data analysis, CTEs, window functions and ranking queries.

## Author

**SOFIA ATI ALLAH**
Computer Science and Technology, Nanjing University of Information Science and Technology
[GitHub](https://github.com/ATIALLAHSOFIA)
