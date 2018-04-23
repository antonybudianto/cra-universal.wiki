```js
function getInitialData (ctx, store, routes) {
  const promises = routes.filter(route => matchPath(ctx.req.url, route))
    .map(route => route.component)
    .filter(component => component.getInitialProps)
    .map(component => component.getInitialProps(ctx, store))
  return Promise.all(promises)
}
```