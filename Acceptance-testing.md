> [Home](Home) ▸ **Acceptance testing**

During each of your acceptance tests, a Mirage server will be instantiated using the config and routes defined in `/mirage/config.js`. However, any data you may have specified under `/mirage/fixtures` will not be added to Mirage's database. This is because your tests should be atomic, and not rely on state defined elsewhere.

> Note: For now, since factory relationships haven't landed yet, if you prefer to just use fixtures in your tests, delete the /mirage/factories directory. The fixtures under /mirage/fixtures will then load during testing, and you can use those as a starting point, and modify your db data via server.db in your tests. Once factories are fleshed out, this will most likely be discouraged.

Instead, to get data into your tests, you'll define factories. That way, each test can create the data it needs (i.e. it can set up the "server state" it expects), and then assert against that data. View the [[Factories]] guides for the full factory API.

Once you've defined factories, use `server.create` and `server.createList` to create data. There are also some additional methods defined below.

<a name="create" href="Acceptance-testing#create">#</a> server.<b>create</b>(<i>type</i> [, <i>attrs</i>])

Create a JSON model of type *type*, add it to the database (assigning it an id), and return the object.

```js
test("I can view a contact's details", function() {
  var john = server.create('contact');

  visit('/contacts/' + john.id);

  andThen(function() {
    equal( find('p').text(), john.name );
  });
});
```

Any *attrs* passed in will override those from the factory.

```js
test("I can view the contact", function() {
  var john = server.create('contact');
  var sam = server.create('contact', {name: 'Sam'});

  visit('/contacts');

  andThen(function() {
    equal( find('li').length, 2 );
    equal( find('li:last').text(), 'Sam' );
  });
});
```
<a name="createList" href="Acceptance-testing#createList">#</a> server.<b>createList</b>(<i>type</i>, <i>amount</i>[, <i>attrs</i>])

Create *amount* JSON models of type *type*. *amount* is an integer. Any *attrs* passed in will override those of the specified factory.

```js
test("I can view the contacts", function() {
  var contacts = server.createList('contact', 3);

  visit('/');

  andThen(function() {
    equal(currentRouteName(), 'index');
    equal( find('li').length, 3 );
    equal( find('li:first').text(), contacts[0].name );
  });
});
```

<a name="timing" href="Acceptance-testing#timing">#</a> server.<b>timing</b>(<i>milliseconds</i>)

Set the response time for your responses. By default, the timing parameter on your Mirage server is set to 0 for each test, regardless of what's set in your config. This is so your tests run faster. Use this method to set the timing on a per-test basis, for example to test how your UI responds when a server request is taking a long time.

The new server timing is only in effect for the life of this test.

```js
test('it shows a loading message when the response is more than 5 seconds', function() {
   server.createList('post', 10);
   server.timing = 1000;

   visit('/posts');

   andThen(function() {
     ok( find('.timeout').text().match('The server seems slow. Try again?') );
   });
});
```

<a name="verb" href="Acceptance-testing#verb">#</a> server.<b><i>verb</i></b>

This lets you define a new Mirage route from within your test. *verb* is either get, post, put or del, and the API is identical to the [[HTTP Verb methods]] you use from your main config.

In general, all your Mirage routes will be defined in `/mirage/config.js`, but there are times where you may want to alter a route from within a test, e.g. to test how your UI responds to an error.

The new route definition is only in effect for the life of this test.

```js
test("An error message shows when the server responds with a 404", function() {
  server.post('/contacts', { error: 'text cannot be blank' }, 404);

  visit('/');
  fillIn('input', '');
  click('a:contains(Save)');

  andThen(function() {
    ok( find('.error').text().match('There was an error.') );
  });
});
```