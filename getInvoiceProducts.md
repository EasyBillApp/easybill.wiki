> Returns the list of products for a particular invoice

Request fields:
* SessionId (m)
* AppUnique (m)
* UserId (m)
* invoiceId (m)

Response

	[
		  {
		  "productCatalogueId": "3819",
		  "productId": "7648",
		  "productWarehouseId": "",
		  "productVAT": "0",
		  "productName": "abc",
		  "productPrice": "537.79",
		  "productCurrency": "RON",
		  "productSN": "",
		  "productUM": "",
		  "productWarehouse": "",
		  "isCancelled": "0",
		  "productWarranty": ""
	   },
		  {
		  "productCatalogueId": "3824",
		  "productId": "7651",
		  "productWarehouseId": "",
		  "productVAT": "0",
		  "productName": "produs catalog 1",
		  "productPrice": "100.00",
		  "productCurrency": "RON",
		  "productSN": "",
		  "productUM": "",
		  "productWarehouse": "",
		  "isCancelled": "0",
		  "productWarranty": ""
	   }
	]