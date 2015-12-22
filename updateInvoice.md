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
* clientId (will automatically update the customer name, cui and trade registry number)
* xCurrency - the currency of the invoice
* xSerie - the invoice series
* xInvoiceNumber - invoice number
* xCat - the invoice category
* cui - Company Unique Identifier
* trade_registry_no - Trade Registry Number
* company_address
* company_bank
* company_bank_account
* xPaymentTerms - the number of days until the due date
* issuer_name - the name of the issuer of the invoice
* issuer_ssn - the SSN of the issuer
* issuer_idcard - the SN of the Identity Card of the issuer
* delegate_name - the name of the delegate
* delegate_idcard - the SN of the Identity Card of the delegate
* delegate_transport_details - the transport details of the delegate
* xComments - the invoice's comments