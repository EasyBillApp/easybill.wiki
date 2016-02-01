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
      "clientName": "",
      "clientNationalUniqueIdentifier": ""
      "clientTradeRegistryOffice": "",
      "invoiceCurrency": "RON",
      "invoiceNumber": "8",
      "invoiceDueDate": null,
      "invoiceTotalAmount": 0,
      "invoiceIssueDate": "29.09.2015",
      "invoiceOutstandingBalance": 0,
      "invoiceId": "90048854",
      "invoiceIsCancelled": "0",
      "invoiceSerie": "CF",
      "invoiceIsFinished": "1",
      },
      {
      "clientName": "Test srl",
      "clientNationalUniqueIdentifier": "ro30012556"
      "clientTradeRegistryOffice": "j17/4445/2012",
      "invoiceCurrency": "RON",
      "invoiceNumber": "7",
      "invoiceDueDate": null,
      "invoiceTotalAmount": 300,
      "invoiceIssueDate": "29.09.2015",
      "invoiceOutstandingBalance": 300,
      "invoiceId": "90048790",
      "invoiceIsCancelled": "0",
      "invoiceSerie": "CF",
      "invoiceIsFinished": "1",
      }
     ]
