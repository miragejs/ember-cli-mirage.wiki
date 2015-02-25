> [Home](Home) ▸ [[HTTP Verb Methods]] ▸ **GET shorthands**

Remove a single object:

```js
// The type is found by singularizing the last portion of the url.
this.del('/contacts/:id')
// Optionally specify the type of resource to be deleted as the third param
this.del('/contacts/:id', 'user')
```

Remove a single object + related models:

```js
// Make sure you put the owning (singular) model first. Deletes `contact`
// that matches `id`, then deletes all `addresses` where `contact_id`
// matches `id`.
this.del('/contacts/:id', ['contact', 'addresses']);
```