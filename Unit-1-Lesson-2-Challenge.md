I pick Los Angeles as the city of choice since I am interested in AirBnB listings in LA.

# 1. What is the most expensive listing?
```sql
SELECT 
	Max(price) p,
	*
FROM summary_listings

--"9999"	"17212648"	"Is a place"	"115866502"	"Ziggysyrinx"	""	"Long Beach"	"33.78061648723706"	"-118.17139434182401"	"Shared room"	"9999"	"1"	"0"	""	""	"1"	"365"
```

To answer the first question, this entry looks like a fake.  There are no reviews.  So I look for the second max(price) listing.  I notice that there is more than one max price listing.  This actually yields quite a few results.

```sql
with
	test
AS (
SELECT 
	Max(price) p
FROM summary_listings
WHERE price NOT IN (SELECT MAX(price) FROM summary_listings)
)

SELECT 
	p,
	summary_listings.*
FROM test

join
	summary_listings
ON test.p = summary_listings.price

/*"999"	"18464161"	"2 Acre Resort Meditative Sanctuary"	"124618273"	"Jeff"	""	"Bel-Air"	"34.08356199090089"	"-118.45521364740087"	"Entire home/apt"	"999"	"1"	"0"	""	""	"1"	"365"
"999"	"12611182"	"OffLoft: BIG Creative Office Space in Vintage DTLA"	"18173298"	"James"	""	"Downtown"	"34.0470174022986"	"-118.24649425078626"	"Entire home/apt"	"999"	"1"	"5"	"2016-07-10"	"0.40"	"1"	"365"
"999"	"17848981"	"LUXURY 5 BDRM HOUSE WITH AMAZING VIEWS & POOL!"	"25804016"	"Ashley"	""	"Encino"	"34.141018870852506"	"-118.49336030536838"	"Entire home/apt"	"999"	"2"	"5"	"2017-04-21"	"3.75"	"11"	"344"
"999"	"4855562"	"Nice B n B in LA"	"3820864"	"Sunny"	""	"Hollywood Hills"	"34.14098823254694"	"-118.34090831091511"	"Private room"	"999"	"30"	"0"	""	""	"1"	"5"
"999"	"9229486"	"Hollywood Hills Modern, Pool, Views"	"9872749"	"TriCanyon"	""	"Hollywood Hills West"	"34.10771654034106"	"-118.36757957313115"	"Entire home/apt"	"999"	"3"	"1"	"2016-02-03"	"0.07"	"9"	"365"
"999"	"12229948"	"Hollywood Hills Modern Pool + Views"	"9872749"	"TriCanyon"	""	"Hollywood Hills West"	"34.12602166310825"	"-118.37053375244784"	"Entire home/apt"	"999"	"3"	"5"	"2016-06-19"	"0.42"	"9"	"365"
"999"	"15705947"	"Hollywood Hills Zen Retreat with Pool"	"3127239"	"Kiran"	""	"Hollywood Hills West"	"34.11838230712925"	"-118.3829474064007"	"Entire home/apt"	"999"	"1"	"0"	""	""	"10"	"358"
"999"	"13724958"	"Celebrity Hideaway in The Hills"	"3279702"	"Nick"	""	"Hollywood Hills West"	"34.09904030238447"	"-118.36867705821366"	"Entire home/apt"	"999"	"7"	"3"	"2017-03-06"	"0.36"	"1"	"350"
"999"	"16149325"	"Hollywood Hills with Views and pool!"	"59154"	"Lana"	""	"Hollywood Hills West"	"34.119656010935934"	"-118.38844732134557"	"Entire home/apt"	"999"	"5"	"0"	""	""	"1"	"90"
"999"	"4720083"	"Hollywood Hills Villa - Pool, Views"	"9872749"	"TriCanyon"	""	"Hollywood Hills West"	"34.10918500282317"	"-118.36687858447313"	"Entire home/apt"	"999"	"3"	"13"	"2016-11-04"	"0.52"	"9"	"365"
"999"	"14589262"	"Malibu Luxury Heated Pool & Spa May, June, July 4"	"17309774"	"John & Jenn"	""	"Malibu"	"34.01990053215786"	"-118.82557177314072"	"Entire home/apt"	"999"	"5"	"7"	"2017-03-29"	"1.26"	"1"	"305"
"999"	"13770559"	"Hip Spanish Estate -Newly Renovated"	"8441797"	"Michael"	""	"Mid-City"	"34.03753631808328"	"-118.33718890345534"	"Entire home/apt"	"999"	"1"	"1"	"2016-10-24"	"0.16"	"2"	"88"
"999"	"15870268"	"Spectacular Cape Cod Entertainment Home!"	"102880240"	"N.C."	""	"Sherman Oaks"	"34.157452675253545"	"-118.46237757605711"	"Entire home/apt"	"999"	"1"	"4"	"2017-04-02"	"0.98"	"3"	"49"
"999"	"14613926"	"Luxury 5 Bed Malibu Dream House Ranch with Pool!"	"27990872"	"Ashley"	""	"Unincorporated Santa Monica Mountains"	"34.07782316802594"	"-118.87669033587338"	"Entire home/apt"	"999"	"2"	"15"	"2017-04-27"	"1.81"	"2"	"118"
"999"	"12021655"	"Film Shoot PERFECTION!LUXURY + POOL"	"12583311"	"Ms."	""	"Westchester"	"33.96962029928754"	"-118.4123740336925"	"Entire home/apt"	"999"	"1"	"0"	""	""	"2"	"365"*/
```

