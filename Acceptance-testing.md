> [Home](Home) ▸ **Acceptance testing**

During each of your acceptance tests, a Mirage server will be instantiated, without any data. You should setup your server's data within each test. You do this via a `server` variable, which is available within your acceptance tests. `create` and `createList` are how you create data. There are some additional options available to change your server on a per-test basis.

<a name="create" href="server#create">#</a> server.<b>create</b>(<i>type</i>[, <i>attrs</i>])

<a name="createList" href="server#createList">#</a> server.<b>createList</b>(<i>type</i>, <i>amount</i>[, <i>attrs</i>])

<a name="timing" href="server#timing">#</a> server.<b>timing</b>(<i>milliseconds</i>)

Set the response time for your responses. By default, the timing parameter on your Mirage server is set to 0 for each test, regardless of what's set in your config. This is so your tests run faster. Use this to set the timing on a per-test basis, for example to test how your UI responds when a server request is taking a long time.