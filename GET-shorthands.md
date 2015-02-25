> [Home](Home) ▸ [[HTTP Verb Methods]] ▸ **GET shorthands**

```js
/*
  Return a single collection
*/
// Finds type by singularizing last portion of url
this.get('/contacts');

// Optionally specify the collection as the third param
this.get('/contacts', 'users');

/*
  Return multiple collections
*/
// Note this is everything you have in your store for these models
this.get('/', ['photos', 'articles']);

/*
  Return a single model
*/
// Finds type by singularizing last portion of url before id
this.get('/contacts/:id');
// Optionally specify type as third param
this.get('/contacts/:id', 'user');

/*
  Return a single object with related models
*/
// Make sure you put the owning (singular) model first. Finds `contact`
// by `id`, then finds all `addresses` where `contact_id` matches.
this.get('/contacts/:id', ['contact', 'addresses']);
```