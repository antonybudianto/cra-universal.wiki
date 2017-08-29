Since we're using Webpack Node Externals, our build will not include the package dependencies.

But if you'd like to whitelist some packages (make sure it's not a server package), you can list them here:
https://github.com/antonybudianto/cra-universal/blob/master/templates/server/webpack.config.js#L17