Notes from 9/15/15 brainstorm on Route Handler, Server, Controller

```js
  this.post('/contacts', function(db, request) {
    let json = JSON.parse(request.requestBody);
    let normalizedresponse = server.serializerRegistry.(json);
  })

  _defineRouteHandlerHelpers() {
    [['get'], ['post'], ['put'], ['delete', 'del'], ['patch']]
      .forEach(([verb, alias]) => {
        this[verb] = (f) => {

          standardF = this.configReader.standardize(f);

          let handler = new RouteHandler(this, verb, options);
          this.pretender[verb](path, function(request) {
            let returnVal = f(this.schema, request);
            mirageResponse = this.toMirageResponse(returnVal);
            mirageResponse = this.serialize(mirageResponse);

            return mirageResponse.toRackResponse();
          });

        };

        if (alias) { this[alias] = this[verb]; }
      });
  }
```