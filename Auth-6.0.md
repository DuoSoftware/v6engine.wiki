Mambati Auth 6.0  is a secure Token generator to access services provided by Mambati platform. This is a reset API and help developers to integrate and develop secure application and secure api with a federated security implementation.

## Login
**Method:**GET --
**Path:**"/Login/{username:string}/{password:string}/{domain:string}-- 
**output:**	
```
	{
		UserID: "81be58d531e905b16aac87589984642a",
		Username: "lasitha.senanayake@gmail.com",
		Name: "Lasitha Senanayake",
		Email: "lasitha.senanayake@gmail.com",
		SecurityToken: "ecf8e3fce9133821b0c1e67e5b77ef31",
		Domain: "duoworld.duoweb.info",
		DataCaps: "#duoworld.duoweb.info#81be58d531e905b16aac87589984642a#1#2#4",
		ClientIP: "61.245.163.102:17179",
		Otherdata: {
		TenentsAccessible: "[{"TenantID":"dilshan.duoweb.info","Name":""},{"TenantID":"eranga.duoweb.info","Name":""},{"TenantID":"election.duoweb.info","Name":"Election"},{"TenantID":"srilankanvotes.com","Name":"Sri Lankan Election 2015"},{"TenantID":"admin.srilankanvotes.com","Name":"Sri Lankan Election Results"},{"TenantID":"duosoftware2.duoweb.info","Name":"ABC"}]"}
	}    
```


	autherize          gorest.EndPoint `method:"GET" path:"/Autherize/{SecurityToken:string}/{ApplicationID:string}" output:"AuthCertificate"`
	getSession         gorest.EndPoint `method:"GET" path:"/GetSession/{SecurityToken:string}/{Domain:string}" output:"AuthCertificate"`
	getAuthCode        gorest.EndPoint `method:"GET" path:"/GetAuthCode/{SecurityToken:string}/{ApplicationID:string}/{URI:string}" output:"string"`
	autherizeApp       gorest.EndPoint `method:"GET" path:"/AutherizeApp/{SecurityToken:string}/{Code:string}/{ApplicationID:string}/{AppSecret:string}" output:"bool"`
	addUser            gorest.EndPoint `method:"POST" path:"/UserRegistation/" postdata:"User"`
	registerTenantUser gorest.EndPoint `method:"POST" path:"/RegisterTenantUser/" postdata:"User"`
	userActivation     gorest.EndPoint `method:"GET" path:"/UserActivation/{token:string}" output:"bool"`
	logOut             gorest.EndPoint `method:"GET" path:"/LogOut/{SecurityToken:string}" output:"bool"`
	getUser            gorest.EndPoint `method:"GET" path:"/GetUser/{Email:string}" output:"User"`
	getGUID            gorest.EndPoint `method:"GET" path:"/GetGUID/" output:"string"`
	forgotPassword     gorest.EndPoint `method:"GET" path:"/ForgotPassword/{EmailAddress:string}" output:"bool"`
	changePassword     gorest.EndPoint `method:"GET" path:"/ChangePassword/{NewPassword:string}" output:"bool"`