# EasyBill API descriptions
The page describes the main APIs exposed by the EasyBill platform. The integration with EasyBill is performed using Rest Web Services (JSON/XML over HTTP). The API is exposed only on HTTPS protocol.

The input parameters can be sent as GET or POST parameters. The response is returned in the response body as JSON/XML object.

## End-point
`https://apps.easybill.ro/api/1.0/`

## searchInvoice
> The method returns the invoices of the logged-in customer. 

Requests fields:
* clientId (o) - return the invoices of a particular customer
* startDate (o)
* endDate (o)

re



Additional parameters:
* xml = 1 (o) - set this field if you want the results to be returned as XML

> Legend
> M - mandatory parameter
> O - optional parameter