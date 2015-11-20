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
* json=1/xml=1 (m)
* clientId (m)
* clientName (m)
* clientCIF (m) - National unique identifier
* clientNrRegCom (o) - Trade registry number
* clientAddressLine (o)
* clientCounty (o)
* clientCountry (o)
* clientContactPerson (o)
* clientPhone (o)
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

Response

	{
	   "status": 1,
	   "ebInvoiceNo": "90086896"
	}

Examples

	Generate a new invoice and add a product
	https://apps.easybill.ro/cgi-bin/index.cgi?action=plugin&SessionId=7a29dceaa50d00e0a026ac1eff441986&AppUnique=44235149x19418608&UserId=507&mode=api&sec=createInvoice_fct&clientName=Client%20Test&clientCIF=Ro1234&clientNrRegCom=J11%2F12%2F2013&json=1&&invoiceDate=2013-01-01&invoiceNoProducts=1&productName1=Produs%201&productQuantity1=1&productVAT1=24&productPrice1=10&productCurrency1=RON&invoiceStatus=1

	Generate a new invoice and add a product in EUR
	https://apps.easybill.ro/cgi-bin/index.cgi?action=plugin&SessionId=7a29dceaa50d00e0a026ac1eff441986&AppUnique=44235149x19418608&UserId=507&mode=api&sec=createInvoice_fct&clientName=Client%20Test&clientCIF=Ro1234&clientNrRegCom=J11%2F12%2F2013&json=1&&invoiceDate=2013-01-01&invoiceNoProducts=1&productName1=Produs%201&productQuantity1=1&productVAT1=24&productPrice1=10&productCurrency1=EUR&invoiceStatus=1

	Generate the invoice and add a product from Product Catalogue with a different price
	https://apps.easybill.ro/cgi-bin/index.cgi?action=plugin&SessionId=7a29dceaa50d00e0a026ac1eff441986&AppUnique=44235149x19418608&UserId=507&mode=api&sec=createInvoice_fct&clientName=Client%20Test&clientCIF=Ro1234&clientNrRegCom=J11%2F12%2F2013&json=1&&invoiceDate=2013-01-01&invoiceNoProducts=1&productId1=2635&productQuantity1=1&productPrice1=15&invoiceStatus=1

	Generate the invoice and add a product from Product Catalogue
	https://apps.easybill.ro/cgi-bin/index.cgi?action=plugin&SessionId=7a29dceaa50d00e0a026ac1eff441986&AppUnique=44235149x19418608&UserId=507&mode=api&sec=createInvoice_fct&clientName=Client%20Test&clientCIF=Ro1234&clientNrRegCom=J11%2F12%2F2013&json=1&&invoiceDate=2013-01-01&invoiceNoProducts=1&productId1=2635&productQuantity1=1&invoiceStatus=1

	Generate the invoice for an existing customer
	https://apps.easybill.ro/cgi-bin/index.cgi?action=plugin&SessionId=7a29dceaa50d00e0a026ac1eff441986&AppUnique=44235149x19418608&UserId=507&mode=api&sec=createInvoice_fct&clientId=2688&json=1&&invoiceDate=2013-01-01&invoiceNoProducts=1&productId1=2635&productQuantity1=1&invoiceStatus=1


### addClient
> Adds a client to EasyBill

Request fields:
* SessionId (m)
* clientId (m)
* clientName (m)
* clientCIF (m) - National unique identifier
* clientNrRegCom (o) - Trade registry number
* clientAddressLine (o)
* clientCounty (o)
* clientCountry (o)
* clientContactPerson (o)
* clientPhone (o)
* clientEmail (o)
* clientBank (o)
* clientBankAccount (o)

Response

	{
	   "clientId": "68976",
	   "status": 1
	}

Examples

	https://apps.easybill.ro/cgi-bin/index.cgi?action=plugin&mode=api&sec=addClient_fct&SessionId=7a29dceaa50d00e0a026ac1eff441986&AppUnique=44235149x19418608&UserId=507&clientName=Client%20Name%201&clientCIF=Ro1234&clientNrRegCom=J11%2F12%2F2013



### searchInvoices
> Returns the invoices of the logged-in customer. 

Requests fields:
* SessionId (m)
* AppUnique (m)
* UserId (m)
* clientId (o) - return the invoices of a particular customer
* startDate (o)
* endDate (o)
* is (o) - is=paid (returns only paid invoices), is=outstanding (returns only outstanding invoices)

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


### searchClient
> Returns a list with clients which match the search criteria

Request fields:
* SessionId (m)
* AppUnique (m)
* UserId (m)
* query (o) - exact name or a substring/pattern

Response

	[
		  {
		  "clientCIF": "test1234",
		  "clientBankAccount": "",
		  "clientId": "40255",
		  "clientCounty": "",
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
		  "clientEmail": "cristi@easybill.ro",
		  "clientPaymentTerms": "0",
		  "clientName": "Easy Bill TestfTVA aÄ?bĂ®cČ™dČ›eĂ˘AÄ‚BĂŽCČ?DČšEĂ‚",
		  "clientContactPerson": "Cristi",
		  "clientNrRegCom": "J12/20/2003",
		  "clientAddressLine": "Str. RĂ˘mnicu VĂ˘lcea nr. 14 bl. 39A sc. 2 ap. 47, Sector 3, BucureĹźti",
		  "clientBank": ""
	   }]


### downloadInvoice_fct
> Returns the PDF file for the specified invoiceId

Request fields:
* SessionId (m)
* fact (m) - invoiceId
* nd=1 (m) - no header
* dim (o) - template Id
* is (o) - if is=mobile, no content option will be added in the header

Response
The methods returns the content of the PDF file

Examples

	Invoice PDF Download – standard template
	https://apps.easybill.ro/cgi-bin/index.cgi?action=plugin&SessionId=7a29dceaa50d00e0a026ac1eff441986&AppUnique=44235149x19418608&mode=api&sec=downloadInvoice_fct&nh=1&fact=4153&dim=a4&UserId=507

	Invoice PDF Download – custom template
	https://apps.easybill.ro/cgi-bin/index.cgi?action=plugin&SessionId=7a29dceaa50d00e0a026ac1eff441986&AppUnique=44235149x19418608&mode=api&sec=downloadInvoice_fct&nh=1&fact=4153&dim=2489&UserId=507


### logoutUser
> Destroys a particular session

Request fields:
* SessionId (m)
* AppUnique (m)
* UserId (m)

Response

	{
		"status": 1
	}

### getUsers
> Returns the list of company's EasyBill registered users
Request fields:
* SessionId (m)
* AppUnique (m)
* UserId (m)

Response

	[
		  {
		  "isBlocked": "0",
		  "userEmail": "test@easybill.ro",
		  "userRoles": ",AppManager,",
		  "userId": "99",
		  "userName": "test@easybill.ro",
		  "userAlias": "testy",
		  "userCreationDate": "2013-02-16",
		  "isAPIUser": "0"
	   },
		  {
		  "isBlocked": "0",
		  "userEmail": "test@easybill.ro",
		  "userRoles": ",AppManager,",
		  "userId": "507",
		  "userName": "test-api",
		  "userAlias": "user-507",
		  "userCreationDate": "2014-02-12",
		  "isAPIUser": "1"
	   }
	]

Additional parameters:
* xml = 1 (o) - set this field if you want the results to be returned as XML

> Legend
> M - mandatory parameter
