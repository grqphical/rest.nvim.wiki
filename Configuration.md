`rest.nvim` has many different configuration options

In order to apply these options you must call `rest.setup()` with your configuration passed in as a table

Example:
```lua
require("rest").setup{
    default_headers = {
        "Authorization: Bearer MYTOKEN",
    }
}
```

## Configuration Options

`default_headers` - `array` Headers to include in all requests. Format should be key: value

`default_method` - `string` HTTP method to use by default in all requests. Defaults to `GET`

`default_version` - `string` HTTP method to use by default in all requests. Defaults to HTTP/1.1

`default_body` - `string` Default body contents for all requests

`request_template` - `string` Any string set here will be set as the request buffer's contents by default