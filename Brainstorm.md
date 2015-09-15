Notes from 9/15/15 brainstorm on Route Handler, Server, Controller, ConfigReader

```js
  ConfigReader {
    constructor(server) {
      this.server = server;
    }

    // this.post('/contacts');
    read2(path, x) {  
      if (x === undefined) {
        let type = this._getTypeFromPath(path);
        let serializer = this.server.serializerRegistry.serializerFor(type);
        
        return function(schema, request) {
          let json = JSON.parse(request.body);
          let jsonApiDoc = serializer.normalize(json);
          let params = something(jsonApiDoc);

          return schema[type].create(params);
        }
      }
    }

    // this.get('/contacts', f())
    // this.get('/contacts', {errors: []});
    // this.get('/contacts');
    read(path, x) {  
      if (typeof x === 'function') {
        return x;

      } else if (typeof x === 'object') {
        return function() { return x; };

      } else if (x === undefined) {
        let type = this._getTypeFromPath(path);
        return function(schema, request) {
          return schema[type].all();
        };
      }
    }
  }

```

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

Encapsulate this logic in RouteHandler:

```js
  _defineRouteHandlerHelpers() {
    [['get'], ['post'], ['put'], ['delete', 'del'], ['patch']]
      .forEach(([verb, alias]) => {
        this[verb] = (path, f) => {

          standardF = this.configReader.read(path, f);

          let handler = new RouteHandler(this, verb, options);
          this.pretender[verb](path, handler.handle.bind(handler));
            // return handler.handle(request);
            // let returnVal = f(this.schema, request);
            // mirageResponse = this.toMirageResponse(returnVal);
            // mirageResponse = this.serialize(mirageResponse);

            // return mirageResponse.toRackResponse();
          // });

        };

        if (alias) { this[alias] = this[verb]; }
      });
  }
```