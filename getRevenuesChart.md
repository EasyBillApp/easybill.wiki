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
			  "type" : "pie",
			  "name" : "Incasari",
			  "data" : [
				   [
						"Facturi incasate",
						 34.6199999999999
				   ],
				   [  
						"Facturi neincasate",
						7750.38
				   ]
			   ]
		 }
	]