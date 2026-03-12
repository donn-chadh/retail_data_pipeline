Retail data pipeline

Extract:
- defined an extract function to take stored SQL data and merge it with a parquet file

Transform:
- defined the transform funciton to fill missing data with the median values in numeric columns only. I could have passed the columns through a dict, however, that is long winded and goes against PEP 8 conventions
- Created a month column for future analysis
- Filtered for Weekly_ sales above 10K
- Selected columns to keep rather than drop due to the amount of unwanted columns VS wanted columns

weekly_sales_per_month
- defined this function outside transform as the task requred two seperate files, clean.csv and agg.csv. Ultimatily allowing transform to handle the cleaning and weekly_sales_per_month to handle the aggreation
- Created Avg_Sales column via .agg(), this is something new I learned as I had prviously operated the on weekly_sales in the transform section which tecnically is correct but goes against the best practise of keeping cleaning and aggregating seperate.
- It also imporoves readability, reusability and testability.

Load
- Defined the load fucntion to take two file paths

Validation
- This was an interesting one, in order to pass the project I was requried to def the function to take one file path. Personally I would have defined it and did orignally define it to take two file paths.
- The questions also does not stipulate the need for raise Exception, however, for practise and best practise I included it.

Requirements
- Python 3.7+
- pandas
- A PostgreSQL connection with the grocery_sales table accessible as a DataFrame
