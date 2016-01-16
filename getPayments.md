> Returns the payments based on the search criteria

Request fields:
* SessionId (m)
* AppUnique (m)
* UserId (m)
* invoiceId (o)
* paymentType (o) - receipt or paymentorder
* start
* end

Response:

	[
		  {
		  "isCanceled": "0",
		  "paymentNumber": "13124",
		  "paymentAmount": "10",
		  "invoiceId": "41784",
		  "paymentId": "1020",
		  "paymentDate": "2014-04-08",
		  "paymentCompany": "Client Test",
		  "paymentCurrency": "RON"
	   },
		  {
		  "isCanceled": "0",
		  "paymentNumber": "",
		  "paymentAmount": "89.26",
		  "invoiceId": "41784",
		  "paymentId": "1021",
		  "paymentDate": "2014-04-08",
		  "paymentCompany": "Client Test",
		  "paymentCurrency": "RON"
	   }
	]