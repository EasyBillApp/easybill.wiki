# EasyBill API descriptions
The page describes the main APIs exposed by the EasyBill platform. The integration with EasyBill is performed using Rest Web Services (JSON/XML over HTTP). The API is exposed only on HTTPS protocol.

The input parameters can be sent as GET or POST parameters. The response is returned in the response body as JSON/XML object.

## End-point
`https://apps.easybill.ro/api/`

## Available methods
### searchInvoices
> The method returns the invoices of the logged-in customer. 

Requests fields:
* SessionId (m)
* AppUnique (m)
* UserId (m)
* clientId (o) - return the invoices of a particular customer
* startDate (o)
* endDate (o)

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
      "invoiceTotalAmount": "0",
      "invoiceIssueDate": "29.09.2015",
      "invoiceOutstandingBalance": "0",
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
      "invoiceTotalAmount": "300",
      "invoiceIssueDate": "29.09.2015",
      "invoiceOutstandingBalance": "300",
      "invoiceId": "90048790",
      "invoiceIsCancelled": "0",
      "invoiceSerie": "CF",
      "invoiceIsFinished": "1",
      }
     ]


Additional parameters:
* xml = 1 (o) - set this field if you want the results to be returned as XML

> Legend
> M - mandatory parameter
> O - optional parameter