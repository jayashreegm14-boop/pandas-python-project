# 📊 Pandas Data Analysis Practice

Hands-on data analysis projects using **Python, Pandas, NumPy and Matplotlib**. They cover the basics of the data workflow: building a dataset, finding and fixing missing values, creating new columns, and visualizing results.

## 📌 Project Overview

This repository has two mini projects:

1. **Student Marks Analysis**: detects missing marks, fills them with column averages, and compares students across subjects with a bar chart.
2. **Product Sales Analysis**: builds a product sales dataset and calculates revenue for each row.

## ❓ Problem Statement

Real-world data is rarely clean. It has missing values, inconsistent spellings and values that need calculating before they mean anything.

These projects show how to prepare raw data and turn it into something you can analyze and visualize.

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook / Google Colab

## ⚙️ How It Works

### Student Marks Analysis
1. Create a DataFrame with marks in Python, Java and SQL, with some values missing (`np.nan`).
2. Detect missing values with `df.isnull()` and `df.isnull().sum()`.
3. Fill the gaps with each subject's mean using `fillna()`.
4. Plot a grouped bar chart comparing all students.

### Product Sales Analysis
1. Create a DataFrame with Product, Category, Quantity, Price and Rating.
2. Calculate revenue with `np.multiply(df['Quantity'], df['Price'])`.
3. Store the result in a new `Revenue` column.

## 💡 My Learnings

- Missing values can be found and counted in two lines of code.
- Mean imputation is a quick fix, but it changes your data, so use it knowingly.
- NumPy and Pandas work well together for column calculations.
- Small data-entry mistakes (like `Electornics` or `keyboard` vs `Keyboard`) cause real problems in grouping and analysis.
- A chart shows patterns that a table hides.

## 🌍 Real-World Use Cases

- Cleaning survey and exam data
- Sales and revenue reporting
- Student performance dashboards
- Preparing datasets for machine learning
- Inventory and e-commerce analysis

## 🚀 Getting Started

```bash
git clone https://github.com/[your-username]/pandas-data-analysis-practice.git
cd pandas-data-analysis-practice
pip install pandas numpy matplotlib jupyter
jupyter notebook
```

Then open the notebook of your choice and run the cells.

## 📸 Screenshots

| Missing value detection | Student marks chart |
|---|---|
| ![Missing values](screenshots/missing_values.png) | ![Chart](screenshots/marks_chart.png) |

| Product dataset | Revenue column |
|---|---|
| ![Dataset](screenshots/product_data.png) | ![Revenue](screenshots/revenue.png) |

## 🔮 Future Improvements

- Standardize category and product names (fix typos and casing)
- Add `groupby()` analysis by category
- Visualize revenue by product
- Load data from CSV files

## 🤝 Feedback

Suggestions are welcome. Feel free to open an issue or a pull request.

## 👤 Author

**[Your Name]**
[LinkedIn profile link] | [GitHub profile link]
