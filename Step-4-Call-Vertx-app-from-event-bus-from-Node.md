#### Install node

```sh
$ brew install node

```

#### Output
```sh
==> Reinstalling node
==> Downloading https://homebrew.bintray.com/bottles/node-5.3.0.el_capitan.bottle.tar.gz
Already downloaded: /Library/Caches/Homebrew/node-5.3.0.el_capitan.bottle.tar.gz
==> Pouring node-5.3.0.el_capitan.bottle.tar.gz
...
==> Summary
🍺  /usr/local/Cellar/node/5.3.0: 2827 files, 37M
v5.3.0

```

#### Verify
```sh
$ node -v

$ npm -v
3.3.12
```


#### Init project
```
$ npm init
```

#### Install http
```
$ npm install http --save
```

#### package.json
```javascript
{
  "name": "node-2-vertx",
  "version": "1.0.0",
  "description": "Call Vertx",
  "main": "run.js",
  "scripts": {
    "test": "test"
  },
  "author": "Rick Hightower",
  "license": "ISC",
  "dependencies": {
    "http": "0.0.0"
  }
}
```

#### Call vertx service via HTTP
```javascript
var http = require('http');

var options = {
  host: 'localhost',
  path: '/hello',
  port: 8080
};

callback = function(response) {
  var str = '';

  //another chunk of data has been received, so append it to `str`
  response.on('data', function (chunk) {
    str += chunk;
  });

  //the whole response has been received, so we just print it out here
  response.on('end', function () {
    console.log("FROM SERVER " + str);
  });
}

http.request(options, callback).end();


```

Use the event bus from this NPM module [vertx3 NPM module](https://www.npmjs.com/package/vertx3-eventbus-client).

#### Adding dependency for vertx event bus
```sh 
$ npm install vertx3-eventbus-client  --save
$ npm install sockjs-client  --save
```

http://vertx.io/docs/vertx-web/java/

