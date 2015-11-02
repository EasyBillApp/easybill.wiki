# EasyBill API descriptions
The page describes the main APIs exposed by the EasyBill platform. The integration with EasyBill is performed using Rest Web Services (JSON/XML over HTTP). The API is exposed only on HTTPS protocol.

The input parameters can be sent as GET or POST parameters. The response is returned in the response body as JSON/XML object.

## End-point
`https://apps.easybill.ro/api/`

## Available methods
### authenticateUser
> Perform the authentication to EasyBill via the API interface. Only the API users are allowed to authenticate using this interface. Normal users are not allowed.
Request fields:
* Username (m)
* Password (m)

Response
	{
	   "Alias": "user-104",
	   "status": 1,
	   "SessionId": "37a9fe5519c0b6aa20d34194813a0867",
	   "AppUnique": "69284989x17797416",
	   "UserId": "104",
	   "StatusMessage": "Success"
	}

### createInvoices
> Creates an invoice for a particular client

Request fields:
* SessionId (m)
* clientId (m)
* clientName (m)
* clientCIF (m) - National unique identifier
* clientNrRegCom (o) - Trade registry number
* clientAddressLine (o)
* clientCounty (o)
* clientEmail (o)
* clientBank (o)
* clientBankAccount (o)
* invoiceStatus (m) - 0 - pending, 1 - closed
* invoiceDate (m) - issue date of the invoice
* invoicePaymentTerms (o)
* invoiceNoProducts (m) - total number of invoiced products
* productId$i (o) - If it is present, the service will ignore the other product fields.If it isn’t, a new product is created based on the specified product attributes.
* productName$i (o)
* productSerie$i (o)
* productWarranty$i (o)
* productUM$i (o)
* productQuantity$i (o)
* productPrice$i (o)
* productVAT$i (o)
* productCurrency$i (o) - in case the currency is not the default one, the currency exchange will be automatically performed
* productWarehouse$i (o)
* representativeName (o)
* representativeIdetitySeries (o)
* representativeIdetityNumber (o)
* representativeIdetityEmittedBy (o)
* representativeIdetityTransportType (o)
* representativeIdetityTransportNumber (o)














### searchInvoices
> Returns the invoices of the logged-in customer. 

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


Additional parameters:
* xml = 1 (o) - set this field if you want the results to be returned as XML

> Legend
> M - mandatory parameter
> O - optional parameter