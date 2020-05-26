In this page, you can find the **database schema** and the **entity-relationship diagram** of Bar Beer Drinker. 

## Contents
1. [Database Schema](#database-schema)
1. [Entity-Relationship Diagram](#diagram)

<a name="database-schema"/>

## Database Schema 
Primary key(s) are underlined. 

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

<a name="diagram"/>

## Entity-Relationship Diagram 

![diagram2](https://user-images.githubusercontent.com/46125838/82932752-4059e780-9fcc-11ea-852a-35a81a38a1ba.png)