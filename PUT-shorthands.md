> [Home](Home) ▸ [[HTTP Verb Methods]] ▸ **PUT shorthands**

Update an object:

```js
// The type is found by singularizing the last portion of the url
this.put('/contacts/:id');
// Optionally specify the type of resource to be updated as the third param
this.put('/contacts/:id', 'user');
```