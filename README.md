# httpfromtcp

A small HTTP/1.1 server in Go built directly on TCP sockets. It does not import `net/http`; the request parser, response writer and router are hand-written.

## What it does

- Accepts TCP connections and parses the request line, headers and a body sized by `Content-Length`.
- Routes by exact path to handler functions.
- Writes a status line, headers and body back, then closes the connection.
- Status codes it can write: 200, 400, 404, 500.

## How it works

- `internal/request` is an incremental parser with a state machine. `RequestFromReader` reads into a 1 KiB buffer that grows when full, calls `parse` after each read, and keeps unconsumed bytes for the next round. A request split across many reads parses the same as one that arrives whole.
- The request line check rejects lowercase or unknown methods (GET, POST, PUT, DELETE), targets that do not start with `/`, wrong part counts and any version other than HTTP/1.1.
- `internal/headers` parses one `key: value` line at a time, lowercases keys, rejects spaces and some special characters in names, and joins repeated headers with a comma.
- `internal/server` listens on a TCP port and starts one goroutine per connection. `Mux` is a map from path to handler, where a handler is `func(io.Writer, *request.Request)`.
- `internal/response` writes the status line, default headers (`content-type`, `connection: close`, `content-length`) and body.

## Running it

```bash
go run ./cmd/httpserver     # serves "/" on port 42069
curl -i http://localhost:42069/
```

The other two commands are debugging tools:

```bash
go run ./cmd/tcplistener    # prints the parsed request line, headers and body of each request
go run ./cmd/upsender       # reads lines from stdin and sends them as UDP datagrams to localhost:42069
```

`upsender` sends UDP while the listener is TCP, so it is a leftover from an earlier exercise and does not talk to them.

## Tests

```bash
go test ./...
```

Tests use `testify`. The request tests feed the parser through a `chunkReader` that returns a few bytes per `Read`, so partial reads are exercised. Headers are tested separately.

Current state: the headers test passes and `TestRequestLineParse` fails. The "body shorter than Content-Length" case expects an error, but the parser returns the request without one when the connection closes early.

## Status

Works for simple routing of GET and POST requests. Known gaps:

- A request for a path with no registered handler gets a 404 written, then the code goes on to call the missing handler, which panics. Only `/` is registered, so this is easy to hit.
- Malformed requests call `log.Fatalln` inside the connection handler, which stops the whole server.
- No chunked transfer encoding, no keep-alive, no query string handling.
- `Close` only stops accepting work. It does not close the listener.
