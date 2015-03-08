> [Home](Home) ▸ **Configuration**

Your Mirage server's configuration. Setup your routes and various config options.

**routes**

See [[HTTP Verb Methods]] for details on defining routes.

**options**

There's some default configuration for your Pretender server which can all be customized. `this.pretender` in your `/pretender/config.js` file refers to the actual [`Pretender`](https://github.com/trek/pretender) instance, so any config options that work there will work here as well.

**prepareBody**

By default, content returned is JSON stringified, so you can just return JS objects. Refer to [Pretender's docs](https://github.com/trek/pretender#mutating-the-body) if you want to change this.

**namespace**

Set the base namespace used for all routes defined with `get`, `post`, `put` or `del`. For example,

```js
// app/pretender/config.js
export default function() {

  this.namespace = '/api';

  // this route will handle the URL '/api/contacts'
  this.get('/contacts', 'contacts');
};
```

**timing**

Set the timing parameter of the response. Default is a 400ms delay. This parameter only applies to non-testing environments so it doesn't slow down your tests. See [Pretender's docs](https://github.com/trek/pretender#timing-parameter) for all possible values.

```js
// app/pretender/config.js
export default function() {

  this.timing = 400; // default

};
```

**Environment options**

*force*

By default, your Pretender server will run in test mode, and in development mode as long as the `--proxy` option isn't passed. You can force your server to run in other environments (e.g. production) with an ENV var:

```js
// config/environment.js
...
ENV['ember-pretenderify'] = {
  force: true
}
```

This is useful to be able to share a working prototype (built with `--environment production`) before a server is ready, for instance.
