> [Home](Home) ▸ **Configuration**

Your Mirage server's configuration. Setup your routes and various config options.

<a name="routes" href="Configuration#routes">#</a> <b>routes</b>

See [[HTTP Verb Methods]] for details on defining routes.

<a name="pretender" href="Configuration#pretender">#</a> this.pretender

Mirage uses [`Pretender`](https://github.com/trek/pretender) as its XHTTP interceptor. In your Mirage config, `this.pretender` refers to the actual Pretender instance, so any config options that work there will work here as well. By default, content returned is JSON stringified, so you can just return JS objects. 

Refer to [Pretender's docs](https://github.com/trek/pretender#mutating-the-body) if you want to change this or any other options on your Pretender instance.

<a name="namespace" href="Configuration#namespace">#</a> this.<b>namespace</b>

Set the base namespace used for all routes defined with `get`, `post`, `put` or `del`. For example,

```js
// app/mirage/config.js
export default function() {

  this.namespace = '/api';

  // this route will handle the URL '/api/contacts'
  this.get('/contacts', 'contacts');
};
```

<a name="timing" href="Configuration#timing">#</a> this.<b>timing</b>

Set the timing parameter of the response. Default is a 400ms delay. This parameter only applies to non-testing environments so it doesn't slow down your tests. See [Pretender's docs](https://github.com/trek/pretender#timing-parameter) for all possible values.

```js
// app/mirage/config.js
export default function() {

  this.timing = 400; // default

};
```

**Environment options**

<a name="enabled" href="Configuration#enabled">#</a> ENV['ember-cli-mirage'].<b>enabled</b>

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

To disable in development,

```js
// config/environment.js
...
if (environment === 'development') {
  ENV['ember-cli-mirage'] = {
    enabled: false
  }
}
```