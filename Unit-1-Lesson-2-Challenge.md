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

There are five ways that come to min for me to answer this question.  I will do all five since the point of the exercise is to play with SQL. 

## 1. The listings per neighborhood.  We can assume that neighborhoods that are popular and often rented would have many listings.

I expect that Hollywood or Beverly Hills would have the most listings, and that poorer neighborhoods would have less desire for listings and less opportunity for residents to list.

```sql
SELECT 
	count(id) counted,
	neighbourhood
FROM summary_listings
GROUP BY neighbourhood
ORDER BY counted DESC

/*results
"2085"	"Venice"
"1989"	"Hollywood"
"1091"	"Long Beach"
"950"	"Santa Monica"
"923"	"Downtown"
"857"	"West Hollywood"
"772"	"Hollywood Hills"
"738"	"Mid-Wilshire"
"696"	"Silver Lake"
"631"	"Koreatown"
"575"	"Echo Park"
"538"	"Pasadena"
"520"	"Beverly Grove"
"498"	"Sawtelle"
"498"	"Westlake"
"481"	"Hollywood Hills West"
"463"	"Westwood"
"462"	"North Hollywood"
"461"	"Los Feliz"
"435"	"East Hollywood"
"434"	"Sherman Oaks"
"408"	"Mid-City"
"400"	"Mar Vista"
"391"	"Beverly Hills"
"386"	"Fairfax"
"374"	"Studio City"
"356"	"Rowland Heights"
"331"	"Del Rey"
"322"	"Palms"
"321"	"Malibu"
"316"	"Glendale"
"287"	"Redondo Beach"
"268"	"Woodland Hills"
"263"	"Burbank"
"252"	"Culver City"
"251"	"Highland Park"
"221"	"Arcadia"
"214"	"Pico-Robertson"
"211"	"Van Nuys"
"209"	"Pico-Union"
"204"	"Brentwood"
"198"	"Pacific Palisades"
"198"	"Topanga"
"197"	"Westchester"
"184"	"Manhattan Beach"
"183"	"Valley Glen"
"181"	"Altadena"
"171"	"Inglewood"
"168"	"Marina del Rey"
"159"	"Eagle Rock"
"157"	"Alhambra"
"152"	"Torrance"
"147"	"Exposition Park"
"146"	"Encino"
"144"	"Unincorporated Santa Monica Mountains"
"142"	"Valley Village"
"137"	"Beverly Crest"
"135"	"Hermosa Beach"
"126"	"Playa del Rey"
"123"	"Monterey Park"
"121"	"Hancock Park"
"119"	"Larchmont"
"118"	"Mount Washington"
"117"	"Arlington Heights"
"117"	"San Gabriel"
"117"	"West Los Angeles"
"112"	"Tarzana"
"103"	"Atwater Village"
"99"	"University Park"
"96"	"Pomona"
"94"	"Boyle Heights"
"94"	"El Segundo"
"93"	"Glassell Park"
"93"	"Playa Vista"
"93"	"Temple City"
"92"	"Hacienda Heights"
"91"	"San Pedro"
"88"	"Santa Clarita"
"87"	"Reseda"
"86"	"Diamond Bar"
"86"	"Gardena"
"83"	"Montecito Heights"
"82"	"Jefferson Park"
"82"	"Walnut"
"77"	"West Covina"
"76"	"Carthay"
"75"	"Northridge"
"74"	"Harvard Heights"
"74"	"Hawthorne"
"73"	"Toluca Lake"
"72"	"Chinatown"
"70"	"West Hills"
"67"	"South Pasadena"
"66"	"Sun Valley"
"65"	"Baldwin Hills/Crenshaw"
"64"	"Lakewood"
"63"	"Monrovia"
"63"	"View Park-Windsor Hills"
"62"	"West Adams"
"60"	"Hyde Park"
"60"	"Vermont Square"
"58"	"Canoga Park"
"58"	"Lincoln Heights"
"58"	"Whittier"
"57"	"Bel-Air"
"53"	"El Sereno"
"53"	"Winnetka"
"50"	"Calabasas"
"50"	"Rosemead"
"48"	"Carson"
"48"	"Rancho Palos Verdes"
"47"	"Agoura Hills"
"47"	"El Monte"
"46"	"Azusa"
"45"	"Lake Balboa"
"44"	"East San Gabriel"
"43"	"Windsor Square"
"42"	"Adams-Normandie"
"42"	"Century City"
"40"	"Cheviot Hills"
"40"	"Historic South-Central"
"39"	"Industry"
"38"	"Claremont"
"37"	"Rancho Park"
"36"	"Lawndale"
"36"	"Palmdale"
"35"	"Granada Hills"
"34"	"Harbor Gateway"
"33"	"Ladera Heights"
"33"	"Leimert Park"
"32"	"East Los Angeles"
"32"	"La Cañada Flintridge"
"31"	"Pico Rivera"
"30"	"Lancaster"
"29"	"Chatsworth"
"29"	"North Hills"
"28"	"Elysian Valley"
"28"	"Lomita"
"27"	"Cerritos"
"27"	"La Verne"
"27"	"Shadow Hills"
"26"	"Beverlywood"
"26"	"Glendora"
"26"	"Norwalk"
"25"	"East Pasadena"
"24"	"Downey"
"22"	"Tujunga"
"21"	"Lynwood"
"20"	"Cypress Park"
"20"	"Del Aire"
"20"	"La Crescenta-Montrose"
"20"	"La Mirada"
"20"	"West Carson"
"19"	"Bellflower"
"19"	"La Habra Heights"
"19"	"Panorama City"
"18"	"San Dimas"
"18"	"Sylmar"
"17"	"Avalon"
"17"	"Montebello"
"17"	"Signal Hill"
"16"	"Covina"
"16"	"Elysian Park"
"16"	"South Gate"
"16"	"Stevenson Ranch"
"15"	"Duarte"
"15"	"Veterans Administration"
"14"	"Agua Dulce"
"14"	"Pacoima"
"14"	"Porter Ranch"
"13"	"Compton"
"13"	"Gramercy Park"
"13"	"Harbor City"
"13"	"Sierra Madre"
"13"	"Sunland"
"12"	"Castaic Canyons"
"12"	"South San Gabriel"
"11"	"Avocado Heights"
"11"	"San Marino"
"10"	"Baldwin Park"
"10"	"Palos Verdes Estates"
"10"	"South Whittier"
"9"	"North El Monte"
"9"	"Paramount"
"9"	"South El Monte"
"9"	"Westlake Village"
"9"	"Westmont"
"8"	"Green Meadows"
"8"	"Griffith Park"
"8"	"La Puente"
"8"	"Mayflower Village"
"8"	"Sepulveda Basin"
"7"	"Broadway-Manchester"
"7"	"Castaic"
"7"	"Ramona"
"7"	"San Fernando"
"7"	"West Puente Valley"
"7"	"Wilmington"
"6"	"Bradbury"
"6"	"Central-Alameda"
"6"	"Hawaiian Gardens"
"6"	"Manchester Square"
"5"	"Florence"
"5"	"South Park"
"5"	"Sun Village"
"5"	"Unincorporated Santa Susana Mountains"
"5"	"Val Verde"
"5"	"Valinda"
"5"	"Watts"
"4"	"Acton"
"4"	"Alondra Park"
"4"	"Arleta"
"4"	"Chesterfield Square"
"4"	"Huntington Park"
"4"	"Rolling Hills Estates"
"4"	"San Pasqual"
"4"	"Santa Fe Springs"
"4"	"Southeast Antelope Valley"
"4"	"Universal City"
"4"	"Vermont Vista"
"4"	"Vermont-Slauson"
"3"	"Athens"
"3"	"Bell"
"3"	"Charter Oak"
"3"	"East La Mirada"
"3"	"Florence-Firestone"
"3"	"Irwindale"
"3"	"Rancho Dominguez"
"3"	"Tujunga Canyons"
"3"	"Vermont Knolls"
"3"	"Willowbrook"
"2"	"Artesia"
"2"	"Citrus"
"2"	"Commerce"
"2"	"Green Valley"
"2"	"Lake View Terrace"
"2"	"Lennox"
"2"	"Mission Hills"
"2"	"North Whittier"
"2"	"Northeast Antelope Valley"
"2"	"Northwest Palmdale"
"2"	"Rolling Hills"
"1"	"Angeles Crest"
"1"	"Harvard Park"
"1"	"Hasley Canyon"
"1"	"Lake Hughes"
"1"	"Lopez/Kagel Canyons"
"1"	"Northwest Antelope Valley"
"1"	"Quartz Hill"
"1"	"Ridge Route"
"1"	"South San Jose Hills"
"1"	"Vernon"
"1"	"West Compton"
"1"	"West Whittier-Los Nietos"*/
```

