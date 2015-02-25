> [Home](Home) ▸ [[HTTP Verb methods]] ▸ **HTTP Verb function handler**

If you pass a function handler in as the second param of `get`, `post`, `put` or `del`, you can manually interact with your store and return specific data in your response.

```js
this.get('/contacts', function(store, request) {
  // do work, return data
});
```

The handler takes two parameters, *store*, your Pretender server's store, and *request*, which is the Pretender request object (which is the XMLHttpRequest instance that initiated the request, plus some additional data like `params`).

Consult the [store's API](Store) for how to interact with the store, or check out some examples:

```js
/*
  Return a collection
*/
this.get('/contacts', function(store) {
  var contacts = store.findAll('contact');
  return {
    contacts: contacts
  }:
});

/*
  Return a collection with related models
*/
this.get('/contacts', function(store) {
  var contacts = store.findAll('contact');
  var addresses = store.findAll('address');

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
this.get('/', function(store, request) {
  var photos = store.findAll('photo');
  var articles = store.findAll('article');

  return {
    photos: photos,
    articles: articles
  }:
});

/*
  Return a single object
*/
this.get('/contacts/:id', function(store, request) {
  var contactId = request.params.id;
  var contact = store.find('contact', contactId);

  return {
    contact: contact
  };
});

/*
  Return a single object with related models
*/
this.get('/contacts/:id', function(store, request) {
  var contactId = request.params.id;
  var contact = store.find('contact', contactId);
  var addresses = store.findAll('address')
    .filterBy('contact_id', contactId);

  return {
    contact: contact,
    addresses: addresses
  };
});

/*
  Create a new object
*/
this.post('/contacts', function(store, request) {
  var attrs = JSON.parse(request.requestBody);
  var newContact = store.push('contact', attrs); // gets an id

  return {
    contact: newContact
  };
});

/*
  Update an object in the store.
*/
this.put('/contacts/:id', function(store, request) {
  var id = request.params.id;
  var attrs = JSON.parse(request.requestBody);
  attrs.id = +id;

  store.push('contact', attrs);
  return {
    contact: attrs
  };
});

/*
  Remove a single object
*/
this.del('/contacts/:id', function(store, request) {
  var contactId = request.params.id;

  store.remove('contact', contactId);

  return {};
});

/*
  Remove a single object + related models
*/
this.del('/contacts/:id', function(store, request) {
  var contactId = request.params.id;

  store.remove('contact', contactId);
  store.removeQuery('address', {contact_id: contactId});

  return {};
});