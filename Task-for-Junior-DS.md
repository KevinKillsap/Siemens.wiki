### TASK 1: Binary Classification
You are requested to solve a binary classification problem, for which both a dataset is provided. The dataset （ Refer to file under code) is split into two tables, which should be combined first. The “id” column is present in both tables and should be used for matching. The “class” column is the target variable.

We expect to receive:
Your code (commented, so that we can easily read and understand it);
A short text including your observations about the problem, any interesting findings you have and a description of the results.

### TASK 2: Date Functions
Write a function that takes as input two timestamps of the form 2017/05/13 12:00 and calculates their differences in hours.
Expand the above function to only count working hours (09:00-18:00 on weekdays). You can neglect public holidays.
Examples: 2017/10/13 19:00 minus 2017/10/13 17:10 = 0 minutes / 0 hours 2017/10/13 17:00 minus 2017/10/13 16:10 = 50 minutes / with rounding 1 hour Note: Only the difference in hours needs to be returned

### TASK 3: SQL
Table name: Customer Customer_ID Country Industry C1 DE Automotive C2 EN Healthcare C3 CH F&B .. .. .. Table name: Sales Sale_ID Invoice_Total Customer_ID Date S1 10 C22 2016/04/20 S2 56 C100 2016/04/22 S3 15 C1 2016/04/23 .. .. ..

Write a SQL query that displays the number of customers per industry.
Write a SQL query that displays the average invoice total per industry.
Write a SQL query that displays what each customer spent per month, if that value is bigger than 100. NOTE: Solve these tasks using SQL (or MySQL) code.