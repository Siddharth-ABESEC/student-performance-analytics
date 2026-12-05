
# Student Performance and Attendance Dashboard

## Project Overview
This project analyzes student academic performance
and attendance using Python, Oracle SQL, PL/SQL
and Power BI.

## Technologies Used
- Python
- Pandas
- NumPy
- Oracle SQL
- PL/SQL
- Power BI

## Main Features
1. Student performance analysis
2. Attendance monitoring
3. Automatic grade calculation
4. Student ranking
5. Subject-wise performance
6. Department-wise analysis
7. Pass percentage calculation
8. Topper identification
9. Low attendance detection

## Project Execution

Install dependencies:

pip install -r requirements.txt

Generate sample datasets:

python src/generate_data.py

Run analysis:

python src/main.py

Run tests:

python -m unittest discover -s tests -v

## Database
Execute SQL files in the following order:

1. 01_create_tables.sql
2. Import CSV data
3. 04_grade_procedure.sql
4. 02_analysis_queries.sql
5. 03_create_views.sql

## Dashboard
The Power BI dashboard presents
student results, attendance and
academic performance.

## Dataset
The included dataset is synthetic
and generated for demonstration.

## Author
Siddharth Singh