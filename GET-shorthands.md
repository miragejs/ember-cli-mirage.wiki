> [Home](Home) ▸ [[HTTP Verb Methods]] ▸ **GET shorthands**

Return a single collection:

```js
// Finds type by singularizing last portion of url
this.get('/contacts');

// Optionally specify the collection as the third param
this.get('/contacts', 'users');
```

Return multiple collections:

```js
// Note this is everything you have in your database for these models
this.get('/', ['photos', 'articles']);
```

Return a single model:

```js
// Finds type by singularizing last portion of url before id
this.get('/contacts/:id');
// Optionally specify type as third param
this.get('/contacts/:id', 'user');
```

Return a single object with related models:

```js
// Make sure you put the owning (singular) model first. Finds `contact`
// by `id`, then finds all `addresses` where `contact_id` matches.
this.get('/contacts/:id', ['contact', 'addresses']);
```