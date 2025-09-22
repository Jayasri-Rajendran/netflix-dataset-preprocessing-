# netflix-dataset-preprocessing-
"Excel-based cleaning and preprocessing of the Netflix Movies &amp; TV Shows dataset for analysis."
Data Analyst Internship – Task 1 (Excel Version)
Dataset
Netflix Movies and TV Shows dataset (Kaggle).
Objective
To clean and preprocess the Netflix dataset in Excel, ensuring consistency, accuracy, and readiness for analysis.
Data Cleaning Process
1. Handled Missing Values
Filled missing director entries with “Unknown”.
Replaced missing cast with “Not Available”.
Replaced missing country with “Unknown”.
Standardized missing rating as “Not Rated”.
Forward filled date_added where possible.
2. Removed Duplicates
Used Excel’s Remove Duplicates tool to ensure each Netflix title appears only once.
3. Standardized Text Formats
Converted rating values to uppercase for uniformity.
Applied proper case to country names.
4. Standardized Date Formats
Formatted date_added into DD-MM-YYYY for consistency.
5. Renamed Columns
Cleaned headers by converting them to lowercase and replacing spaces with underscores (e.g., show_id → show_id, release year → release_year).
6. Checked & Validated Data Types
Ensured release_year and duration are stored as numeric values.
Confirmed date_added is stored as a valid date.
Deliverables
netflix_titles.csv → Raw dataset.
netflix_cleaned.xlsx → Cleaned dataset.
README.md → Documentation of the process.
Outcome
The Netflix dataset is now cleaned, structured, and analysis-ready. It can be directly used for visualization, trend analysis, and insights generation.
