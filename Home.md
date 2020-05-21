Welcome to the Wiki and the main source of documentation for **Bar Beer Drinker** ! 

## Wiki Contents
* [Home](/yeongeunkwon/Database-Bar-Beer-Drinker/wiki): About Bar Beer Drinker: Introduction and database documentation
* [Bar Beer Drinker Website](/yeongeunkwon/Database-Bar-Beer-Drinker/wiki/Bar-Beer-Drinker-Website): Using the front-end 
* [SQL queries](/yeongeunkwon/Database-Bar-Beer-Drinker/wiki/SQL-queries): List of SQL queries used for Bar Beer Drinker

## About Bar Beer Drinker
### Introduction
**Bar Beer Drinker** is about a number of fictional bars, beers, and customers ("drinkers") who order the beers and/or food from the bars, and all transactions ("bills") made by any drinkers that occurred at any of the bars between 6 Oct 2018 and 20 Nov 2018. The information is stored on a relational database. The [front-end](https://warm-temple-15359.herokuapp.com/static/index.html) shows several patterns of customer spending, derived from the transaction data, that may be analyzed to provide the bars with helpful business strategies to increase profit. 

### Built With
- Visual Studio Code
- HTML, JavaScript, Python, AngularJS, NodeJS
- Python packages (pip, easy_install, waitress, wheel, flask, etc.), Python Virtual Environment (venv)
- SQL, MySQL - for database management
- Amazon AWS, Heroku - to deploy the front end to the cloud 

### The Database

The database follows the relational database management system. It contains fictional information about 364 bars, 457 beers, 582 drinkers, 100 foods, and 9462 transactions. 

The SQL tables store many information about the bars, beers, and drinkers, including: 
- For each bill: name of its purchaser (the drinker), bar that issued the bill, purchased beer and/or food, time the bill was issued, transaction ID unique to the bar, and the total amount paid (which equals sum of the prices of items on the bill, plus 7% tax, plus tip) 
- For each bar: its address, city, state, unique license number, opening hours (which vary from bar to bar), menu items (which contains of mostly beverages and a few food items), and their prices 
- Each drinker's name, state of residence, phone number, and bars frequented by the drinker (which may be multiple bars or none) 
- The manufacturer for each beer

Information on the database were made to appear as realistic as possible. The bars, beers and drinkers have realistic names that were sourced from the Web. Details of the bills were diversified so that some bars open and close at later times in the day and have peak hours and more diverse menu offerings, some drinkers spent more than other drinkers, and some bills expensive and some other bills cheap. 
Information on the database meets the following realistic constraints: 
- Transactions/bills are only issued when the given bar is open
- Drinkers only frequent bars in their own state
- For every two beers b1 and b2, different bars may charge differently for b1 and b2 but b1 should either be less expensive than b2 in ALL bars or more expensive than b2 in ALL bars. It is not the case where in one bar Corona is more expensive than Bud and in another Bud is more expensive than Corona. But Corona may be more expensive than Bud in one bar, and have the same price as Bud in another. 