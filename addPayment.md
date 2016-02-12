> Add a payment for an invoice

Request fields:
* SessionId (m)
* AppUnique (m)
* UserId (m)
* invoiceId (m)
* type=c (m) - commercial payment
* details (o)
* number (o) - payment number
* date (o) - payment date
* company (m) - payment company
* amount (m) - payment amount 
* currency (m) - payment currency
* paymentType (m) - receipt/po


Response:

	{
		"status": 0
	}
