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