> [Home](Home) ▸ **Configuration**

Your Mirage server's configuration. Setup your routes and various config options.

**routes**

See [[HTTP Verb Methods]] for details on defining routes.

**options**

There's some default configuration for your Mirage server which can all be customized. `this.pretender` in your `/mirage/config.js` file refers to the actual [`Pretender`](https://github.com/trek/pretender) instance, so any config options that work there will work here as well.

**prepareBody**

By default, content returned is JSON stringified, so you can just return JS objects. Refer to [Pretender's docs](https://github.com/trek/pretender#mutating-the-body) if you want to change this.

**namespace**

Set the base namespace used for all routes defined with `get`, `post`, `put` or `del`. For example,

```js
// app/mirage/config.js
export default function() {

  this.namespace = '/api';

  // this route will handle the URL '/api/contacts'
  this.get('/contacts', 'contacts');
};
```

**timing**

Set the timing parameter of the response. Default is a 400ms delay. This parameter only applies to non-testing environments so it doesn't slow down your tests. See [Pretender's docs](https://github.com/trek/pretender#timing-parameter) for all possible values.

```js
// app/mirage/config.js
export default function() {

  this.timing = 400; // default

};
```

**Environment options**

*enabled*

By default, your Mirage server will run in test mode, and in development mode as long as the `--proxy` option isn't passed. To change this default behavior, set `enabled` to either true or false in your ENV config.

For example, to enable in production (e.g. to share a working prototype before your server is ready):

```js
// config/environment.js
...
if (environment === 'production') {
  ENV['ember-cli-mirage'] = {
    enabled: true
  }
}
```

or to disable in development

```js
// config/environment.js
...
if (environment === 'development') {
  ENV['ember-cli-mirage'] = {
    enabled: false
  }
}
```