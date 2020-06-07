Welcome to the "pandemicgoldprices" Wiki!

Here is our Trello board: https://trello.com/b/RUuhudYK/gold-or-bust

We had a habit in the beginning of getting too caught up in the economics of this... We think that our goal should be presenting as much relevant data as we can from many compelling sources.

Source #1:
Dow Jones Industrial Average Performance vs. Gold (as an asset in a portfolio) Performance  
https://www.macrotrends.net/2608/gold-price-vs-stock-market-100-year-chart  
Our analysis: Long-term, Gold underperforms the DOW on a return basis but is it a good hedge against it.

Per the project requirement, we will store the data in a database. MongoDB is our database of choice, because the data that we have is non-relational.
We will also store and retrieve the data in a Python file - database.py - loading the CSV files into MongoDB as one big table (with many rows).

Designing database table(s):

First, we get date ranges for each of the five latest pandemics.

We will work on etl.py to dump data into the MongoDB database with a row for each date.
Some data munging in pandas may be needed.

We will create back end routes...  
We will use the Flask library to create an app.py with routes (for our pages).
Route/Page ideas: current data, historical data, discussion/theory/methods, one for each pandemic, home

The "Render" functions:  
To "render" plots  
To convert the notebook into a Python file with function  
To create/load latest data page now

Front-end:  
HTML pages: layout, buttons  
Must do the current data model first...  

Scientific Research Q: How will the data be analysed?  