From this, it looks as though $999 a night is the maximum price (although I don't see how $9999 was possible).  All these listings look as though it exploits the image of Los Angeles associated with celebrities and movies.  Perhaps unsurprisingly these properties don't look like they get too many visitors.  There's a few that have no reviews at all.  When I look at the detailed listing for the same thing, I see that the $9999 listing doesn't exist there.  I also see, interestingly, that one listing for $999 is in Skid Row which is an area in Downtown that has large numbers of homeless.  I wonder why anyone would rent it.  When I went to the URL that listing no longer exists.

I checked a few of the other listings.  One of them, has the price at $1299 now.  So this data is no longer the latest.

# 2. What is the most popular neighborhood?

There are four ways that come to min for me to answer this question.  We can look at:
1. The listings per neighborhood.  We can assume that neighborhoods that are popular and often rented would have many listings.
2. We can look at the number of calendar reservations per listing per neighborhood
3. We can look at the reviews per neighborhood.  This way is complicated.  Since not all listings have reviews, I would ignore them as irrelevant. We could look at:
3.1. What percentage of listings have reviews per neighborhood.  Since we are not using Python in this exercise, I don't think I need to chart anything to weigh the listings.  For this question popular is synonymous with "active".  
3.2. But not all reviews are equal.  We could average the reviews that do exist (mean) or we can find the meridian.  Since this exercise is only to use SQL, I think that finding the mean of the reviews that do exist is probably good enough. 
4. The last way is the most complicated.  We could find the average price of the property that is rented out weighted by the number of rentals for that property.  For example if a neighborhood has 3 properties, with one property not rented out, one property rented once at $120 and one property rented twice at $150, the average would be ($100 + $150 + $150) / 3 = $140.  I would throw out the property that is not rented out since we are not asking for the quality of the neighborhood only the most popular.  The most "popular" neighborhood would have the highest average price since in the economic sense, people "vote" with their dollars.  This last way might be the least relevant to answer this question but I will try to do it.

So I'll do all 5 approaches (item 3 has 2 approaches) because this is an exercise in playing with SQL.

# 3.  What is the cheapest or busiest time of year to go to your city?

This has two questions.  I need to look at the price of rentals per calendar period and I will look at the most rentals per calendar period.  In both instances because I am not charting in Python I will separate out the time by month so it is easier to compare.

## 3.1 Busiest Time of Year (per Month)

The first thing I did was check the dates by selecting Min and Max for calendar.  As it turns out, the Min and Max are a year apart at 05-02-2017 and 05-02-2018.  I expect Dec and Jan to be the busiest time if people aren't using those rentals for their own guests, and if they are in town to service those rentals.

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

I ran into a few problems here.  The average keeps being 0 even when I exclude price as 0 and price as null.