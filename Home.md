# Getting started with MongoDB
## running and Stoping the MongoDB locally (mac os)
* running db  
`brew services start mongodb-community@5.0`
* stopping db  
`brew services stop mongodb-community@5.0`
* Starting bash    
`mongosh`
* showing db and setting database   
`show databases`  
`use <databaseName>` 
* DropDB  
`db,dropDatabase()`   
*Show collection and drop  
`show collections`  
`db.<nameCollection>.drop()
##C.R.U.D operation
*create   
```
db.people.insertOne({
 userId:"hi",
 age:49,
 payment: ["mastercord","cash"]
 address:{
   street:"via paolol",
  city:"torino"
 }
})
```
```
db.people.insertMany([
{userid:"hi1", age:30, state:"A"},
{userid:"hi3", age:20, state:"A"}
])
```  
* Delete
```
db.people.deleteMany({ state:"F"})
```
* Read
> find(), findOne(),count(),  
>select=> db.<colcectionName>.find({<conditions>},{fields})
> conditions can be values of regular expression
`{field1:<value>, field2: $eq ,$or[],$gt, $gte, $in [],$lt, $lte, $ne(not equal , nin [] `  
>{fieldname:1 (exist), fieldname1:0 (not exist) } 








 





