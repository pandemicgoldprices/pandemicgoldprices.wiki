Welcome to the "pandemicgoldprices" Wiki!

Our Trello board: https://trello.com/b/RUuhudYK/gold-or-bust

We had a habit in the beginning of getting too caught up in the economics... We think that our goal should be presenting as much relevant data as we can from different sources.

Dow Jones Industrial Average Performance vs. Gold (as an asset in a portfolio) Performance
https://www.macrotrends.net/2608/gold-price-vs-stock-market-100-year-chart
Our analysis: Long-term, Gold underperforms the DOW on a return basis but is it a good hedge against it.

Compiling data
Sources: 
Get pandemic data

Per the project requirement, we will store the data in a database. MongoDB is our database of choice, because the data we have is non-relational.
We will also store and retrieve the data in a Python file - database.py - loading the CSV files into MongoDB as one big table.
There are lots of rows; e.g., date, goldprice, Dowprice, altgoldmeasure, etc.

Designing database table(s):

First, we get date ranges for each of the (minimum) five pandemics.

We will work on etl.py to dump data into the MongoDB database with a row for each date.
Some data munging in pandas may be needed.
How will nulls be dealt with?

We will create back end routes... 
We will use the Flask library to create an app.py with routes (for pages).
Route/Page ideas: current data, historical data, discussion/theory/methods, one for each pandemic, home

The "Render" functions: 
To "render" plots 
To convert notebook into Python file with function 
To create/load latest data page now

Front-end: 
HTML pages: layout, buttons 
Must do the current data model first...

Scientific Research Q: How will the data be analysed? 

Documentation
