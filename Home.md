Welcome to the pandemicgoldprices wiki!

Get availabilities of everyone . 

I think we can get too caught up in the economics here. 
I think our goal should be presenting as much relevant data from different sources
The reader can decide 

Growth of dow versus growth of gold 
https://www.macrotrends.net/2608/gold-price-vs-stock-market-100-year-chart
Gold underperforms the DOW on a return basis long term but is it a good hedge 

Compile data 
Sources : 
Get pandemic data 

Store the data in a DB 
Mongo DB
Python store data ( database.py) - load CSV files into mongo as one big table
Lots of rows { date: 01/01/1250 , goldprice:  23.50   , Dowprice:  16.50 , altgoldmeasure : 23 }
Python retrieve data (database.py) 



Design database table(s)

Get date ranges for pandemics 

Work on etl.py to dump data into  mongo with a row for each date 
Some data munging in pandas may be needed 
How are nulls deal with ? 


Create back end routes 
Flask app with routes : pages 
Current data
Historical data
Discussion/theory/methods 
Perhaps a page for each pandemic 
Home







Render functions : 

Render plots 

Convert notebook into a python file with a function 

Create latest data page now 



Front end : 
Html pages : layout : buttons 
Do the current data model first 


Scientific research : how will data be analysed? 

Documentation 











