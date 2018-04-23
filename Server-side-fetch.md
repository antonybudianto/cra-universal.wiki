## Prerequisites
- Redux store implemented, since fetch result will be stored there and the client just need to connect the store.
- React router with [config file](https://reacttraining.com/react-router/web/example/route-config)

```js
const routes = [
  {
    path: '/',
    exact: true,
    component: HomeView
  },
  {
    path: '/feature',
    component: LoadableFeatView
  }
]
```

```js
function getInitialData (ctx, store, routes) {
  const promises = routes.filter(route => matchPath(ctx.req.url, route))
    .map(route => route.component)
    .filter(component => component.getInitialProps)
    .map(component => component.getInitialProps(ctx, store))
  return Promise.all(promises)
}
```

```jsx
function handleUniversalRender(req, res) {
  const context = {};
  store = createStore(reducer, applyMiddleware(thunk));
  const expressCtx = { req, res };
  return getInitialData(expressCtx, store, routes)
    .then(result => {
      const app = (
        <StaticRouter location={req.url} context={context}>
          <Provider store={store}>
            <App />
          </Provider>
        </StaticRouter>
      )
      return ReactDOMServer.renderToNodeStream(app);
    })
    .catch(err => {
      console.error(err)
      res.send(500)
    })
}
```

```jsx
const RouteWithSubRoutes = route => (
  <Route
    path={route.path}
    render={props => (
      // pass the sub-routes down to keep nesting
      <route.component {...props} routes={route.routes} />
    )}
  />
);
```

```jsx
<Switch>
  { routes.map((route, i) => <RouteWithSubRoutes key={i} {...route} />) }
</Switch>
```

```jsx
// return Promise
FeatureView.getInitialProps = (ctx, store) => {
  return store.dispatch(fetchNews())
}
```