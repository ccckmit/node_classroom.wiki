## MongoDB Server

```
PS D:\montana\mymongo> mongod --dbpath db
2018-03-25T19:26:42.341-0700 I CONTROL  [initandlisten] MongoDB starting : pid=10004 port=27017 dbpath=db 64-bit host=DESKTOP-96FRN6B
2018-03-25T19:26:42.341-0700 I CONTROL  [initandlisten] targetMinOS: Windows 7/Windows Server 2008 R2
2018-03-25T19:26:42.343-0700 I CONTROL  
```

## Mongo Client

```
PS D:\montana> mongo mytest
MongoDB shell version v3.4.10
connecting to: mongodb://127.0.0.1:27017/mytest
MongoDB server version: 3.4.10
Server has startup warnings:
2018-03-25T19:26:43.368-0700 I CONTROL  [initandlisten]
2018-03-25T19:26:43.369-0700 I CONTROL  [initandlisten] ** WARNING: Access control is not enabled for the database.
2018-03-25T19:26:43.370-0700 I CONTROL  [initandlisten] **          Read and write access to data and configuration is unrestricted.
2018-03-25T19:26:43.370-0700 I CONTROL  [initandlisten]
> show dbs
admin  0.000GB
local  0.000GB
> db.user.find({})
> db.user.insert({name: 'ccc', password: '123'})
WriteResult({ "nInserted" : 1 })
> db.user.find({})
{ "_id" : ObjectId("5ab85c2142ba8b2f859a05ca"), "name" : "ccc", "password" : "123" }
> db.user.insert({name: 'snoopy', password: '321'})
WriteResult({ "nInserted" : 1 })
> db.user.find({})
{ "_id" : ObjectId("5ab85c2142ba8b2f859a05ca"), "name" : "ccc", "password" : "123" }
{ "_id" : ObjectId("5ab85d9442ba8b2f859a05cb"), "name" : "snoopy", "password" : "321" }
> db.user.find({name:'snoopy'})
{ "_id" : ObjectId("5ab85d9442ba8b2f859a05cb"), "name" : "snoopy", "password" : "321" }
> db.user.createIndex({name: 1})
{
        "createdCollectionAutomatically" : false,
        "numIndexesBefore" : 1,
        "numIndexesAfter" : 2,
        "ok" : 1
}
> db.documents.find()
{ "_id" : ObjectId("5ab860fd930c9119647060a7"), "a" : 1 }
{ "_id" : ObjectId("5ab860fd930c9119647060a8"), "a" : 2 }
{ "_id" : ObjectId("5ab860fd930c9119647060a9"), "a" : 3 }
> show collection
2018-03-26T10:57:06.825+0800 E QUERY    [thread1] Error: don't know how to show [collection] :2018-03-26T10:57:06.825+0800 E QUERY    [thread1] Error: don't know how to
show [collection] :
shellHelper.show@src/mongo/shell/utils.js:918:11
shellHelper@src/mongo/shell/utils.js:671:15
@(shellhelp2):1:1
> show collections
documents
user
> show collections
documents
user
```

開另一個資料庫

```
PS D:\montana> mongo mytest2
MongoDB shell version v3.4.10
connecting to: mongodb://127.0.0.1:27017/mytest2
MongoDB server version: 3.4.10
Server has startup warnings:
2018-03-25T19:26:43.368-0700 I CONTROL  [initandlisten]
2018-03-25T19:26:43.369-0700 I CONTROL  [initandlisten] ** WARNING: Access control is not enabled for the database.
2018-03-25T19:26:43.370-0700 I CONTROL  [initandlisten] **          Read and write access to data and configuration is unrestricted.
2018-03-25T19:26:43.370-0700 I CONTROL  [initandlisten]
> show dbs
admin   0.000GB
local   0.000GB
mytest  0.000GB
> db.person.insert({ name: 'garfield', email: 'garfield@gmail.com'})
WriteResult({ "nInserted" : 1 })
> show dbs
admin    0.000GB
local    0.000GB
mytest   0.000GB
mytest2  0.000GB
> use mytest
switched to db mytest
> show collections
documents
user
> use mytest2
switched to db mytest2
> show collections
person
```

## Test Node Mongodb Driver 

```

Id CommandLine
  -- -----------
   1 cd mymongo
   2 ls
   3 node .\mongodbTest.js
   4 node .\mongodbTest.js
   5 node .\mongodbTest.js
   6 node .\asyncMongodbTest.js
   7 node .\readFileSyncTest.js package.json
   8 node .\readFileTest.js package.json
   9 node .\myReadFileTest.js
  10 node .\myReadFileTest.js package.json
  11 node .\myReadFileTest.js package.json
  12 node .\asyncReadFileTest.js
  13 node .\asyncReadFileTest.js
  14 node .\asyncReadFileTest.js
  15 node .\asyncReadFileTest.js
  16 node .\asyncReadFileTest.js
  17 node .\asyncReadFileTest.js
  18 node .\asyncReadFileTest.js
  19 node .\asyncReadFileTest.js
  20 node .\asyncReadFileTest.js
  21 npm i mz --save
  22 npm i mz --save
  23 node .\asyncReadFileTest.js
  24 node .\asyncReadFileTest.js
  25 node .\asyncMongodbTest.js
  26 node .\asyncMongodbTest.js
  27 node .\asyncMongodbTest.js
  28 node .\asyncMongodbTest.js
  29 node .\asyncMongodbTest.js
  30 node .\asyncMongodbTest.js
  31 node .\asyncMongodbTest.js
  32 node .\asyncMongodbTest.js
  33 node .\asyncMongodbTest.js


```