I was experimenting with the pyalgotrade library, but I quickly realized that it didn't offer the flexibility that I needed for my trading strategies. Instead, I decided to build my own library and I think that most people who want to use it for Quantitative Trading research will enjoy the flexibility and simplicity of it.

This page provides a basic tutorial for creating your own trading strategy and running simulations that implement it using this library. I will provide the steps necessary for doing so and it is recommended that you complete each step below on your own machine in order to understand what is going on.

## Step 1: Setup your environment

### Exercise

If you haven't already: 
* Install Python 2.7.
* Install a Python IDE (I use Pycharm).
* 'git clone' this repository to your computer (Call destination directory [root]).
* In your Python IDE, open the cloned project.

## Step 2: Prepare historical data

### General Information

The Data will be contained inside the 'feeds' folder of the project in Excel files.

### Default Feeds

Facts about '\feeds\Default Feeds':
* In the Default Feeds folder, .csv files contain time series data.
* In the Default Feeds folder, .csv files have three columns.
* Those columns are 'Entity', 'Time' and 'Value'. 
* Row 1 contains those three headings. 
* So cell A1 is 'Entity', cell A2 is 'Time', cell A3 is 'Value'.
* All other rows contain the actual data.

Information about data in 'Default Feeds' .csv files:
* 'Entity' data may (but doesn't have to) pertain to a financial instrument like 'EURUSD'.
* 'Time' equals time in seconds since 00:00:00 January 1st, 1900 UTC.
* 'Value' is usually the price of a financial instrument.

### Other Notes about 'Entity', 'Time' and 'Value'

Facts about 'Entity' in input data feeds:
* Entity does not necessarily have to be a financial instrument.
* Entity could be anything that changes over time.
* Entity could represent a price, day of the week, temperature etc.
* Entity is always a string.

Facts about 'Time' in input data feeds:
* Time is the time in seconds since 00:00:00 January 1st, 1900 UTC.
* Time should be a double type.

Facts about 'Value' in input data feeds:
* Value should be a double type.
* Value in a row where 'Entity' is a financial instrument represents price.
* Value may refer to other things like the time of year or temperature.

### Exercise

Make sure the 'Default Feeds' folder contains some relevant data.
* Ensure 'Default Feeds' has at least one '.csv' file.
* '.csv' files in 'Default Feeds' have columns 'Entity', 'Time', 'Value'.
* '.csv' files in 'Default Feeds' contain some historical data.

## Step 3: Load historical data

In this step we will be loading historical data into the database.

The default sqlite database is called simplealgotrade.db.

### Exercise

To load the historical data into the database:
* Open the smoke_test_ReadValues.py module in your python IDE.
* Run the code in this module.
* Now there should be a simplealgotrade.db file in [root] directory.

## Step 4: Observe the Trading Strategy TradeRule_WeekBuy.

So far we read data into our local database called 'simplealgotrade.db'. 
Now take a look at the following module called _TradeRule_WeekBuy_:

```
__author__ = 'Daniel'

from TradeRule import *
from ReadValue import *
from Trade import *

class TradeRule_WeekBuy(TradeRule):
    def assess(self, pPortfolio, pTime):
        # This trade rule takes a long position in 'EURUSD' at midnight the first 2 days of every 7 days
        # This trade rule exits this position at midnight at the end of the 2nd day
        print("Assessing at time:", str(pTime))
        if 'EURUSD' not in pPortfolio.keys():
            pPortfolio['EURUSD'] = 0
        if pTime % (60*60*24*7) <= 60*60*24*2 and pPortfolio['EURUSD'] == 0: # If statement to enter long position.
            print 'Buy EURUSD at price ', ReadValue('EURUSD', pTime)
            if ReadValue('EURUSD', pTime) != 0:
                self.units = int(pPortfolio['__cash__'] / ReadValue('EURUSD', pTime))
                return Trade(pTime, 'EURUSD', self.units)
        if pTime % (60*60*24*7) >= 60*60*24*2 and pPortfolio['EURUSD'] != 0: # If statement to exit long position.
            print 'Sell EURUSD at price ', ReadValue('EURUSD', pTime)
            return Trade(pTime, 'EURUSD', -self.units)
            self.units = 0
        return None
```
### What the trade logic says:

This trade rule is an implementation of a trading strategy where:
* We purchase as much 'EURUSD' as possible at the beginning of every week (60*60*24*7 second time period)
* We exit this position two days later (Convert back to 'USD')

### How to build your own trade logic

Here are the steps to create your own trade rule:
* Create a class
* Ensure the class inherits TradeRule
* Override the assess method

Now in the assess method:
* We define the trading logic.
* Parameters are the current portfolio and current time.
* We return a trade object (time, instrument, units).
* We return None when no trade is to be executed.
* In simulations, 'assess' is called over time to place trades.

## Step 5: Run a Simulation on the strategy TradeRule_WeekBuy and observe the results.

First, notice that it implements

# 