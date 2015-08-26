POG is a service that helps the users apply record security. These record access policies will be applied to the Tenant so users can control share data objects with users.

## Add Record access policy 
**Method:** POST

**Post Data:**
```
{
"GUUserID":"string",
"RecordID":"string",
"Name":"string",
"AccessLevel":"string",
"OtherData":{"Name":"string",...}
}
```

**Http Headers:**

| Name          | Value         | 
| ------------- |:-------------:| 
| Securitytoken | `string`      | 

**Path:**"/POG/Add/"

**output:**	
```  
```

## Get Record Access Policy Certificate 
**Method:** GET

**Http Headers:**

| Name          | Value         | 
| ------------- |:-------------:| 
| Securitytoken | `string`      | 

**Path:**"/POG/GetAccess/{RecordID:string}"

**output:**	
```  
{
"POGid":"string",
"RecordID":"string",
"AccessLevel":"string",
"OtherData":{"Name":"string",...}
}
```

## Get users for the record
**Method:** GET

**Http Headers:**

| Name          | Value         | 
| ------------- |:-------------:| 
| Securitytoken | `string`      | 

**Path:**"/POG/GetUsers/{RecordID:string}"

**output:**	
```  
"string[]"
```