I forgot about Venice, Santa Monica and Long Beach.  It makes sense that beach front properties would have move listings.

## 2. We can look at the number of reservations per listing per neighborhood

I choose to look at this because I have dates for this.  What I want to do is group the reservations of properties that are no available (false), and match them with the neighborhoods they are in.  In the process, I need to match the availability of a listing_id with the detailed_review listing_id and then match the corresponding detailed_review id with a detailed_listing id and its corresponding neighborhood.

```sql
WITH 
	reviews_of_listings
AS (
SELECT 
	calendar.listing_id temp_id,
	calendar.available available,
	detailed_reviews.listing_id listing_id,
	detailed_reviews.id id,
	COUNT(calendar.available) counter
FROM 
	calendar
JOIN
	detailed_reviews
ON 
	 (detailed_reviews.listing_id = calendar.listing_id) AND (calendar.available LIKE 'f')
GROUP BY detailed_reviews.id
)

SELECT 
	reviews_of_listings.id,
	detailed_listings.id,
	detailed_listings.neighbourhood,
	SUM(reviews_of_listings.counter) neighbourhood_count
FROM
	reviews_of_listings
JOIN 
	detailed_listings
ON
	detailed_listings.id = reviews_of_listings.id
GROUP BY
	detailed_listings.neighbourhood
ORDER BY neighbourhood_count DESC

/*results:
""	"1585"
"Mid-Wilshire"	"802"
"West Hollywood"	"512"
"Santa Monica"	"485"
"Los Feliz"	"435"
"Brentwood"	"365"
"Silver Lake"	"352"
"Long Beach"	"342"
"Hollywood Hills"	"311"
"Venice"	"311"
"Carson"	"277"
"Elysian Valley"	"239"
"Hollywood"	"234"
"San Gabriel"	"194"
"Pasadena"	"186"
"East Hollywood"	"148"
"Downtown"	"120"
"Laurel Canyon"	"101"
"Culver City"	"96"
"Lincoln Heights"	"94"
"Altadena"	"90"
"Echo Park"	"90"
"Westside"	"87"
"Sherman Oaks"	"68"
"El Sereno"	"67"
"Studio City"	"50"
"Westwood"	"48"
"Cahuenga Pass"	"41"
"Northridge"	"38"
"West Adams"	"33"
"Highland Park"	"21"
"South LA"	"20"
"Van Nuys"	"16"
"Mar Vista"	"5"
"Westlake"	"2"*/

Surprisingly, perhaps Mid-Wilshire had the most reviews.  Mid-Wilshire however is a pretty active area close to Hollywood, Santa Monica and Downtown.  Next up is unsurprisingly, West Hollywood, and of course all these expensive, hip areas follow.

## 3. We can look at the reviews per neighborhood. 

This is complicated.  Since not all listings have reviews, I would ignore those as irrelevant since I can consider it not popular. We aren't looking at the % of reviewed property.  We could look at:

# 3.1. What percentage of listings have reviews per neighborhood.

Since we are not using Python in this exercise, I don't think I need to chart anything to weigh the listings.  For this question popular is synonymous with "active".  

# 3.2. But not all reviews are equal. 

We could average the reviews that do exist (mean) or we can find the meridian.  Since this exercise is only to use SQL, I think that finding the mean of the reviews that do exist is probably good enough. 

## 4. The last way is the most complicated.  We could find the average price of the property that is rented out weighted by the number of rentals for that property.

For example if a neighborhood has 3 properties, with one property not rented out, one property rented once at $120 and one property rented twice at $150, the average would be ($100 + $150 + $150) / 3 = $140.  I would throw out the property that is not rented out since we are not asking for the quality of the neighborhood only the most popular.  The most "popular" neighborhood would have the highest average price since in the economic sense, people "vote" with their dollars.  This last way might be the least relevant to answer this question but I will try to do it.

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