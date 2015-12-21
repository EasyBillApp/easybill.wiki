> Returns the PDF file for the specified invoiceId

Request fields:
* SessionId (m)
* invoiceId (m)
* fieldId (m)
* fieldValue (m)
* customField (o) - true/false (used only if a custom field is updated)

Response
Returns the value (HTTP plain response)

FieldId can have the following values:
* invoiceDate
* invoiceType (F-fiscal or P-proforma)
* xCurrency - the currency of the invoice
* xSerie - the invoice series
* xInvoiceNumber - invoice number
* xCat - the invoice category
