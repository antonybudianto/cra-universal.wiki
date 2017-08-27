This is how you integrate [React Router](https://github.com/ReactTraining/react-router) into server side rendering:

```js
// server/src/app.js

const app = createReactAppExpress({
  clientBuildPath,
  universalRender: handleUniversalRender
});

function handleUniversalRender(req, res) {
  const context = {};
  const markup = renderToString(
    <StaticRouter location={req.url} context={context}>
      <App />
    </StaticRouter>
  );

  if (context.url) {
    res.redirect(301, context.url);
    return null;
  }

  return markup;
}
```

**Note:** Make sure `App.js` didn't render `BrowserRouter`, and wrap `BrowserRouter` on `src/index.js`

```js
// src/index.js

render(
  <BrowserRouter>
    <App />
  </BrowserRouter>,
  document.getElementById('root')
);
```