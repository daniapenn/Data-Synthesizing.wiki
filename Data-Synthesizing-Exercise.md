Welcome to the Data-Synthesizing wiki!

# About Me #
| Name              | Major       | Minor  | School |Year  | Github |
| :---              |    :---:    | :---: | ---:|:---: | ---:|
| Dania Pennimpede  | Software Engineering  | Finance| McGill University  | U3 | [daniapenn](https://github.com/daniapenn) |

# Scope of Project #

Given a [data set](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbERPelhtQVJ2Sjg2OHpiV01tZjFiRTdrUkpfUXxBQ3Jtc0trSmRXVkxwTC0yY3FVYnVLM0dFWVRfYmRlMkNOOExvZEVkSE44bWRXREdnZFVEaERtQjNCdFdLRlNWMjZEVXFXMXlSMDU0YWdFdkt2WkljSFN6ajRpTnJMUkJfbm45R3k5am95STZPTEZweHdZRmp1Yw&q=https%3A%2F%2Fwww.sqlservertutorial.net%2Fwp-content%2Fuploads%2FSQL-Server-Sample-Database.zip&v=1pHYKdyRvrw), create an executive dashboard using SQL, Python and Tableau

# Step 1 #

1. Using Azure Data Studio, create a new database called Bikestore
2. Open and execute the create object query file found in the data set link
3. Open and execute the load data query file found in the data set link
4. Clean the data by only selecting the columns wanted from the multiple tables (USE SQL SELECT, FROM, JOIN, ON and GROUP BY) as shown in [my SQL code file](https://github.com/daniapenn/Data-Synthesizing/blob/main/SQL%20Code) 
5. The table should have these [values](https://github.com/daniapenn/Data-Synthesizing/blob/main/Results.csv)

# Step 2 #

Now that we have our final table, we will export it to Excel by using the Save as Excel feature in Azure Data Studio.

Once in Excel, follow these steps:

1. Create new column called brand_name 
2. Copy paste the data from product_name into the brand_name column since the brand is the first word of the product name
3. Select the whole brand_name column and click Find & Select, then Replace, then enter  * (one space character followed by the asterisk sign)
4. Create pivot tables for each metric that we want to show
5. Create graphs for each pivot table
6. Create filters using Slicers

[Here is the final result in Excel](https://github.com/daniapenn/Data-Synthesizing/blob/main/Results.xlsx)

# Step 3 #
Now we want to recreate the same executive dashboard in Tableau that we have in Excel

1. Import the Excel file into Tableau so that all the clean data is present
2. Create Worksheets with the same graphs created in Excel
3. Create a Dashboard that contains all the worksheets

[Here is the final result in Tableau](https://github.com/daniapenn/Data-Synthesizing/blob/main/Results.twbx)

Please contact me at dania.pennimpede@mail.mcgill.ca if you are unable to view anything!







