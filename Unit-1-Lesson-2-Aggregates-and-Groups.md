1. 
```sql
SELECT
    Max(MaxTemperatureF),
	Date,
	ZIP
FROM
    weather
-- "134"	"2015-11-17"	"94063"
```

2.
```sql
SELECT
    city,
    AVG(lat) lat,
    AVG(long) long,
    COUNT(*) station_count
FROM
    stations
GROUP by 1

/*
"2nd at Folsom"	"7464"
"2nd at South Park"	"7722"
"2nd at Townsend"	"14099"
"5th S at E. San Salvador St"	"19"
"5th St at E. San Salvador St"	"1"
"5th St at Folsom St"	"173"
"5th at Howard"	"5436"
"Adobe on Almaden"	"789"
"Arena Green / SAP Center"	"547"
"Beale at Market"	"7373"
"Broadway St at Battery St"	"5695"
"California Ave Caltrain Station"	"392"
"Castro Street and El Camino Real"	"1014"
"Charleston Park/ North Bayshore Area"	"343"
"Civic Center BART (7th at Market)"	"5043"
"Clay at Battery"	"4357"
"Commercial at Montgomery"	"4969"
"Cowper at University"	"788"
"Cyril Magnin St at Ellis St"	"69"
"Davis at Jackson"	"5240"
"Embarcadero at Bryant"	"7714"
"Embarcadero at Folsom"	"7820"
"Embarcadero at Sansome"	"13424"
"Embarcadero at Vallejo"	"4710"
"Evelyn Park and Ride"	"71"
"Franklin at Maple"	"2"
"Golden Gate at Polk"	"3309"
"Grant Avenue at Columbus Avenue"	"6735"
"Harry Bridges Plaza (Ferry Building)"	"16128"
"Howard at 2nd"	"7583"
"Japantown"	"945"
"Kaiser Hospital"	"147"
"MLK Library"	"630"
"Market at 10th"	"9937"
"Market at 4th"	"7337"
"Market at Sansome"	"10970"
"Mechanics Plaza (Market at Battery)"	"5613"
"Mezes"	"119"
"Mezes Park"	"7"
"Middlefield Light Rail Station"	"66"
"Mountain View Caltrain Station"	"2515"
"Mountain View City Hall"	"1291"
"Palo Alto Caltrain Station"	"1170"
"Park at Olive"	"276"
"Paseo de San Antonio"	"833"
"Post at Kearny"	"4348"
"Powell Street BART"	"6826"
"Powell at Post (Union Square)"	"4488"
"Redwood City Caltrain Station"	"695"
"Redwood City Medical Center"	"5"
"Redwood City Public Library"	"59"
"Rengstorff Avenue / California Street"	"42"
"Ryland Park"	"879"
"S. Market St at Park Ave"	"84"
"SJSU - San Salvador at 9th"	"481"
"SJSU 4th at San Carlos"	"363"
"San Antonio Caltrain Station"	"611"
"San Antonio Shopping Center"	"559"
"San Francisco Caltrain (Townsend at 4th)"	"23591"
"San Francisco Caltrain 2 (330 Townsend)"	"22358"
"San Francisco City Hall"	"2195"
"San Jose City Hall"	"518"
"San Jose Civic Center"	"543"
"San Jose Diridon Caltrain Station"	"4035"
"San Mateo County Center"	"86"
"San Pedro Square"	"1215"
"San Salvador at 1st"	"540"
"Santa Clara County Civic Center"	"420"
"Santa Clara at Almaden"	"1447"
"Sequoia Hospital"	"15"
"South Van Ness at Market"	"5398"
"Spear at Folsom"	"5113"
"St James Park"	"694"
"Stanford in Redwood City"	"428"
"Steuart at Market"	"13693"
"Temporary Transbay Terminal (Howard at Beale)"	"13111"
"Townsend at 7th"	"11170"
"University and Emerson"	"490"
"Washington at Kearny"	"2844"
"Yerba Buena Center of the Arts (3rd @ Howard)"	"3460" */
```

3. I'm not sure what is being asked.  What is the shortest trip that happened could refer to the duration or it could refer to the trip_id.  Also, there is more than one trip that had a duration of 60 -- which seems to be the shortest time.

```sql
SELECT
    Min(duration)
FROM
    trips

-- "60"
```

