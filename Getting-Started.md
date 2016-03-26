I was experimenting with the pyalgotrade library, but I quickly realized that it didn't offer the flexibility that I needed for my trading strategies. Instead, I decided to build my own library and I think that most people who want to use it for Quantitative Trading research will enjoy the flexibility and simplicity of it.

This page provides a basic tutorial for creating your own trading strategy and running simulations that implement it using this library. I will provide the steps necessary for doing so and it is recommended that you complete each step below on your own machine in order to understand what is going on.

## Step 1: Setup your environment.
If you haven't already: 
* Install Python 2.7
* Install a Python IDE (I use Pycharm)
* 'git clone' this repository to a directory on your local machine (I will now refer to this directory as [root])
* In your Python IDE, open the location where you saved this project ([root]) for development.

## Step 2: Prepare historical data to be loaded into the sqlite database.

### General Information:

The Data will be contained inside the 'feeds' folder of the project in Excel files.

### Default Feeds:

In the Default Feeds folder, Excel sheets containing historical data must have three columns. 
Those columns are 'Entity', 'Time' and 'Value'. 
Row 1 contains those three headings (Cell A1 is 'Entity', Cell A2 is 'Time', Cell A3 is 'Value').
All other rows contain data:
* 'Entity' data may (but doesn't have to) pertain to a financial instrument like 'GOOG' or 'EURUSD'.
* 'Time' is the amount of time in seconds since 00:00:00 January 1st, 1900 UTC (By convention).
* 'Value' is usually price when corresponding entity refers to a financial instrument (though could be something else).

### Task:

Make sure the 'Default Feeds' folder contains at least one excel file with some relevant data inside it.

## Step 3: Load historical data into the database.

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
* Insert logic into the assess method:
* * The assess method parameters are the current portfolio and current time.
* * The assess method returns a trade object (time, instrument, units)
* * If the assess method returns None then no trade is executed.
* * In simulations, the assess method is called over time to drive decision making

## Step 5: Run a Simulation on the strategy TradeRule_WeekBuy and observe the results.

First, notice that it implements

# 