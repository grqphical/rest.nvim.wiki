`rest.nvim` has many different configuration options

In order to apply these options you must call `rest.setup()` with your configuration passed in as a table

Example:
```lua
require("rest").setup{
    default = {
        headers = { "Authorization: Bearer MYTOKEN" },
    },
    request_template = "url: https://httpbin.org/get"
}
```

## Configuration Options

### `default`
`default.headers` - `array` Headers to include in all requests. Format should be key: value

`default.method` - `string` HTTP method to use by default in all requests. Defaults to `GET`

`default.version` - `string` HTTP method to use by default in all requests. Defaults to HTTP/1.1

`default.body` - `string` Default body contents for all requests

### Other Configurations

`request_template` - `string` Any string set here will be set as the request buffer's contents by default