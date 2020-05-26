Welcome to this Wiki, the main source of documentation for **Bar Beer Drinker**. 

## Wiki Table of Contents
* [Home](/yeongeunkwon/Database-Bar-Beer-Drinker/wiki) | Introduction and Information stored on the Database 
* [Bar Beer Drinker Website](/yeongeunkwon/Database-Bar-Beer-Drinker/wiki/Bar-Beer-Drinker-Website) | Video tutorial of the Front-End 
* [Entity-Relationship Diagram](/yeongeunkwon/Database-Bar-Beer-Drinker/wiki/Entity-Relationship-Diagram) | Database Schema and Entity-Relationship Diagram 
* [SQL queries](/yeongeunkwon/Database-Bar-Beer-Drinker/wiki/SQL-queries) | SQL queries used for Bar Beer Drinker

## Information on Database

The database stores details about 364 bars, 457 beers, 582 drinkers, 100 foods, and 9462 bills, including 
- For each **bill**: 
  - name of the purchaser (drinker), 
  - bar that issued the bill, 
  - the purchased beer and/or food, 
  - time and date the bill was issued, 
  - transaction ID unique to the bar, and 
  - the total amount paid, which equals sum of the prices of items on the bill, plus 7% tax, plus tip
- For each **bar**: 
  - the address, city and state, 
  - a license number unique from all other bars, 
  - the opening hours (which may vary from bar to bar), 
  - the menu - beers and food items sold, and their prices 
- For each **drinker**: 
  - name, 
  - state of residence, 
  - phone number, and 
  - bars s/he frequents (which may be multiple bars or none) 
- For any **beer** and **food**: 
  - name 
  - for each beer, its manufacturer 
  - their prices may vary between bars 

## Realistic Data 
Information on the database were made to appear as realistic as possible. The bars, beers and drinkers have realistic names that were sourced from the Web. Other details were generated with a program written in C++. The bills were diversified so that some bars open and close at later times in the day and have peak hours and more diverse menu offerings, some drinkers spent more than other drinkers, and some bills expensive and some other bills cheap. 
Information on the database meets the following realistic constraints: 
- Transactions/bills are only issued when the given bar is open
- Drinkers only frequent bars in their own state
- For every two beers b1 and b2, different bars may charge differently for b1 and b2 but b1 should either be less expensive than b2 in ALL bars or more expensive than b2 in ALL bars. It is not the case where in one bar Corona is more expensive than Bud and in another Bud is more expensive than Corona. But Corona may be more expensive than Bud in one bar, and have the same price as Bud in another. 