> Adds a client to EasyBill

Request fields:
* SessionId (m)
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

Response

	{
	   "clientId": "68976",
	   "status": 1
	}

Examples

	https://apps.easybill.ro/cgi-bin/index.cgi?action=plugin&mode=api&sec=addClient_fct&SessionId=7a29dceaa50d00e0a026ac1eff441986&AppUnique=44235149x19418608&UserId=507&clientName=Client%20Name%201&clientCIF=Ro1234&clientNrRegCom=J11%2F12%2F2013
