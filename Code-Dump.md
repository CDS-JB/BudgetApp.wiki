Mongo DB Connection String:  
mongodb+srv://Admin:$HU3002943@budgetapp.qombv.mongodb.net/test

Mongo DB official connection code for node.js
```
const MongoClient = require('mongodb').MongoClient;  
const uri = "mongodb+srv://<username>:<password>@budgetapp.qombv.mongodb.net/<dbname>?retryWrites=true&w=majority";  
const client = new MongoClient(uri, { useNewUrlParser: true });  
client.connect(err => {  
  const collection = client.db("test").collection("devices");  
  // perform actions on the collection object  
  client.close();  
});  
```
Shouldn't need to URL encode, but just in case:  
https://docs.atlas.mongodb.com/troubleshoot-connection/#special-characters-in-connection-string-password

Replace <password> with the password for the <username> user. Replace <dbname> with the name of the database that connections will use by default.  
Ensure any option params are URL encoded.

MongoDB left join equivalent:
```
{  
   $lookup:  
   {  
      from: <collection to join>, 
      localField: <field from the input documents>, 
      foreignField: <field from the documents of the "from" collection>,  
      as: <output array field>` 
   }
} 
```