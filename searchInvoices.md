> Returns the invoices of the logged-in customer. 

Requests fields:
* SessionId (m)
* AppUnique (m)
* UserId (m)
* clientId (o) - return the invoices of a particular customer
* startDate (o)
* endDate (o)
* invoiceId (o)
* is (o) - is=paid (returns only paid invoices), is=outstanding (returns only outstanding invoices)
* invoiceType (o) - invoiceType=fiscal (returns only fiscal invoices), invoiceType=proforma (returns only proforma invoices), invoiceType=cancelled (returns only cancelled invoices)

If the startDate and endDate parameters are not specified, the method returns only the invoices from the last 30 days.

Response:
> An array with details related to issue invoice


	[
		  {
		  "invoiceCurrency": "RON",
		  "representativeIdetityTransportNumber ": "",
		  "invoiceNumber": "9",
		  "invoiceDueDate": "2014-03-01 19:01:11",
		  "delegat_eliberat": "",
		  "invoiceIssueDate": "2014-03-01 19:01:11",
		  "clientName": "test",
		  "invoiceOutstandingBalance": 0,
		  "representativeIdetitySeries ": "",
		  "invoiceSerie": "EBFX",
		  "clientNationalUniqueIdentifier": "RO1234",
		  "clientId": "39588",
		  "invoiceTotalAmount": 0,
		  "clientTradeRegistryOffice": "",
		  "representativeIdetityTransportType ": "",
		  "representativeIdetityNumber ": "",
		  "representativeName ": "",
		  "invoiceId": "41076",
		  "invoiceIsCancelled": "0",
		  "invoiceIsFinished": "0"
	   },
		  {
		  "invoiceCurrency": "RON",
		  "representativeIdetityTransportNumber ": "",
		  "invoiceNumber": "12",
		  "invoiceDueDate": "2014-03-01 19:00:35",
		  "delegat_eliberat": "",
		  "invoiceIssueDate": "2014-03-01 19:00:35",
		  "clientName": "xxx",
		  "invoiceOutstandingBalance": 0,
		  "representativeIdetitySeries ": "",
		  "invoiceSerie": "EBFZ",
		  "clientNationalUniqueIdentifier": "RO123",
		  "clientId": "39589",
		  "invoiceTotalAmount": 572,
		  "clientTradeRegistryOffice": "",
		  "representativeIdetityTransportType ": "",
		  "representativeIdetityNumber ": "",
		  "representativeName ": "",
		  "invoiceId": "41074",
		  "invoiceIsCancelled": "0",
		  "invoiceIsFinished": "0"
	   },
		  {
		  "invoiceCurrency": "RON",
		  "representativeIdetityTransportNumber ": "",
		  "invoiceNumber": "11",
		  "invoiceDueDate": "2014-03-01 18:59:55",
		  "delegat_eliberat": "",
		  "invoiceIssueDate": "2014-03-01 18:59:55",
		  "clientName": "test",
		  "invoiceOutstandingBalance": 0,
		  "representativeIdetitySeries ": "",
		  "invoiceSerie": "EBFZ",
		  "clientNationalUniqueIdentifier": "RO1234",
		  "clientId": "39588",
		  "invoiceTotalAmount": 0,
		  "clientTradeRegistryOffice": "",
		  "representativeIdetityTransportType ": "",
		  "representativeIdetityNumber ": "",
		  "representativeName ": "",
		  "invoiceId": "41070",
		  "invoiceIsCancelled": "0",
		  "invoiceIsFinished": "0"
	   },
		  {
		  "invoiceCurrency": "RON",
		  "representativeIdetityTransportNumber ": "",
		  "invoiceNumber": "9",
		  "invoiceDueDate": "2014-03-01 18:59:32",
		  "delegat_eliberat": "",
		  "invoiceIssueDate": "2014-03-01 18:59:32",
		  "clientName": "test",
		  "invoiceOutstandingBalance": 0,
		  "representativeIdetitySeries ": "",
		  "invoiceSerie": "EBFZ",
		  "clientNationalUniqueIdentifier": "RO1234",
		  "clientId": "39588",
		  "invoiceTotalAmount": 0,
		  "clientTradeRegistryOffice": "",
		  "representativeIdetityTransportType ": "",
		  "representativeIdetityNumber ": "",
		  "representativeName ": "",
		  "invoiceId": "41069",
		  "invoiceIsCancelled": "0",
		  "invoiceIsFinished": "0"
	   }
	]