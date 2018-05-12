## Introduction
> :warning: WIP Feature, will publish a convenient package soon

One advantage being an SSR app is the ability to fetch from server instead of client. Imagine you want to fetch the article on the server so that the Googlebots/crawlers able to crawl and index your page.
It's good for pages which are best rendered on server.

## Prerequisites
- Redux store implemented, read [here](https://github.com/antonybudianto/cra-universal/wiki/Integrate-Redux)
- React router with [config file](https://reacttraining.com/react-router/web/example/route-config)
- Fetch method should be isomorphic, see [isomorphic-fetch](https://github.com/matthew-andrews/isomorphic-fetch) or [axios](https://github.com/axios/axios)

```js
// src/routes/index.js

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
];

export default routes;
```

```js
// server/app.js

function getInitialData (ctx, store, routes) {
  const promises = routes.filter(route => matchPath(ctx.req.url, route))
    .map(route => route.component)
    .filter(component => component.getInitialProps)
    .map(component => component.getInitialProps(ctx, store))
  return Promise.all(promises)
}
```

```jsx
// server/app.js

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
// src/App.js (or somewhere you want to render the init route)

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
/**
  ctx -> (req, res)
  @returns {Promise}
**/
FeatureView.getInitialProps = (ctx, store) => {
  return store.dispatch(fetchNews())
}
```

## Code sample
> coming soon