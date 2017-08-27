You can share the code or modules between client and server, as long as they're **universal** (they don't depend on platform)

Please note that since the `/server` is inside the client (CRA), server code can import modules installed from both client and server package.json, while client cannot import modules installed by the server (it makes sense anyway, server packages won't be compatible for client).

For more information: https://nodejs.org/api/modules.html#modules_loading_from_node_modules_folders