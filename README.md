# 🎮 Exploratory Data Analysis: Global Video Game Sales

---

## 📌 Project Overview

**Author:** Vaani Bhatnagar  

This project performs a **comprehensive Exploratory Data Analysis (EDA)** on historical **video game sales data** to uncover trends, patterns, and market dynamics across platforms, genres, publishers, and geographic regions.

The analysis focuses on identifying **which types of games perform best**, **which platforms dominate the industry**, and **how sales vary across different global markets**.

---

## 🛠 Tools & Technologies

The analysis was performed using the following tools and libraries:

- **Python**
- **NumPy**
- **Pandas**
- **Jupyter Notebook**

---

## 🎯 Analytical Objectives

The goal of this project is to analyze **historical video game sales data** to understand key industry patterns.

### Key Questions Addressed

- Which **genres generate the highest global sales?**
- Which **platforms dominate the gaming market?**
- How do **sales vary across different regions**?
- How have **video game sales evolved over time**?
- Which **publishers contribute the most to global sales**?

---

## 📂 Project Structure

EDA-Video-Game-Sales/
│
├── EDA_VideoGameSales.ipynb
├── vgsales.csv
└── README.md


### Description

| File | Description |
|-----|-------------|
| **EDA_VideoGameSales.ipynb** | Jupyter notebook containing the complete exploratory data analysis |
| **vgsales.csv** | Dataset containing video game sales data |
| **README.md** | Project documentation |

---

## 📊 Dataset Description

The dataset contains **historical records of video game sales** across multiple platforms and geographic regions.

### Dataset Features

| Column | Description |
|------|-------------|
| **Name** | Game title |
| **Platform** | Gaming console |
| **Year** | Release year |
| **Genre** | Game genre |
| **Publisher** | Publishing company |
| **NA_Sales** | North America sales (millions) |
| **EU_Sales** | Europe sales (millions) |
| **JP_Sales** | Japan sales (millions) |
| **Other_Sales** | Sales in other regions |
| **Global_Sales** | Total worldwide sales |

The dataset includes both:

- **Categorical variables** (genre, platform, publisher)
- **Numerical variables** (regional and global sales)

---

## 🔎 Data Exploration Process

The exploratory analysis follows several structured steps.

### 1️⃣ Data Loading & Initial Exploration

- Import required libraries
- Load dataset using **Pandas**
- Inspect dataset structure
- Check dataset dimensions

---

### 2️⃣ Data Quality Assessment

- Missing value analysis
- Duplicate record detection
- Dataset structure inspection

---

### 3️⃣ Descriptive Statistics

Statistical summaries were generated to understand the distribution of numerical variables such as:

- Global sales
- Regional sales
- Release years

This helps identify **data variability and distribution patterns**.

---

### 4️⃣ Categorical Data Analysis

The project explores categorical variables including:

- **Game Genres**
- **Platforms**
- **Publishers**

Key metrics analyzed:

- Frequency distribution
- Cardinality of categorical variables
- Popular categories

---

### 5️⃣ Market Performance Analysis

Multiple dimensions of the gaming market were analyzed.

#### Genre Performance

- Total global sales by genre
- Identification of **top-performing genres**

#### Platform Performance

- Total global sales per platform
- Analysis of **most successful gaming consoles**

#### Publisher Market Share

- Sales contribution of major publishers
- Identification of **industry leaders**

---

### 6️⃣ Regional Sales Analysis

Regional sales were examined to understand the **global gaming market distribution**.

Regions analyzed:

- North America
- Europe
- Japan
- Other regions

---

### 7️⃣ Time Trend Analysis

Sales trends over time were evaluated to identify:

- **Peak industry growth periods**
- Changes in sales patterns across years

---

### 8️⃣ Correlation Analysis

Correlation analysis was performed between:

- Regional sales
- Global sales

This helps determine how **regional markets influence total worldwide revenue**.

---

### 9️⃣ Outlier Detection

Outliers in **Global Sales** were detected using the **Interquartile Range (IQR)** method.

These outliers represent **blockbuster games with exceptionally high sales**.

---

### 🔧 Feature Engineering

A new feature was created to identify the **dominant sales region** for each game.



This helps analyze **which region contributes most to individual game success**.

---

## 📈 Key Insights

### 🎯 1. Video Game Sales Are Highly Skewed

Global sales distribution is **strongly right-skewed**, meaning:

- A **small number of blockbuster games dominate revenue**
- Most games achieve relatively **low sales**

---

### 🎮 2. Action and Sports Genres Dominate

Genre analysis shows that **Action** and **Sports** games generate the highest global sales due to:

- Large audience appeal
- Competitive gameplay
- Strong franchise ecosystems

---

### 🕹 3. Certain Platforms Dominate the Market

The most commercially successful platforms include:

- **PlayStation 2**
- **Xbox 360**
- **PlayStation 3**
- **Nintendo Wii**
- **Nintendo DS**

These consoles had **large user bases and strong developer support**.

---

### 🌎 4. North America Is the Largest Gaming Market

Regional sales analysis shows that:

- **North America** contributes the largest share of global sales
- Followed by **Europe** and **Japan**

This highlights the **economic importance of the North American gaming market**.

---

### 🏢 5. Major Publishers Control Large Market Share

Top publishers include:

- Nintendo
- Electronic Arts
- Activision
- Sony Computer Entertainment
- Ubisoft

These companies dominate through **popular franchises and global distribution networks**.

---

### 📅 6. Peak Sales Occurred in the Late 2000s

The gaming industry experienced **peak sales between 2006–2010**, with **2008 recording the highest sales volume**.

This corresponds with the success of:

- Wii
- Xbox 360
- PlayStation 3

---

### 📊 7. Regional Sales Strongly Influence Global Revenue

Correlation analysis shows **strong positive relationships** between regional and global sales.

In particular:

- **North America**
- **Europe**

have the strongest influence on **global revenue performance**.

---

### 🏆 8. Nintendo Titles Dominate Best-Selling Games

Top-selling games include iconic Nintendo franchises such as:

- **Wii Sports**
- **Super Mario Bros**
- **Mario Kart Wii**
- **Pokémon**

These titles demonstrate **Nintendo's long-term market dominance**.

---

## 📌 Final Conclusion

This exploratory analysis provides a **comprehensive overview of the global video game industry**, revealing key patterns in:

- Genre popularity
- Platform dominance
- Regional market demand
- Publisher influence

The findings highlight the **hit-driven nature of the gaming industry**, where a small number of blockbuster titles generate the majority of revenue.

Understanding these patterns can help developers, publishers, and analysts make **data-driven decisions about game development, marketing strategies, and platform investments**.

---

## 🚀 Future Improvements

Possible extensions to this project include:

- Data visualization using **Matplotlib / Seaborn**
- Interactive dashboards with **Plotly or Power BI**
- Predictive modeling for **future game sales**
- Genre trend forecasting using **machine learning**

---

## 👩‍💻 Author

**Vaani Bhatnagar**

Data Science Enthusiast  
Passionate about **data analysis, machine learning, and real-world data insights**.

---
