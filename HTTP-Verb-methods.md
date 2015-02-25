> [Home](Home) ▸ **HTTP Verb methods**

The four verb methods (`get`, `post`, `put` and `del`) are the primary way you define routes and interact with your store. There are many shorthands available to make your server definition more succinct, and ideally most of your config will use them.

 - [[GET shorthands]]
 - [[POST shorthands]]
 - [[PUT shorthands]]
 - [[DELETE shorthands]]

You can always fall back to a function and manipulate the data in the store however you need to via the [store's api](Store).

 - [[HTTP Verb function handler]]

Here's the full definition:

```js
this.verb(path, handler[, responseCode]);
```
where *verb* is `get`, `put`, `post`, or `delete`, and

- **path**: string. The URL you're defining, e.g. `/api/contacts` (or `/contacts` if `namespace` is defined).
- **handler**: function or shorthand.

    As a function, takes two parameters, *store*, your Pretender server's store, and *request*, which is the Pretender request object. Return the data you want as plain JS - it will be stringified and sent as the response body to your request.

    As a shorthand, either a string, an array or undefined. Consult [the shorthand docs](#verb-shorthands) for the various shorthand definitions.
- **responseCode**: number. optional. The response code of the request.
