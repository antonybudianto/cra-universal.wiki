Here are some deployment service you can try:

### [Now by Zeit](https://zeit.co/now)
- Build your app using `cra-universal build`
- Remove npm `build` script 
- and update your npm `start` script to `node build/bundle.js`
- Run command `now` inside `./dist`

___

### [Firebase by Google](https://firebase.google.com)
https://medium.com/@antonybudianto/server-side-rendering-with-react-and-firebase-functions-cd67fdb2b605
- Update your rewrite 
  ```json
  {
    "source": "**",
    "function": "app"
  }
  ```
- Update your `webpack.config.js`
  ```js
  module.exports = {
  // For Firebase function/package bundle
  entry: './src/app.js', // Initially, it's ./src/index.js
  ```
- Update your `index.js`
  ```js
  const functions = require('firebase-functions');

  // Copy your `dist` into here and rename it into `server`
  const app = require('./server/build/bundle');

  exports.app = functions.https.onRequest(app);
  ```
- Add your server dependencies into your function `package.json`