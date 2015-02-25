> [Home](Home) ▸ [[HTTP Verb Methods]] ▸ **POST shorthands**

Create a new object:

```js
// The type is found by singularizing the last portion of the url
this.post('/contacts');
// Optionally specify the type of resource to be created as the third param
this.post('/contacts', 'user');
```