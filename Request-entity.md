Request object (interface which includes in @Controller.<method> decorated methods), with which you can to process requests

**Available methods**:

```js
request.entry;        // raw request from http.Server
request.body;         // request body, that was parsed from POST, PUT or DELETE request 
request.url;          // request url with raw query and search params
request.headers       // request headers
request.cookies,      // request cookies (Object)
request.query,        // query - request query, for example: string "/?name=Alex" from url will be {"name": "Alex"}
request.method        // request method, "GET" for example
request.protocol      // server protocol, "http" for example
request.accepts(type) // get the Accept header from input list.
request.params        // url parameters for example, if you create endpoint with url: "/user/:id/" and client request url will be "/user/123135", you takes a Map with parameter id=123135. You can get this parameter: let id = req.params.get("id"); // 123135
```