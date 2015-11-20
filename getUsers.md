> Returns the list of company's EasyBill registered users
Request fields:
* SessionId (m)
* AppUnique (m)
* UserId (m)

Response

	[
		  {
		  "isBlocked": "0",
		  "userEmail": "test@easybill.ro",
		  "userRoles": ",AppManager,",
		  "userId": "99",
		  "userName": "test@easybill.ro",
		  "userAlias": "testy",
		  "userCreationDate": "2013-02-16",
		  "isAPIUser": "0"
	   },
		  {
		  "isBlocked": "0",
		  "userEmail": "test@easybill.ro",
		  "userRoles": ",AppManager,",
		  "userId": "507",
		  "userName": "test-api",
		  "userAlias": "user-507",
		  "userCreationDate": "2014-02-12",
		  "isAPIUser": "1"
	   }
	]
