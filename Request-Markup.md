`rest.nvim` uses a very simple request markup similar to YAML where keys and values are separated by colons

Example:
```
url: https://github.com
```

Lines that are comments must start with `#`

## List of implemented keys

| Key     | Description                  | Default  |
|---------|------------------------------|----------|
| url     | URL to request               | None     |
| method  | HTTP method to use           | GET      |
| version | HTTP version to use          | HTTP/1.1 |
| header  | Sets a header value          | N/A      |
| body    | Sets the body of the request | None     |