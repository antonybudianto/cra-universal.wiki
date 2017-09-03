## Init
```sh
cra-universal init
```

It will copy `./templates/server` into the current directory (it should be CRA client root)

## Build
```sh
cra-universal build
```

This will run `npm run build` on both CRA client and server and then combine them into `./dist` folder. Make sure your `build` npm script is still there