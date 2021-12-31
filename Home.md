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
## Create collection  
```
 db.createCollection( <name>,
   {
     capped: <boolean>,
     timeseries: {                  // Added in MongoDB 5.0
        timeField: <string>,        // required for time series collections
        metaField: <string>,
        granularity: <string>
     },
     expireAfterSeconds: <number>,
     autoIndexId: <boolean>,
     size: <number>,
     max: <number>,
     storageEngine: <document>,
     validator: <document>,
     validationLevel: <string>,
     validationAction: <string>,
     indexOptionDefaults: <document>,
     viewOn: <string>,              // Added in MongoDB 3.4
     pipeline: <pipeline>,          // Added in MongoDB 3.4
     collation: <document>,         // Added in MongoDB 3.4
     writeConcern: <document>
   }
)
``` 
  
### Example:   
`db.createCollection("cars", {capped: true});   
1. capped
> fix-size collection that overwrites old values if it reaches max, needs to sent max number.  
2. timeseries.timeField
> when we want to store measurements periodically  we need to set the field name.   
3. timeseries.metaField
> the part that doesn't change over time. 
4.  




