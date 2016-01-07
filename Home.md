Welcome to the noradle-nodejs-client wiki!

尽量模仿 node.js 原生 http 模块
```javascript
var req = noradle.request({
  x$dbu : "...",
  x$prog : "...",
  headers : {
    ...
  },
  db: {
   ...
  }
});
req.setHeader(...)
req.write(...);
...
req.end(cb(response){...});
```

* options.db 相当于 http host，指示目标 db 是哪个
* pathname 相当于是 x$dbu.x$prog
