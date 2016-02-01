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
* invoiceStatus (m) - 0 - proforma, 1 - fiscal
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
* productPriceIncludesVat$i (o) - if set to 1, indicates that the price already includes the VAT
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
