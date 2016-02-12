> Returns a list with clients which match the search criteria

Request fields:
* SessionId (m)
* AppUnique (m)
* UserId (m)
* query (o) - exact name or a substring/pattern
* limit (o) - the number of results returned, if not set then 15 results will be returned

Response

	[
		  {
		  "clientCIF": "test1234",
		  "clientBankAccount": "",
		  "clientId": "40255",
		  "clientCounty": "",
		  "clientPhone": "",
		  "clientEmail": "",
		  "clientPaymentTerms": "0",
		  "clientName": "Client Test 1",
		  "clientContactPerson": "",
		  "clientNrRegCom": "",
		  "clientAddressLine": "",
		  "clientBank": ""
	   },
		  {
		  "clientCIF": "RO123456",
		  "clientBankAccount": "",
		  "clientId": "63906",
		  "clientCounty": "",
		  "clientPhone": "",
		  "clientEmail": "cristi@easybill.ro",
		  "clientPaymentTerms": "0",
		  "clientName": "Easy Bill TestfTVA aÄ?bĂ®cČ™dČ›eĂ˘AÄ‚BĂŽCČ?DČšEĂ‚",
		  "clientContactPerson": "Cristi",
		  "clientNrRegCom": "J12/20/2003",
		  "clientAddressLine": "Str. RĂ˘mnicu VĂ˘lcea nr. 14 bl. 39A sc. 2 ap. 47, Sector 3, BucureĹźti",
		  "clientBank": ""
	   }]
