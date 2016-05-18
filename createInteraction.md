> This method is used to send all the customer's interaction from different channels to EasyBill

Request fields:
* SessionId (m)
* clientId (m)
* interactionCode (m) - defined by you to easily identify interactions
* interactionType (m) - c - commercial, i - info
* interactionText (m) - more details about the interaction (e.g. in case you send an sms to the customer, you should include the sms content into this field)


Response

	{
	   "message": "Interactiunea a fost creata cu succes",
	   "status": 0 
	}


