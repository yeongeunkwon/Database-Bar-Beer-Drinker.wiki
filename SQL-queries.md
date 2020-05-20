This page lists the **SQL queries** used in Bar Beer Drinker. 

### Contents
1. [Database Schema](#database-schema)
1. [Verifying Constraints on the Database](#verifying-constraints)
1. [The Front-End](#front-end)

<a name="database-schema"/>

### Database Schema 
The queries were written in reference to the database schema below. The primary key(s) are underlined. 

beer (<u>name</u>, manf) <br>
bar (<u>name</u>, addr, city, state, license, openingTime, closingTime) <br>
drinker (<u>name</u>, state, phone) <br>
food (<u>name</u>) <br>
frequents (<u>drinker</u>, <u>bar</u>) <br>
generates (<u>transactionID</u>, <u>bar</u>, <u>drinker</u>) <br>
item (<u>name</u>) <br>
likes (<u>drinker</u>, <u>beer</u>) <br>
orders (<u>transactionID</u>, <u>bar</u>, <u>item</u>) <br>
sellsResult (<u>bar</u>, <u>item</u>, price) <br>
transactions (<u>bar</u>, <u>transactionID</u>, date, time, bill, tax, tip, totalPrice) <br>

<a name="verifying-constraints"/>

### Verifying Constraints on the Database
The following queries were used to verify that the database met the following constraints of realism. If the given constraint is true, the query should return no tuples. 

- **Constraint:** Transactions/bills are only issued when the given bar is open 

  select * <br>
  from transactions t1, bar b1 <br>
where t1.bar = b1.name <br>
and not (DATE_SUB(b1.openingTime, INTERVAL 4 HOUR) < <br>
	TIME(CURDATE() + INTERVAL TIME_TO_SEC(t1.time) SECOND - INTERVAL 4 HOUR) <br>
and TIME(CURDATE() + INTERVAL TIME_TO_SEC(b1.closingTime) SECOND - INTERVAL 4 HOUR) > <br>
	TIME(CURDATE() + INTERVAL TIME_TO_SEC(t1.time) SECOND - INTERVAL 4 HOUR)); <br>

- **Constraint:** Drinkers only frequent bars in their own state

  select f1.drinker, f1.bar <br>
from frequents f1, drinker d1, bar <br>
where d1.name = f1.drinker <br>
and bar.name = f1.bar <br>
and bar.state <> d1.state; <br>

- **Constraint:** For every two beers, b1 and b2, different bars may charge differently for b1 and b2. 
  But, b1 should either be less expensive than b2 in ALL bars or more expensive than b2 in ALL bars. 
  It is not the case where in one bar Corona is more expensive than Bud and in another Bud is more expensive than Corona. 
  But Corona may be more expensive than Bud in one bar, and have the same price as Bud in another. 

  SELECT distinct s2.bar, s2.item, s2.price <br>
from sells s1, sells s2 <br>
where s1.item in (select name from beer) <br>
and s2.item in (select name from beer) <br>
and s1.item <> s2.item <br>
and s1.price > s2.price <br>
and exists (select s3.item from sells s3 <br>
where s3.item = s2.item <br>
and s1.price < s3.price) <br>

<a name="front-end"/>

### The Front End
The following queries display graphs and tables of information on the web pages for each bar, beer, and drinker selected on the front-end.

**Drinker Page**

- Given a drinker, shows all his/her transactions ordered by time and grouped by different bars <br>

  SELECT t.bar AS bar, t.transactionID AS transactionID, convert(t.date, char) AS date, <br>
convert(t.time, char) AS time, t.bill AS bill, t.tax AS tax, t.tip AS tip, t.totalPrice AS totalPrice <br>
FROM transactions t, generates g <br>
WHERE g.drinker = '_the_drinker_name_' <br>
AND t.transactionID = g.transactionID <br>
AND t.bar = g.bar <br>
ORDER BY t.bar, t.date, hour(t.time) 

- Bar graphs of beers a given drinker orders the most

  SELECT o.item AS Beer, count(*) AS Count <br>
FROM generates g, orders o <br>
WHERE g.drinker = '_the_drinker_name_' <br>
AND o.item IN (SELECT name FROM beer) <br>
AND g.transactionID = o.transactionID <br>
AND g.bar = o.bar <br>
GROUP BY o.item <br>
ORDER BY Count DESC <br>
LIMIT 0, 5 

- Bar graph of a given drinker's spending in different bars

  SELECT t.bar AS Bar, sum(totalPrice) AS Spending <br>
FROM generates g, transactions t0 <br>
WHERE g.drinker = '_the_drinker_name_' <br>
AND g.transactionID = t.transactionID <br>
AND g.bar = t.bar <br>
GROUP BY t.bar 

- Bar graph of a given drinker's spending in different bars, on different dates

  SELECT t.date AS Date, t.bar AS Bar, sum(totalPrice) AS Spending <br>
FROM generates g, transactions t <br>
WHERE g.drinker = '_the_drinker_name_' <br>
AND g.transactionID = t.transactionID <br>
AND g.bar = t.bar <br>
GROUP BY t.date, t.bar <br>
LIMIT 0, 10 

**Bar Page**

- Top drinkers who are largest spenders of a given bar 

  select g.drinker, sum(t.totalPrice) <br>
from generates g, transactions t <br>
where t.bar = '_the_bar_name_' <br>
and t.bar = g.bar <br>
and t.transactionID = g.transactionID <br>
group by g.drinker <br>
order by sum(t.totalPrice) desc <br>
LIMIT 0, 10

- Best selling beers at a given bar 

  SELECT o.item AS beer, count(*) AS count <br>
FROM orders o <br>
WHERE o.bar = '_the_bar_name_' <br>
AND o.item IN (SELECT name FROM beer) <br>
GROUP BY o.item <br>
ORDER BY count DESC <br>
LIMIT 0, 10

- Manufacturers who sell the most beers at a given bar 

  SELECT b.manf AS Manufacturer, count(*) AS Count <br>
FROM orders o, beer b <br>
WHERE o.bar = '_the_bar_name_' <br>
AND o.item IN (SELECT name FROM beer) <br>
AND o.item = b.name <br>
GROUP BY b.manf <br>
ORDER BY Count DESC <br>
LIMIT 0, 10 

- Busiest periods of the day at a given bar 

  SELECT hour(t.time) AS Hour, count(*) AS Count <br>
FROM transactions t <br>
WHERE t.bar = '_the_bar_name_' <br>
GROUP BY hour(t.time) <br>
ORDER BY Count desc <br>
LIMIT 0, 10 

**Beer Page**

- Bars where a given beer sells the most

  SELECT bar, count(*) AS count <br>
FROM orders <br>
WHERE item = '_the_beer_name_' <br>
GROUP BY bar <br>
ORDER By Count DESC <br>
LIMIT 0, 10

- Drinkers who are the biggest consumers of a given beer 

  SELECT g.drinker, count(*) AS Count <br>
FROM orders o, generates g <br>
WHERE o.item = '_the_beer_name_' <br>
AND o.transactionID = g.transactionID <br>
AND o.bar = g.bar <br>
GROUP BY g.drinker <br>
ORDER BY Count DESC <br>
LIMIT 0, 10

- Hour distribution of when a given beer sells the most

  SELECT hour(t.time) AS Hour, count(*) AS Count <br>
FROM orders o, transactions t <br>
WHERE o.item = '_the_beer_name_' <br>
AND o.transactionID = t.transactionID <br>
AND o.bar = t.bar <br>
GROUP BY Hour <br>
ORDER BY Count DESC <br>
LIMIT 0, 10