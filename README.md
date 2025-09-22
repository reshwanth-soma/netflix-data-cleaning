# netflix-data-cleaning
Data cleaning project using Excel (Netflix dataset)

This project demonstrates data cleaning using Excel on a Netflix dataset.  
The dataset contains details of shows and movies available on Netflix, such as title, director, cast, release year, duration, rating, and more.

Files in this Repository

cleaned_netflix_titles_only.xlsx  
  The cleaned version of the dataset.  
  - Missing values in `director`, `cast`, `country`, and `rating` were filled with placeholders (`Unknown` or `Not Rated`).  
  - Dates in `date_added` were standardized to `dd-mm-yyyy`.  
  - `duration` was split into two columns: `duration_num` (number) and `duration_unit` (minutes / seasons).  
  - Release year was converted to numeric.  
  - Extra whitespace removed across text fields.

summary.txt
  A text summary of the cleaning process:
  - Number of rows and columns before and after cleaning  
  - Duplicates check  
  - Missing value handling  
  - Columns added (`date_added_std`, `duration_num`, `duration_unit`)  
  - Final notes on dataset readiness

 Steps Performed in Cleaning

1. Removed duplicates  
   Checked and confirmed no duplicate `show_id` rows remained.

2. Handled missing values 
   - Filled missing `director` and `cast` with `"Unknown"`  
   - Filled missing `rating` with `"Not Rated"`  
   - Filled missing `country` with `"Unknown"`

3. Standardized dates 
   - Converted `date_added` into proper date format  
   - Added a standardized column: `date_added_std (dd-mm-yyyy)`

4. Split duration 
   - Extracted numeric part into `duration_num`  
   - Extracted unit (min/Seasons) into `duration_unit`

5. Ensured consistency 
   - Trimmed whitespace in text columns  
   - Converted `release_year` to numeric


 How to Use

- Download cleaned_netflix_titles_only.xlsx 
- Open in Excel or any spreadsheet software  
- Use filters, pivot tables, or charts for analysis  
- Refer to summary.txt to understand cleaning steps


 About

This repository was created as part of a data cleaning task to show:  
- How raw data can be standardized  
- How missing values and formats are handled  
- How Excel can be used to prepare a dataset for analysis
