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
 > the part that doesn't change in are measurements over time. 
 4. timeseries.granularity
> setting nears time period after each sample : "seconds", "minutes", "hours"
5. expireAfterSeconds
> we can use it for cashing ( maybe) data that has expire time 
6. autoIndexId
> can only be false on local db 
7. size and max 
> required for capped collections
8.storageEngine
9.validator
> set validation rulls for a collection it is only applied **update and insert**  can't be used every where(local,admin,config,system.*) , $near, $nearSphere, $text, $where, $ecpr+ $function
```
db.createCollection("students", {
   validator: {
      $jsonSchema: {
         bsonType: "object",
         required: [ "name", "year", "major", "address" ],
         properties: {
            name: {
               bsonType: "string",
               description: "must be a string and is required"
            },
            year: {
               bsonType: "int",
               minimum: 2017,
               maximum: 3017,
               description: "must be an integer in [ 2017, 3017 ] and is required"
            },
            major: {
               enum: [ "Math", "English", "Computer Science", "History", null ],
               description: "can only be one of the enum values and is required"
            },
            gpa: {
               bsonType: [ "double" ],
               description: "must be a double if the field exists"
            },
            address: {
               bsonType: "object",
               required: [ "city" ],
               properties: {
                  street: {
                     bsonType: "string",
                     description: "must be a string if the field exists"
                  },
                  city: {
                     bsonType: "string",
                     description: "must be a string and is required"
                  }
               }
            }
         }
      }
   }
})
```
10. vaidationLevel
> "off", "strict", "moderate"=> apply only on valid data not on invalid data. 
11. validationAction
> "error", "warn"
// read and understand it better later
12. viewOn
> create view
13. pipeline
> when we want to create an aggregation function and save it in a view
14. collation 
> set default collection
```
collation: {
   locale: <string>, ;mandetory
   caseLevel: <boolean>,
   caseFirst: <string>,
   strength: <int>,
   numericOrdering: <boolean>,
   alternate: <string>,
   maxVariable: <string>,
   backwards: <boolean>
}
```
