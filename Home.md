## Explain how to render CSS style in server side.
1. In server side you could render css style directly.
   * ex: https://github.com/react-atomic/react-atomic-molecule/blob/master/src/lib/styles/mixin.js#L48

2. And for react-dom you could use renderToString and use a special flag to split normal output and react-dom.
   * Such as
```
var tmp = ReactServer.renderToString(MyApp(
    myJson 
));
console.log('<!--start-->'+tmp);
```
   * Whole code https://github.com/pmvc-theme/hello_react/blob/master/server.js