> [Home](Home) ▸ [[HTTP Verb methods]] ▸ **HTTP Verb function handler**

If you pass a function handler in as the second param of `get`, `post`, `put` or `del`, you can manually interact with your database and return specific data in your response.

```js
this.get('/contacts', function(db, request) {
  // do work, return data
});
```

The handler takes two parameters, *db*, your Mirage server's db, and *request*, which is the Pretender request object (which is the XMLHttpRequest instance that initiated the request, plus some additional data like `params`).

Consult the [database's API](Database) for how to interact with the db, or check out some examples:

```js
/*
  Return a collection
*/
this.get('/contacts', function(db) {
  var contacts = db.contacts;
  return {
    contacts: contacts
  }:
});

/*
  Return a collection with related models
*/
this.get('/contacts', function(db) {
  var contacts = db.contacts;
  var addresses = db.addresses;

  // But we only want the related addresses, so...
  var contactIds = contacts
    .map(function(contact) {return contact.id});
  var relatedAddresses = addresses
    .filter(function(addr) {return contactIds.indexOf(addr.contact_id) > -1; });

  return {
    contacts: contacts,
    addresses: relatedAddresses
  }:
});

/*
  Return multiple collections.
*/
this.get('/', function(db, request) {
  var photos = db.photos;
  var articles = db.articles;

  return {
    photos: photos,
    articles: articles
  }:
});

/*
  Return a single object
*/
this.get('/contacts/:id', function(db, request) {
  var contactId = request.params.id;
  var contact = db.contacts.find(contactId);

  return {
    contact: contact
  };
});

/*
  Return a single object with related models
*/
this.get('/contacts/:id', function(db, request) {
  var contactId = request.params.id;
  var contact = db.contacts.find(contactId);
  var addresses = db.addresses.filterBy('contact_id', contactId);

  return {
    contact: contact,
    addresses: addresses
  };
});

/*
  Create a new object
*/
this.post('/contacts', function(db, request) {
  var attrs = JSON.parse(request.requestBody);
  var newContact = db.contacts.insert(attrs); // gets an id

  return {
    contact: newContact
  };
});

/*
  Update an object in the db.
*/
this.put('/contacts/:id', function(db, request) {
  var id = +request.params.id;
  var attrs = JSON.parse(request.requestBody);

  db.contacts.update(id, attrs);
  return {
    contact: attrs
  };
});

/*
  Remove a single object
*/
this.del('/contacts/:id', function(db, request) {
  var contactId = request.params.id;

  db.contacts.remove(contactId);

  return {};
});

/*
  Remove a single object + related models
*/
this.del('/contacts/:id', function(db, request) {
  var contactId = request.params.id;

  db.contacts.remove(contactId);
  db.addresses.remove({contact_id: contactId});

  return {};
});
```

### Dynamic status codes and HTTP headers

You can also customize the response code and HTTP headers by using the `Mirage.Response` object. Be sure to import `Mirage` into your `/mirage/config.js` file, and use the following:

```js
// mirage/config.js
import Mirage from 'ember-cli-mirage';

export default function() {

  this.get('/blah', function() {
    return new Mirage.Response(202, {some: 'header'}, {some: 'data'});
  });

}
```