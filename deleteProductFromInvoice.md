> Delete a particular product or service from the invoice. In case of a product, the stock is automatically incremented.

Request fields:
* SessionId (m)
* AppUnique (m)
* UserId (m)
* id (m) - the productId which must be deleted from the invoice
* isAjax=1 (m)

Response:

	{
		"status": 0
	}
