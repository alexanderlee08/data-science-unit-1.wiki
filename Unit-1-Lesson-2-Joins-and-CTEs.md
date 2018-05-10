1.
```sql
SELECT 
	Events,
	date
FROM weather 
JOIN trips
ON (weather.date between (substr(trips.start_date, 0, 11)) and
	(substr(trips.end_date, 0, 11)) 
	AND weather.Events = 'Rain')
ORDER BY trips.duration DESC
Limit 3

--results
"Rain"	"2016-04-22"
"Rain"	"2016-04-22"
"Rain"	"2016-04-22"
```

2.
```sql
WITH
	s
AS (
	SELECT
		AVG(docks_available) d,
		AVG(bikes_available) b,
		station_id
	from
		status
	GROUP BY 
		station_id
)

SELECT 
	(s.d / (s.b + s.d)) e,
	s.station_id,
	stations.name
FROM 
	s

left join
	stations
ON
	s.station_id = stations.station_id
ORDER BY e ASC

--San Francisco Caltrain 2 (330 Townsend)
```

3.
```sql
WITH 
	s
AS (
	SELECT 
		COUNT(*) c,
		start_station
	FROM trips
	GROUP BY start_station
	ORDER BY start_station
)

SELECT
	s.c,
	s.start_station,
	stations.dockcount
from
	s

JOIN
	stations
ON 
	stations.name = s.start_station
ORDER BY stations.dockcount

/*results
"1447"	"Santa Clara at Almaden"	"11"
"490"	"University and Emerson"	"11"
"788"	"Cowper at University"	"11"
"1014"	"Castro Street and El Camino Real"	"11"
"543"	"San Jose Civic Center"	"15"
"1215"	"San Pedro Square"	"15"
"833"	"Paseo de San Antonio"	"15"
"540"	"San Salvador at 1st"	"15"
"945"	"Japantown"	"15"
"518"	"San Jose City Hall"	"15"
"694"	"St James Park"	"15"
"481"	"SJSU - San Salvador at 9th"	"15"
"420"	"Santa Clara County Civic Center"	"15"
"879"	"Ryland Park"	"15"
"4357"	"Clay at Battery"	"15"
"5240"	"Davis at Jackson"	"15"
"4969"	"Commercial at Montgomery"	"15"
"4710"	"Embarcadero at Vallejo"	"15"
"7714"	"Embarcadero at Bryant"	"15"
"5436"	"5th at Howard"	"15"
"13424"	"Embarcadero at Sansome"	"15"
"7722"	"2nd at South Park"	"15"
"11170"	"Townsend at 7th"	"15"
"5695"	"Broadway St at Battery St"	"15"
"392"	"California Ave Caltrain Station"	"15"
"276"	"Park at Olive"	"15"
"1291"	"Mountain View City Hall"	"15"
"66"	"Middlefield Light Rail Station"	"15"
"559"	"San Antonio Shopping Center"	"15"
"343"	"Charleston Park/ North Bayshore Area"	"15"
"789"	"Adobe on Almaden"	"19"
"630"	"MLK Library"	"19"
"363"	"SJSU 4th at San Carlos"	"19"
"547"	"Arena Green / SAP Center"	"19"
"5113"	"Spear at Folsom"	"19"
"7820"	"Embarcadero at Folsom"	"19"
"6826"	"Powell Street BART"	"19"
"7373"	"Beale at Market"	"19"
"2195"	"San Francisco City Hall"	"19"
"7464"	"2nd at Folsom"	"19"
"7583"	"Howard at 2nd"	"19"
"5398"	"South Van Ness at Market"	"19"
"3460"	"Yerba Buena Center of the Arts (3rd @ Howard)"	"19"
"23591"	"San Francisco Caltrain (Townsend at 4th)"	"19"
"4488"	"Powell at Post (Union Square)"	"19"
"6735"	"Grant Avenue at Columbus Avenue"	"19"
"5613"	"Mechanics Plaza (Market at Battery)"	"19"
"7337"	"Market at 4th"	"19"
"16128"	"Harry Bridges Plaza (Ferry Building)"	"23"
"13111"	"Temporary Transbay Terminal (Howard at Beale)"	"23"
"3309"	"Golden Gate at Polk"	"23"
"22358"	"San Francisco Caltrain 2 (330 Townsend)"	"23"
"5043"	"Civic Center BART (7th at Market)"	"23"
"13693"	"Steuart at Market"	"23"
"1170"	"Palo Alto Caltrain Station"	"23"
"2515"	"Mountain View Caltrain Station"	"23"
"611"	"San Antonio Caltrain Station"	"23"
"4035"	"San Jose Diridon Caltrain Station"	"27"
"14099"	"2nd at Townsend"	"27"
"9937"	"Market at 10th"	"27"
"10970"	"Market at Sansome"	"27"
"173"	"5th St at Folsom St"	"31"
"69"	"Cyril Magnin St at Ellis St"	"35" */
```

