I pick Los Angeles as the city of choice since I am interested in AirBnB listings in LA.

# 1. What is the most expensive listing?
```sql
SELECT 
	Max(price) p,
	*
FROM summary_listings

--"10000.0"	"9575442"	"Bel Air Paradise"	"34748161"	"Kim And Rani"	""	"Bel-Air"	"34.0949288289476"	"-118.453893309753"	"Entire home/apt"	"10000.0"	"1"	"0"	""	""	"6"	"364"
```

This listing is for 10,000 in Beverly Hills.  Interesting.

# 2. What is the most popular neighborhood?

One way is to look at each neighbourhood by bookings by month.

```sql
WITH
	count_bookings_listing
AS (
SELECT
	COUNT(listing_id) number_list_month,
	listing_id,
	strftime('%m', date) month
FROM 
	calendar
WHERE 
	available LIKE 'f'
GROUP BY listing_id, strftime('%m', date)
)

SELECT 
	MAX(total_booked_days_neighbourhood_month) max_days_booked_per_month,
	month,
	neighbourhood
FROM 
(
SELECT 
	sum(b.number_list_month) total_booked_days_neighbourhood_month,
	b.month,
	a.neighbourhood
FROM 
	summary_listings a
JOIN
	count_bookings_listing b
ON
	b.listing_id = a.id
WHERE a.neighbourhood NOT IN ('Venice', 'Hollywood')
GROUP BY a.neighbourhood, b.month
ORDER BY b.month ASC, total_booked_days_neighbourhood_month DESC
) 
GROUP BY month
ORDER BY max_days_booked_per_month

/*"12596"	"09"	"Long Beach"
"13149"	"10"	"Long Beach"
"13565"	"07"	"Santa Monica"
"14324"	"06"	"Santa Monica"
"14938"	"08"	"Long Beach"
"15275"	"02"	"Downtown"
"16400"	"04"	"Downtown"
"16615"	"11"	"Downtown"
"16939"	"01"	"Downtown"
"16972"	"03"	"Downtown"
"17003"	"12"	"Downtown"
"17838"	"05"	"Long Beach"*/
```

I took out Venice and Hollywood since those were the top two areas that received the most booked days.


# 3.  What is the cheapest or busiest time of year to go to your city?

This has two questions.  I need to look at the price of rentals per calendar period and I will look at the most rentals per calendar period.  In both instances because I am not charting in Python I will separate out the time by month so it is easier to compare.  

## 3.1 Busiest Time of Year (per Month)

I expect Dec and Jan to be the busiest time if people aren't using those rentals for their own guests, and if they are in town to service those rentals.

```sql
SELECT 
	COUNT(listing_id) counter,
	strftime('%m', date) mon
FROM 
	calendar
GROUP BY mon
ORDER BY counter DESC

/*results
"968936"	"01"
"968936"	"03"
"968936"	"05"
"968936"	"07"
"968936"	"08"
"968936"	"10"
"968936"	"12"
"937680"	"04"
"937680"	"06"
"937680"	"09"
"937680"	"11"
"875168"	"02"
```

It's very weird that 01, 03, 05, 07, 08, 10 and 12 were tied for first.  04, 06, 09 and 11 were also tied.  These results make me think something is wrong with the data, such as the AirBnB dump had a limit on the number of records they were willing to let go... but given that there were two ties, I have no idea what is going on.  

When I summed the values up, they equal the number of rows in calendar.  So that's really weird... it doesn't seem like I did anything wrong.  So it seems like this test is not good.  I have no way of verifying if the data is good or getting another set so I'm just going to move on.

## 3.2 Price of Rentals (per Month)

Since that last test counted the number of rentals per month, I would imagine the price fluctuates per month.  So I can take the average per month, and compare that.  Even though the numbers vary per month, I would assume that even if the number of records per month was limited due to AirBnB's data dump, that the records would probably still be a random sample.  Since the number of records are so large, I think it would be a good sample if the records are truly random.

```sql
SELECT 
	AVG(CASE WHEN price <> 0 THEN price ELSE NULL END) av,
	strftime('%m', date) mon
FROM 
	calendar
WHERE (price IS NOT NULL) AND (price != 0)
GROUP BY mon
ORDER BY av DESC
```

I ran into a few problems here.  The average keeps being 0 even when I exclude price as 0 and price as null.  I realized that SQLite imported everything as text.  So I deleted the table, re-created it with price as an integer and then re-imported the data.  The data was littered with $ and commas, so I removed those with an update and replace statement.  I then ran the code above and got the following:

```sql
/*results
"215.485067436327"	"05"
"214.675723664578"	"06"
"214.40627857176"	"12"
"213.576359439485"	"08"
"212.741122467741"	"11"
"210.418838776465"	"01"
"209.748419927456"	"03"
"209.690516989175"	"02"
"208.927299256472"	"07"
"208.199488093363"	"04"
"207.747196552298"	"09"
"205.620741958758"	"10"
*/
```

This is surprising since 05 and 06 are before summer when school is still in session.  I suppose it's possible that there are less listings then because people want to use their property (due to school) so the average goes up.  Having Dec, Aug and Nov as the next months makes sense to me.

I decide to run it another way to see the total count.

```sql
WITH
	pre_price
AS (
SELECT 
	SUM(price) sum_price,
	COUNT(price) count_price,
	strftime('%m', date) mon
FROM 
	calendar
GROUP BY mon)

SELECT
	mon,
	(sum_price / count_price) av,
	sum_price,
	count_price
FROM 
	pre_price
ORDER BY av DESC

/*results
mon      av      sum_price       count_price
"05"	"215"	"98625576"	"457691"
"06"	"214"	"115100536"	"536160"
"12"	"214"	"106230378"	"495463"
"08"	"213"	"116490313"	"545427"
"11"	"212"	"101823007"	"478624"
"01"	"210"	"105696539"	"502315"
"02"	"209"	"95328035"	"454613"
"03"	"209"	"105765431"	"504249"
"04"	"208"	"101759790"	"488761"
"07"	"208"	"125576380"	"601053"
"09"	"207"	"118585216"	"570815"
"10"	"205"	"122547906"	"595990"*/
```
This confirms that in May there is less reviewed properties but June has more (maybe people getting a jump on the summer).  Surprisingly Dec has less reviews, but that number is higher in Aug.  Oct has the most reviews, and that's also surprising... although it may not be if people are using Oct to travel for work.  I have no idea why people are renting.  This data needs additional information to be made sense of.