> This method is used to get all the interactions created in EasyBill

Request fields:
* SessionId (m)
* clientId (o) - in case this field is passed, the interactions are filtered for that client
* interactionCode (o) - in case this field is passed, the interactions are filtered by this criteria
* interactionType (o) - in case this field is passed, the interactions are filtered by this criteria
* interactionText (o) - in case this field is passed, the interactions are filtered by this criteria


Response

	[
		{
		   "xCode": "123",
		   "xType": "c",
		   "xTime": "2016-01-01 12:00:00", 
		   "xText": "Content",
		}
	]