4. 
```sql
WITH
	long
AS (
	SELECT
		MAX(duration) d,
		substr(start_date, 0, 11) s
	FROM trips
	GROUP BY s
)

SELECT
	long.d,
	long.s
FROM long

join
	weather
WHERE 
	(long.s LIKE weather.date)
	and
	(weather.Events LIKE 'Rain')
GROUP BY weather.date
ORDER BY long.s ASC
		
/*results
"25917"	"2015-09-02"
"21695"	"2015-09-13"
"50241"	"2015-09-16"
"25667"	"2015-09-30"
"51081"	"2015-10-01"
"27467"	"2015-10-15"
"19073"	"2015-10-16"
"41555"	"2015-10-19"
"11107"	"2015-10-27"
"43899"	"2015-11-01"
"12246"	"2015-11-02"
"7874"	"2015-11-08"
"12838"	"2015-11-09"
"61234"	"2015-11-10"
"37799"	"2015-11-12"
"84349"	"2015-11-15"
"22478"	"2015-11-24"
"3617"	"2015-11-25"
"58759"	"2015-11-30"
"16722"	"2015-12-03"
"39450"	"2015-12-06"
"8540"	"2015-12-10"
"19186"	"2015-12-11"
"57019"	"2015-12-13"
"27880"	"2015-12-18"
"33629"	"2015-12-19"
"13739"	"2015-12-20"
"18927"	"2015-12-21"
"3999"	"2015-12-22"
"8472"	"2015-12-24"
"30361"	"2015-12-27"
"7034"	"2015-12-28"
"12416"	"2015-12-30"
"61900"	"2016-01-03"
"25318"	"2016-01-04"
"5452"	"2016-01-05"
"6401"	"2016-01-06"
"28640"	"2016-01-07"
"25855"	"2016-01-08"
"11347"	"2016-01-09"
"14749"	"2016-01-10"
"26442"	"2016-01-11"
"7866"	"2016-01-13"
"76700"	"2016-01-14"
"11580"	"2016-01-15"
"14961"	"2016-01-16"
"15935"	"2016-01-17"
"38626"	"2016-01-18"
"64444"	"2016-01-19"
"62168"	"2016-01-22"
"25977"	"2016-01-23"
"44070"	"2016-01-28"
"51243"	"2016-01-29"
"14082"	"2016-01-30"
"18996"	"2016-01-31"
"50928"	"2016-02-01"
"18517"	"2016-02-02"
"9438"	"2016-02-03"
"31017"	"2016-02-17"
"9928"	"2016-02-18"
"13743"	"2016-02-19"
"29319"	"2016-03-03"
"26338"	"2016-03-04"
"1878"	"2016-03-05"
"24693"	"2016-03-06"
"41493"	"2016-03-07"
"21212"	"2016-03-08"
"7375"	"2016-03-09"
"12285"	"2016-03-10"
"24845"	"2016-03-11"
"46320"	"2016-03-12"
"3769"	"2016-03-13"
"41092"	"2016-03-14"
"36895"	"2016-03-20"
"27357"	"2016-03-21"
"67375"	"2016-03-22"
"30027"	"2016-03-28"
"78123"	"2016-04-08"
"6220"	"2016-04-09"
"43422"	"2016-04-10"
"50495"	"2016-04-14"
"14883"	"2016-04-21"
"85900"	"2016-04-22"
"6565"	"2016-04-27"
"59642"	"2016-05-06"
"82896"	"2016-05-07"
"18632"	"2016-05-08"
"28055"	"2016-05-09"
"83915"	"2016-05-21"
"25396"	"2016-06-14"
"81687"	"2016-06-17"
"52051"	"2016-07-18"*/
```
