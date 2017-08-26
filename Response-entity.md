Response object (interface which includes in @Controller.<method> decorated methods), with which you can to process response from your server

**Available methods**:

```js
response.entry;                           // raw response from http.Server
response.type(contentType);               // set the content type of the response. If you don't set content-type, it's been default - text/html
response.redirect(url)                    // redirect the client to url
response.send(body, status)               // set the response body and finish the response (like res.end() in raw http.Response)
response.sendStatus(status)               // set a clean response body and finish the response with expected status
response.cookie(name, value, expire?)     // set a cookie with name, value and (if required) expired time
response.clearCookie(name)                // clean the cookie with expected name in next request
response.sendFile(filePath, errCallback?) // send file in response
```

Class Response, with which you can send a response to client
