> Returns the PDF file for the specified invoiceId

Request fields:
* SessionId (m)
* fact (m) - invoiceId
* nd=1 (m) - no header
* dim (o) - template Id
* is (o) - if is=mobileapp, no content option will be added in the header

Response
The methods returns the content of the PDF file

Examples

	Invoice PDF Download – standard template
	https://apps.easybill.ro/cgi-bin/index.cgi?action=plugin&SessionId=7a29dceaa50d00e0a026ac1eff441986&AppUnique=44235149x19418608&mode=api&sec=downloadInvoice_fct&nh=1&fact=4153&dim=a4&UserId=507

	Invoice PDF Download – custom template
	https://apps.easybill.ro/cgi-bin/index.cgi?action=plugin&SessionId=7a29dceaa50d00e0a026ac1eff441986&AppUnique=44235149x19418608&mode=api&sec=downloadInvoice_fct&nh=1&fact=4153&dim=2489&UserId=507
