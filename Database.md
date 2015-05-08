> [Home](Home) ▸ **Database**

Your Mirage server has a database which you interact with via the *verb methods* (`get`, `post`, `put` and `del`) in your routes. You retrieve or modify data from the database, then return what you want for that route.

The API is inspired by MongoDB.

Here are the database methods available to you from within your route definitions.

<a name="createCollection" href="Database#createCollection">#</a> db.<b>createCollection</b>(<i>name</i>)

Add an empty collection named *name* to your database. Typically you won't need to do this manually, since any factories and fixtures you've defined will be created automatically when they're imported.

<a name="collection" href="Database#collection">#</a> db.<b>collection</b>

Returns the *collection* attached to the database object.

For example if you had the following data file named `/app/mirage/fixtures/contacts.js`

```js
export default [
  {id: 1, name: 'Sam'}, {id: 2, name: 'Ryan'}
];
```

then `db.contacts` would return this array.

<a name="insert" href="Database#insert">#</a> db.collection.<b>insert</b>(<i>data</i>)

Inserts *data* into the collection, where *data* is either an object or an array of objects.

<a name="find" href="Database#find">#</a> db.collection.<b>find</b>(<i>ids</i>)

Returns a single record (or array of records) from the *collection* whose id is *id* (whose ids are *ids*, an array of ids). Note *id* can be an int or a string (or array of ints or strings), but integer ids as strings (e.g. the string "1") will be treated as integers.

For example, given the above contacts in the database, `db.contacts.find(2)` would return `{id: 2, name: 'Ryan'}`, and `db.contacts.find([1, 2])` would return `[{id: 1, name: 'Sam'}, {id: 2, name: 'Ryan'}]`.

<a name="where" href="Database#where">#</a> db.collection.<b>where</b>(<i>query</i>)

Returns an array of models from *collection* that match the key-value pairs in the *query* object. *query* is a POJO.

For example, given the above contacts in the database, `db.contacts.query({name: 'Ryan'})` would return `[{id: 2, name: 'Ryan'}]`.

<a name="update" href="Database#update">#</a> db.collection.<b>update</b>(<i>attrs</i>) or db.collection.<b>update</b>(<i>target</i>, <i>attrs</i>)

Updates one or more records in *collection*. 

If *attrs* is the only arg present, updates all records in the collection according to the key-value pairs in *attrs*.

If *target* is present, restricts updates to those that match *target*. If *target* is a number or string, finds a single record whose id is *target* to update. If *target* is a POJO, queries *collection* for records that match the key-value pairs in *target*, and updates their *attrs*.

<a name="remove" href="Database#remove">#</a> db.collection.<b>remove</b>(<i>target</i>)

Removes one or more records in *collection*.

If *target* is undefined, removes all records. If *target* is a number or string, removes a single record using *target* as id. If *target* is a POJO, queries *collection* for records that match the key-value pairs in *target*, and removes them from the collection.