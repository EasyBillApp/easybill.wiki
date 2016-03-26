> This method returns a JSON object will all the sales filtered by the provided criteria.

Request fields:
* SessionId (m)
* client (o)
* agent (o)
* start (o) - date, format yyyy-mm-dd
* stop (o) - date, format yyyy-mm-dd
* interval (o) - the grouping interval (default m - month, y-year, d-day)

If the parameters are not set, the method will return the information for the last 6 months

Response

	[
	   {
		  "name" : "Data",
		  "data" : [
			 "Iulie 2015",
			 "August 2015",
			 "Septembrie 2015",
			 "Octombrie 2015",
			 "Noiembrie 2015",
			 "Decembrie 2015"
		  ]
	   },
	   {
		  "name" : "Vanzari",
		  "data" : [
			 300,
			 0,
			 7385,
			 0,
			 100,
			 0
		  ]
	   },
	   {
		  "name" : "Incasari",
		  "data" : [
			 0,
			 0,
			 36,
			 2.35,
			 0,
			 0
		  ]
	   }
	]
