# Wk-7-data-analysis-and-visualization

# Student Exam Scores Data Analysis & Visualization

This project analyzes student exam scores using Python, pandas, and visualization libraries.

## Files

- [main.ipynb](main.ipynb): Jupyter notebook with all analysis and visualizations.
- [student_exam_scores.csv](student_exam_scores.csv): Dataset containing student records.

## Notebook Cell Overview

1. **Import Libraries**  
   Imports pandas, matplotlib, numpy, and seaborn for data analysis and visualization.

2. **Assignment Title**  
   Prints "WEEK 7 ASSIGNMENT" for context.

3. **Load Data**  
   Reads `student_exam_scores.csv` into a DataFrame, prints confirmation and first five rows.

4. **Summary Statistics**  
   Displays descriptive statistics for all columns.

5. **Shape of Data**  
   Prints the shape (rows, columns) of the dataset.

6. **Missing Values**  
   Prints the count of missing values for each column.

7. **Attendance Grouping**  
   Categorizes students by attendance percentage, groups by category, and prints mean statistics for each group.

8. **Mean Score Progression Plot**  
   Plots the expanding mean of exam scores to show progression as more students are added.

9. **Bar Chart: Previous Score Category**  
   Plots average exam score by previous score category (requires `avg_exam_by_category` variable).

10. **Histogram: Exam Score Distribution**  
    Plots a histogram of exam scores with mean line.

11. **Scatter Plot: Hours Studied vs Exam Score**  
    Plots hours studied against exam score, adds a trend line.

12. **Key Insights**  
    Prints average, highest, lowest exam scores, and correlations between hours studied/attendance and exam score.

## Usage

1. Open [main.ipynb](main.ipynb) in Jupyter or VS Code.
2. Ensure [student_exam_scores.csv](student_exam_scores.csv) is present in the same directory.
3. Run all cells to see data analysis and visualizations.

## Requirements

- Python 3
- pandas
- matplotlib
- numpy
- seaborn

Install dependencies with:

```sh
pip install pandas matplotlib numpy seaborn
