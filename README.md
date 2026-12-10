 [English](README.md)| [Українська](README.uk.md) 

# A/B Testing Analysis

SQL • Python • Pandas • Google Colab • Tableau Public • Data Cleaning • Data Aggregation • Conversion Rate Analysis • A/B Testing • Statistical Analysis • Data Visualization

## 📌 Dashboard Preview

[Tableau Public Dashboard](https://public.tableau.com/app/profile/.73867364/viz/AB_Testing_final_work/ABTestingStatisticalAnalysis)

![A/B Testing Results](screenshots/ab_testing_results.png)

![Statistical Analysis](screenshots/ab_testing_analysis.png)

## 📌 Project Overview

The goal of this project is to analyze the results of four A/B tests using statistical methods, compare conversion rates between control and test groups, and determine whether the differences between them are statistically significant.

The analysis uses data on user interactions with a website, including information about sessions and target events at different stages of the user journey.

## 📌 Google Colab

[View the A/B Testing Analysis Notebook](https://colab.research.google.com/drive/1aLIoEi2TWCGBdf7dPXDp8sT2NcWrDb00?usp=sharing)

## 📌 Data

The analysis uses a CSV dataset extracted from a database using an SQL query and prepared for further analysis.

The dataset contains information about four A/B tests, each divided into two groups:

- **Group 1** — control group.
- **Group 2** — test group.

Main dataset fields:

- `date` — date;
- `country` — country;
- `device` — device type;
- `continent` — continent;
- `channel` — acquisition channel;
- `test` — A/B test number;
- `test_group` — test group number;
- `event_name` — event name;
- `value` — number of corresponding events.

## 📌 Data Quality Checks

At the initial stage, the structure and quality of the dataset were checked.

Key validation results:

- 800,996 rows and 9 columns in the original dataset;
- no missing values;
- the `date` column was converted to the date data type;
- unique values in categorical columns were checked;
- the range and distribution of values in the `value` column were examined;
- no zero or negative values were found;
- no fully duplicated rows were found;
- all four A/B tests contain both groups.

## 📌 Data Preparation

For further analysis, records containing information about the total number of sessions and four target events were selected.

After filtering, the resulting dataset contained 161,567 rows and 9 columns.

Using Pandas, the data was aggregated by test number and group. For each group, the total number of sessions and the number of sessions containing each target event were calculated.

To ensure accurate counts, the original SQL query used distinct session IDs.

## 📌 Target Conversion Metrics

The project analyzes four conversion metrics representing different stages of user interaction with an online store.

| Metric | Description |
|---|---|
| `add_payment_info / session` | Percentage of sessions in which users added payment information |
| `add_shipping_info / session` | Percentage of sessions in which users added shipping information |
| `begin_checkout / session` | Percentage of sessions in which users started the checkout process |
| `new_accounts / session` | Percentage of sessions in which a new account was created |

## 📌 Conversion Rate Calculation

Conversion rates were calculated for each of the four tests and each group.

The conversion rate is defined as the ratio of sessions containing a target event to the total number of sessions in the corresponding group:

**Conversion Rate (CR):**

`CR = (Number of sessions with the target event / Total number of sessions) × 100%`

The calculated values are used to compare the control and test groups and for further statistical analysis.

## 📌 Statistical Testing

To test the statistical significance of differences between the control and test groups, a **Two-proportion Z-test** was used.

A separate statistical test was performed for each of the four A/B tests and each of the four conversion metrics, resulting in 16 tests in total.

The following hypotheses were formulated for each test:

- **Null hypothesis (H₀):** the conversion rates of the two groups are equal.
- **Alternative hypothesis (H₁):** the conversion rates of the two groups are different.

A two-sided test was used with a statistical significance level of **α = 0.05**.

The Z-statistic and p-value were calculated for each pair of metrics.

A result is considered statistically significant if `p-value < 0.05`.

## 📌 Statistical Analysis Results

The results of the 16 statistical tests revealed three statistically significant differences:

- **Test 1:** `add_shipping_info` and `begin_checkout` — higher conversion rates in the test group (Group 2).
- **Test 4:** `new_accounts` — higher conversion rate in the control group (Group 1).

No statistically significant differences were found for the remaining metrics.

Thus, the results indicate statistically significant differences for specific metrics but do not provide grounds for claiming an overall advantage of one group across all analyzed metrics.

The absence of statistical significance does not prove that the groups are identical; it only indicates insufficient statistical evidence to confirm a difference.

## 📌 Exporting Results

The statistical testing results were saved in a separate CSV file for further use in Tableau.

The summary table includes the conversion rates of the test and control groups, the relative change in conversion rate, the Z-statistic, p-value, and statistical significance indicator.

[CSV Results](https://drive.google.com/file/d/1D55XSmFDZSFdWwQapYlzFAUcooXKs2af/view?usp=sharing)

## 📌 Tableau Results Visualization

An interactive dashboard was created in Tableau Public to present the results. It consists of two pages.

**1. A/B Testing Results — Overview**

The first page provides an overview of the A/B testing data, including its distribution by devices, traffic channels, continents, countries, and test groups.

It also presents a comparison of the number of events in the control and test groups, as well as the relative percentage change in the number of events.

**2. A/B Testing — Statistical Analysis**

The second page focuses on comparing conversion rates between the control and test groups and evaluating the statistical significance of the differences.

It includes:

- comparison of conversion rates between Groups 1 and 2 across four metrics;
- relative change in the test group's conversion rate compared to the control group;
- p-values and the statistical significance threshold of 0.05;
- a detailed table with statistical testing results;
- a filter by A/B test number;
- an explanation of the statistical methodology used.

[Tableau Public Dashboard](https://public.tableau.com/app/profile/.73867364/viz/AB_Testing_final_work/ABTestingStatisticalAnalysis)

## 📌 Conclusions

This project analyzes four A/B tests across four conversion metrics. A two-sided Two-proportion Z-test with a significance level of 0.05 was used to evaluate differences between the control and test groups.

The analysis revealed three statistically significant differences: two in Test 1, where the test group showed higher conversion rates for `add_shipping_info` and `begin_checkout`, and one in Test 4, where the control group had a higher conversion rate for `new_accounts`. However, the results do not indicate an overall advantage of either group across all analyzed metrics.

**Business Recommendations:**

- Investigate the positive results of Test 1 and check whether improvements in intermediate funnel stages are accompanied by an increase in completed orders.
- Analyze the reasons for the lower conversion rate of the test group for `new_accounts` in Test 4 to identify possible obstacles during account creation.
- Avoid drawing premature conclusions about the superiority of either variant for metrics without statistically significant differences. If necessary, continue the investigation or conduct repeat tests.
- Evaluate experiment results not only through individual conversion metrics but also through key business metrics, such as the number of completed orders and revenue.

Since descriptions of the changes tested in each experiment are not available, it is impossible to determine the causes of the observed differences or recommend implementing a specific variant. The recommendations outline directions for further analysis and validation of the results.

The project covers the full A/B testing analysis workflow: data extraction and validation using SQL, data processing and statistical analysis in Python, results export, and interactive visualization in Tableau.

# Excel Sales Analysis Dashboard
# Аналітичний дашборд продажів в Excel

## 📌 Огляд проєкту

Проєкт демонструє використання Microsoft Excel для аналізу даних про продажі та створення інтерактивного дашборда для бізнес-звітності.

Для об'єднання та аналізу даних із кількох пов'язаних таблиць використано функції пошуку, обчислювані поля, зведені таблиці, зведені діаграми та інтерактивні фільтри.

Проєкт моделює типове аналітичне завдання, яке може виконувати Junior Data Analyst.

## 📌 Попередній перегляд дашборда

![Dashboard](screenshots/dashboard.png)

## 📌 Дані

Використано синтетичний набір даних про продажі, згенерований за допомогою ШІ для навчальних цілей і портфоліо.

Дані імітують реляційну базу продажів і складаються з трьох пов'язаних таблиць:

- **Orders (Замовлення):** Order ID, Order Date, Customer ID, Product ID, Qty, Sales Manager.
- **Customers (Клієнти):** Customer ID, Customer Name, City, Segment.
- **Products (Товари):** Product ID, Product Name, Category, Unit Price.

**Обсяг даних:**
- Замовлення — 500 записів.
- Клієнти — 50 записів.
- Товари — 30 записів.

Період замовлень: 03.01.2025 – 31.12.2025.

## 📌 Модель даних

Таблиці пов'язані за допомогою полів Customer ID та Product ID, що утворює просту реляційну модель даних.

```text
Customers
    ▲
    │ Customer ID
    │
  Orders
    │
    │ Product ID
    ▼
  Products
```

## 📌 Перевірка якості даних

Перед аналізом проведено перевірку коректності та узгодженості даних:

- Відсутні пропущені значення.
- Customer ID та Product ID у відповідних довідниках унікальні.
- Усі Customer ID та Product ID із таблиці замовлень існують у відповідних таблицях.
- Order Date перетворено на формат дати Excel.

## 📌 Підготовка даних

Створено єдину аналітичну таблицю на основі Orders із додаванням інформації з таблиць Customers і Products.

Основні операції:
- **VLOOKUP** — отримання імен клієнтів, міст і сегментів.
- **INDEX + MATCH** — отримання назв товарів, категорій і цін.
- Обчислення **Revenue (Дохід)** за формулою `Qty × Unit Price`.

Підготовлена таблиця стала джерелом даних для зведених таблиць, діаграм і дашборда.

## 📌 Цілі проєкту

- Підготувати аналітичний набір даних із кількох пов'язаних таблиць.
- Проаналізувати показники продажів у Microsoft Excel.
- Створити інтерактивний дашборд для аналізу бізнес-показників.

## 📌 Використані навички Excel

- **Підготовка даних:** Excel Tables, структуровані посилання, перевірка даних, робота з кількома аркушами.
- **Функції пошуку:** VLOOKUP, INDEX + MATCH.
- **Функції Excel:** COUNTIF, COUNTA, IF, MIN, MAX.
- **Аналіз даних:** зведені таблиці, сортування, фільтр Top 10.
- **Візуалізація:** зведені діаграми, KPI-картки, зрізи, умовне форматування.

## 📌 Аналіз даних

За допомогою зведених таблиць досліджено основні аспекти продажів:

- Динаміка доходу протягом року.
- Дохід за категоріями та окремими товарами.
- Дохід за містами та сегментами клієнтів.
- Результати роботи менеджерів із продажу.
- Кількість проданих одиниць за категоріями.

## 📌 Інтерактивний дашборд

У Microsoft Excel створено інтерактивний дашборд для огляду результатів продажів і підтримки прийняття бізнес-рішень.

**Основні елементи:**

- KPI-картки: загальний дохід, кількість замовлень, кількість проданих одиниць, середня вартість замовлення.
- Зведені діаграми: дохід за місяцями, категоріями, містами, сегментами клієнтів і менеджерами, а також 10 найприбутковіших за доходом товарів.
- Інтерактивні зрізи для фільтрації за категоріями товарів, сегментами клієнтів і містами.

Зміна фільтрів автоматично оновлює показники та діаграми, дозволяючи досліджувати дані в різних розрізах.

## 📌 Основні результати

- Найвищий дохід зафіксовано у вересні, найнижчий — у січні.
- Категорія **Tech** забезпечила найбільшу частку загального доходу.
- **Laptop** став товаром із найвищим доходом зі значним відривом від інших.
- Найбільший дохід серед міст забезпечив **Kyiv**.
- Основну частку доходу сформували сегменти клієнтів **Regular** та **VIP**.
- Найвищий дохід серед менеджерів отримав **Oleh**.
- Категорія **Accessories** мала більшу кількість проданих одиниць, ніж **Furniture**, але принесла менший дохід. Це вказує на нижчу середню ціну продажу.

# Excel Sales Analysis Dashboard

## 📌 Project Overview

This project demonstrates how Microsoft Excel can be used to analyze sales data and build an interactive dashboard for business reporting.

The analysis combines data from multiple related tables using lookup functions, calculated fields, Pivot Tables, Pivot Charts, and interactive filters to answer key business questions.

The project simulates a typical sales reporting task performed by a Junior Data Analyst.

## 📌 Dashboard Preview 

![Dashboard](screenshots/dashboard.png)

## 📌 Dataset

This project uses a synthetic sales dataset generated with AI for educational and portfolio purposes.

The dataset was designed to simulate a relational sales database while allowing the focus to remain on Excel data preparation, analysis, and dashboard development rather than data collection.

It consists of three related tables:
### Orders

| Column |
|---------|
| Order ID |
| Order Date |
| Customer ID |
| Product ID |
| Qty |
| Sales Manager |

### Customers

| Column |
|---------|
| Customer ID |
| Customer Name |
| City |
| Segment |

### Products

| Column |
|---------|
| Product ID |
| Product Name |
| Category |
| Unit Price |


## 📌 Data Model
The tables are connected through Customer ID and Product ID, creating a simple relational data model similar to those commonly used in sales reporting systems.
```
Customers
▲
│ Customer ID
│
Orders
│
│ Product ID
▼
Products
```
## 📌 Data Quality Checks

Before starting the analysis, the dataset was validated to ensure consistency and correctness.

### Validation Results

| Check | Result |
|--------|--------|
| Missing values | ✅ None |
| Customer IDs are unique | ✅ Yes |
| Product IDs are unique | ✅ Yes |
| All Customer IDs exist in Customers | ✅ Yes |
| All Product IDs exist in Products | ✅ Yes |
| Order Date converted to Excel date format | ✅ Yes |
| Order date range | ✅ 03 Jan 2025 – 31 Dec 2025 |

### Dataset Size

| Table | Records |
|--------|--------:|
| Orders | 500 |
| Customers | 50 |
| Products | 30 |

## 📌 Data Preparation

A single analysis table was created by enriching the **Orders** table with related information from the **Customers** and **Products** tables.

The following steps were performed:

- Retrieved customer information (`Customer Name`, `City`, `Segment`) using **VLOOKUP**.
- Retrieved product information (`Product Name`, `Category`, `Unit Price`) using **INDEX + MATCH**.
- Calculated **Revenue** using the formula `Qty × Unit Price`.

The resulting analysis table served as the data source for Pivot Tables, charts, and the interactive dashboard.

## 📌 Project Goals

The main objectives of this project were:

- Prepare an analytical dataset from multiple related tables.
- Analyze sales performance using Microsoft Excel.
- Build an interactive dashboard for business reporting.

## 📌 Excel Skills Demonstrated

### Data Preparation
- Excel Tables
- Structured References
- Data Validation
- Working with Multiple Worksheets

### Lookup Functions

- VLOOKUP
- INDEX + MATCH

### Excel Functions

- COUNTIF
- COUNTA
- IF
- MIN
- MAX

### Data Analysis

- Pivot Tables
- Sorting
- Top 10 Value Filters

### Dashboard Components

- Pivot Charts
- KPI Cards
- Slicers
- Conditional Formatting

## 📌 Data Analysis

The dataset was analyzed using Pivot Tables to answer key business questions related to sales performance.

### Business Questions

1. **How did revenue change throughout the year?**
   - Analyzed monthly revenue trends to identify periods of higher and lower sales.

2. **Which product categories generate the most revenue?**
   - Compared revenue across product categories to identify the strongest revenue drivers.

3. **Which products generate the highest revenue?**
   - Identified the Top 10 products contributing the most to total revenue.

4. **Which cities generate the highest revenue?**
   - Compared revenue across different cities.

5. **Which customer segments generate the most revenue?**
   - Compared revenue across customer segments to identify the highest-value sales groups.

6. **Which sales managers generate the most revenue?**
   - Compared revenue generated by each sales manager.

7. **How does product quantity differ by category?**
   - Compared the number of units sold across product categories and analyzed how it differs from revenue.

## 📌 Dashboard

An interactive dashboard was built in Microsoft Excel to provide a clear overview of sales performance and support business decision-making.

The dashboard allows users to explore sales data dynamically using slicers while KPI cards and Pivot Charts update automatically based on the selected filters.

### Dashboard Features

- Interactive Dashboard
- KPI Cards
- Pivot Charts
- Slicers
- Automatic chart updates based on slicer selections

### KPI Cards

- Total Revenue
- Total Orders
- Total Quantity Sold
- Average Order Value

### Charts

- Revenue by Month
- Revenue by Category
- Revenue by City
- Revenue by Customer Segment
- Revenue by Sales Manager
- Top Products by Revenue

The dashboard enables users to quickly identify sales trends, compare business performance across different dimensions, and interactively filter the results by product category, customer segment, and city.

## 📌 Key Findings

- Monthly revenue fluctuated throughout the year, with the highest revenue recorded in September and the lowest in January.
- The **Tech** category generated the largest share of total revenue.
- **Laptop** was the highest-revenue product by a significant margin.
- **Kyiv** generated the highest revenue among all cities.
- **Regular** and **VIP** customer segments accounted for the majority of total revenue.
- **Oleh** generated the highest revenue among all sales managers.
- Comparing revenue with units sold revealed that **Accessories** sold more units than **Furniture** but generated less revenue, suggesting a lower average selling price.

