## 1 Create RAW Database
Create MySQL database named 'SouthAmericaHappiness_Raw' that is to contain the extracted datasets.

- Source: 1_CreateRawDatabase.sql  
- Environment: MySQL Workbench  

## 2 Extract: World Bank Indicator
Extract the 'School Enrollment, primary and secondary (gross), gender parity index (GPI)' from the World Bank API.  The 'pandas_datareader' library is used to pull the data from the World Bank API into a DataFrame which is then loaded into the 'WorldBank_SE.ENR.PRSC.FM.ZS' table in the 'SouthAmericaHappiness_Raw' MySQL database. 

- Source: 2_Extract_WorldBank.ipynb
- Environment: Jupyter Notebook
  
## 3 Extract: 

