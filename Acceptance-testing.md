> [Home](Home) ▸ **Acceptance testing**

During each of your acceptance tests, a Mirage server will be instantiated, without any data. You should setup your server's data within each test. You do this via a `server` variable, which is available within your acceptance tests. `create` and `createList` are how you create data. There are some additional options available to change your server on a per-test basis.

<a name="create" href="server#create">#</a> server.<b>create</b>(<i>type</i>[, <i>attrs</i>])

<a name="createList" href="server#createList">#</a> server.<b>createList</b>(<i>type</i>, <i>amount</i>[, <i>attrs</i>])

<a name="timing" href="server#timing">#</a> server.<b>timing</b>(<i>time</i>)
