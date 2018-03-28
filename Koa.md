# koa

## 自己設計一個類似 Koa 的框架 -- MyKoa

檔案: MyKoa.js

```js

var app = {
  ctx: { port: 3000, name: 'myapp' },
  jobList: []
}

app.use = function (job) {
  app.jobList.push(job)
}

app.run = function () {
  for (let job of app.jobList) {
    job(app.ctx) // 1. showCtx(app.ctx)  2. hello(app.ctx)
  }
}

function showCtx(ctx) {
  console.log('%j', ctx)
}

function hello(ctx) {
  console.log('hello!')
}

app.use(showCtx)
app.use(hello)

app.run()
```

執行結果

```
$ node myKoa
{"port":3000,"name":"myapp"}
hello!
```