4.
```sql
SELECT 
avg(duration), 
end_station
FROM trips
GROUP BY end_station

/*"557.050760233918"	"2nd at Folsom"
"531.589903573454"	"2nd at South Park"
"633.257044057377"	"2nd at Townsend"
"1767.0"	"5th S at E. San Salvador St"
"686.0"	"5th St at E. San Salvador St"
"527.298013245033"	"5th St at Folsom St"
"583.572311104071"	"5th at Howard"
"828.990789473684"	"Adobe on Almaden"
"1426.47592592593"	"Arena Green / SAP Center"
"699.791838134431"	"Beale at Market"
"756.494616846105"	"Broadway St at Battery St"
"1825.5910543131"	"California Ave Caltrain Station"
"802.502173913044"	"Castro Street and El Camino Real"
"2370.22615803815"	"Charleston Park/ North Bayshore Area"
"1033.10343347639"	"Civic Center BART (7th at Market)"
"856.799765258216"	"Clay at Battery"
"564.716529250098"	"Commercial at Montgomery"
"1210.07079646018"	"Cowper at University"
"2926.22058823529"	"Cyril Magnin St at Ellis St"
"735.510463121784"	"Davis at Jackson"
"697.743581616482"	"Embarcadero at Bryant"
"613.881648422408"	"Embarcadero at Folsom"
"1400.38250762937"	"Embarcadero at Sansome"
"1372.67024684379"	"Embarcadero at Vallejo"
"739.013157894737"	"Evelyn Park and Ride"
"2068.6"	"Franklin at Maple"
"1277.80007601672"	"Golden Gate at Polk"
"1478.68141836174"	"Grant Avenue at Columbus Avenue"
"918.877354048964"	"Harry Bridges Plaza (Ferry Building)"
"592.663818038391"	"Howard at 2nd"
"969.828918322296"	"Japantown"
"670.296296296296"	"Kaiser Hospital"
"1012.9728"	"MLK Library"
"1044.92866020383"	"Market at 10th"
"1022.00102234555"	"Market at 4th"
"612.926951946142"	"Market at Sansome"
"731.368790591539"	"Mechanics Plaza (Market at Battery)"
"644.850877192982"	"Mezes"
"257.0"	"Mezes Park"
"1199.87096774194"	"Middlefield Light Rail Station"
"996.882961783439"	"Mountain View Caltrain Station"
"651.160204828091"	"Mountain View City Hall"
"1927.44844357977"	"Palo Alto Caltrain Station"
"1405.99264705882"	"Park at Olive"
"724.440170940171"	"Paseo de San Antonio"
"744.221122112211"	"Post at Kearny"
"991.009053738318"	"Powell Street BART"
"1631.98155673648"	"Powell at Post (Union Square)"
"1147.66666666667"	"Redwood City Caltrain Station"
"359.083333333333"	"Redwood City Medical Center"
"1186.70149253731"	"Redwood City Public Library"
"1658.5"	"Rengstorff Avenue / California Street"
"1223.40402969247"	"Ryland Park"
"1585.74757281553"	"S. Market St at Park Ave"
"1227.61968680089"	"SJSU - San Salvador at 9th"
"967.132432432432"	"SJSU 4th at San Carlos"
"1083.68190127971"	"San Antonio Caltrain Station"
"724.399671052632"	"San Antonio Shopping Center"
"723.110629443385"	"San Francisco Caltrain (Townsend at 4th)"
"609.492032547889"	"San Francisco Caltrain 2 (330 Townsend)"
"1361.31942215088"	"San Francisco City Hall"
"1147.76053215078"	"San Jose City Hall"
"2372.58423493045"	"San Jose Civic Center"
"599.522307692308"	"San Jose Diridon Caltrain Station"
"1008.02884615385"	"San Mateo County Center"
"816.377488514548"	"San Pedro Square"
"1084.99333333333"	"San Salvador at 1st"
"1604.77399380805"	"Santa Clara County Civic Center"
"726.675843083276"	"Santa Clara at Almaden"
"1633.5"	"Sequoia Hospital"
"1366.03096774194"	"South Van Ness at Market"
"608.985535197686"	"Spear at Folsom"
"578.417298937784"	"St James Park"
"1071.65904365904"	"Stanford in Redwood City"
"668.527482330337"	"Steuart at Market"
"582.835282729693"	"Temporary Transbay Terminal (Howard at Beale)"
"666.20582801478"	"Townsend at 7th"
"4710.89772727273"	"University and Emerson"
"1061.88506107109"	"Washington at Kearny"
"757.095514112903"	"Yerba Buena Center of the Arts (3rd @ Howard)"*/