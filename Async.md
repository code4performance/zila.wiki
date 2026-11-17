# Async

Programs that wait — for time, a file, a network peer — should not freeze while they wait. In Zila Lang `await` is the one place where a task gives up the processor so another can run. Everything here is compiled natively and needs the Windows target.

<a id="basics" name="basics"></a>

## async and await

An `async func` starts running as soon as you call it and returns a `Future<T>` at once. `await` waits for the future and gives you its value, without blocking the other tasks.

```zila
async func double(n: int) -> int
    await sleep(100)
    return n * 2
end

func main()
    let a = double(1)          // starts now
    let b = double(2)          // starts now, too
    print(await a + await b)   // about 100 ms in total, not 200
end
```

Rules to remember:

- `await` is allowed in **any** function, method, lambda or `defer`red call, and in `main`. It suspends only the current task: the function that contains it does not continue, and neither does its caller, until the future is done. Every wait is still written as `await`; nothing waits silently.

- `async func` is the short form for “run this call as its own task and give me a `Future<T>`”. A function does not need `async` to contain `await`.

- `await` is an error (the compiler says so) in a `drop` method and in a function called from C (`#[export]`, or an `extern` callback such as a window procedure). Only a direct `await` is detected; from callbacks, `send` on a channel instead.

- A future can be awaited **once**. Awaiting it again stops the program with `future already awaited`.

- An `async func` cannot take `ref` parameters: a task may outlive the caller, and a `ref` cannot escape the call. Pass values or a channel.

- `await` does not create futures; it only waits for them. A future you never await still runs, and its result is released when nothing refers to it any more.

Two ways to fetch several things:

```zila
// one after another: the lambda awaits, so map waits for each call
let a = list.map(ids, func(i) await fetch(i) end)

// all at once: start every call, then collect (fetch is an async func)
let b = await all(list.map(ids, fetch))
```

Caveats: two tasks can be inside the same function at once, so globals touched across an `await` are shared; a callback or `drop` method cannot await.

<a id="errors" name="errors"></a>

## Errors

An async function can fail like any other: end its signature with `or error`. The future then holds a `T or error`, so `try`, `match` and `??` work on the awaited value.

```zila
async func parse(s: text) -> int or error
    if s == "bad"
        return error("cannot parse '{s}'")
    end
    return s.len
end

func main() -> error
    let n = try await parse("abcd")           // 4, or return the error
    match await parse("bad")
        ok(v)  -> print("parsed {v}")
        err(e) -> print("failed: {e.message}")
    end
    return
end
```

<a id="timers" name="timers"></a>

## Timers and waiting for several things

**sleep(ms)**  

A future that completes after at least `ms` milliseconds: `await sleep(100)`. Many sleeps overlap; three 100 ms sleeps take about 100 ms.

**timeout(ms, future)**  

A future that gives the awaited value, or an error saying it timed out. If the original future can already fail, you still get a single `T or error`. The task behind a future that timed out keeps running to the end: there is no cancellation.

**await all(futures)**  

Waits for every future in a list and gives their values in the original order.

**await race(futures)**  

Gives the value of the first future to finish. The others keep running and are released when nothing refers to them.

```zila
let xs = await all([after(90, 1), after(30, 2), after(60, 3)])   // [1, 2, 3]
let first = await race([after(300, 1), after(40, 2)])            // 2, after about 40 ms
let r = await timeout(50, after(400, 1))                        // err: timed out
```

<a id="files" name="files"></a>

## Files

With `use fs`, reading and writing happen while other tasks keep running: the operating system moves the data and Zila Lang runs something else meanwhile. Big files are transferred in 64 KiB pieces.

```zila
use fs

try await fs.write("notes.txt", "hello")       // creates or replaces the file
let text = try await fs.read("notes.txt")
```

Errors name the file and give the operating system's reason, for example `missing.txt: The system cannot find the file specified.` on Windows and `missing.txt: No such file or directory` on Linux. Files are closed when the last reference to them goes away.

<a id="network" name="network"></a>

## TCP networking

With `use net` you can listen, accept, connect, read and write without blocking the other tasks. `read` gives empty text when the other side closed the connection.

For HTTP, the [web library](Standard-Library#web) is built on this: a server that runs one task per connection, with timeouts driven by the scheduler, and a client.

```zila
use net

async func echo_server(listener: net.Listener) -> error
    let conn = try await listener.accept()
    let message = try await conn.read(64)
    try await conn.write("echo: {message}")
    await conn.close()
    return
end

func main() -> error
    let listener = try await net.listen(0)          // 0 picks a free port: listener.port
    let server = echo_server(listener)
    let client = try await net.connect("127.0.0.1", listener.port)
    try await client.write("hello")
    print(try await client.read(64))              // echo: hello
    try await server
    return
end
```

This is `examples/async.zila` in miniature; the full program also reads and writes a file and waits for three sleeps at once. Sockets close when the last reference goes away, or earlier with `close()`. The first `write` after the other side closed may still succeed (that is how TCP works); the next one fails with an error.

<a id="dns" name="dns"></a>

## Looking up names

A host name is resolved without blocking the other tasks: the task that asked waits and the rest keep running. `net.connect` and `send_to` do it for you; `net.lookup(host)` gives the first IPv4 address of a host as text (`"127.0.0.1"`), or the error `cannot resolve 'host'`. An address that is already numeric is returned as it is, with no lookup. `timeout(ms, net.lookup(host))` gives a lookup a deadline; a lookup that timed out finishes in the background and its answer is dropped.

```zila
use net
use task

let ip = try await timeout(2000, net.lookup("localhost"))   // 127.0.0.1
```

<a id="udp" name="udp"></a>

## UDP

UDP sends independent datagrams with no connection. `net.udp(port)` binds a socket (0 picks a free port, in `.port`); `send_to(host, port, data)` sends one datagram and `recv(max)` waits for the next one and returns a packet with `data`, the sender's `host` and `port`. `max` is 65,535 unless you say otherwise.

```zila
use net

let sock = try await net.udp(0)
try await sock.send_to("127.0.0.1", 9000, "ping")
let p = try await sock.recv()                     // p.data, p.host, p.port
try await sock.send_to(p.host, p.port, "pong")   // answer whoever sent it
```

Each `recv` is exactly one datagram, so the boundaries you sent are the boundaries you get, and an empty datagram is a packet with empty `data`. A datagram larger than `max` is an error (`datagram larger than 10 bytes`) and the next `recv` works normally. Use `timeout(ms, sock.recv())` for a deadline; a receive that timed out keeps waiting in the background, so the next datagram that arrives goes to it. `close()` closes the socket now (using it afterwards is an error); sockets also close when the last reference goes away. See `examples/udp.zila`.

<a id="buffered" name="buffered"></a>

## Reading by lines and buffered writing

`fs.read` and `fs.write` take a whole file. To work line by line, or to write many small pieces, open a reader or a writer: they move data in pieces of 64 KiB, so reading 100,000 lines costs about one system call per 64 KiB, not one per line.

```zila
use fs

let w = try await fs.create("log.txt")        // or fs.append(path)
try await w.write_line("started")
try await w.close()                           // flushes what is buffered

let r = try await fs.open("log.txt")
while not try await r.at_end()
    print(try await r.read_line())          // without \n or \r\n
end
```

A reader has `read_line()`, `read(max)` (up to `max` bytes), `read_all()`, `at_end()` and `close()`; at the end of the data `read_line()` gives the error `end of file` and the others give empty text. A writer has `write(text)`, `write_line(text)`, `flush()` and `close()`. The counters `reads` and `writes` say how many times the system was asked. **Close writers** (or `flush` them): text still in the buffer when a writer is dropped is lost.

**Standard input.** `fs.stdin()` returns a reader over what is piped or typed into the program, with the same methods (`printf 'a\nb\n' | zila run examples/stdin_lines.zila`). It works from a pipe, a redirected file or the terminal, on Windows and Linux, and closing it never closes standard input. On Windows a terminal's input is switched to UTF-8, as the output already is, so accented letters typed at the prompt arrive as UTF-8 text. Unlike files and sockets it *waits for the whole program*: while it waits for data no other task runs, no timer fires. With `zila run -` and `zila eval -` the program's source came from standard input, so the program finds its own input empty.

Connections have the same two types: `conn.reader()` and `conn.writer()`. `read_line()` waits for a whole line even when it arrives in several packets, and the data ends when the other side closes the connection. A connection writer's `flush()` (and `close()`, which does not close the connection) sends what is buffered; close the connection itself with `conn.close()`.

<a id="how" name="how"></a>

## How tasks run

- The tasks of a thread run on **that thread** and take turns. A task gives up the processor only at `await`, when it waits on a channel, with `task.yield()`, or when it finishes.

- A task that computes for a long time without awaiting makes every other task wait.

- `async` functions, `spawn` and channels share the same scheduler and can be mixed freely.

- If every task is waiting and there is no timer or file or network operation in progress, the program stops with `fatal: all tasks are asleep - deadlock!` and a non-zero exit code. Waiting for a timer is not a deadlock.

- When `main` returns the program ends, even if other tasks are still running.

<a id="tls" name="tls"></a>

## TLS (HTTPS)

`use tls` adds encrypted client connections. `tls.connect(host, port)` opens a TCP connection and runs the TLS handshake; the connection then has `read(max)`, `write(data)` and `close()`, like a plain `net.Conn`. The server certificate is checked against the Windows trust store and the host name, and a bad certificate (expired, self-signed, wrong name) makes `connect` fail with an error.

```zila
use tls

func main() -> error
    let conn = try await tls.connect("example.com", 443)
    try await conn.write("GET / HTTP/1.1

Host: example.com

Connection: close

")
    print(try await conn.read(4096))
    return
end
```

It is written in Zila Lang on the Windows SChannel package, and on Linux on OpenSSL 3 (`libssl.so.3` must be installed, as it is on current distributions; the program is then dynamically linked). The functions and the errors are the same on both. Client side only, no client certificates, no renegotiation.

<a id="limits" name="limits"></a>

## Limits in this version

- Windows x64 and Linux x86-64 (`--target linux`; see [the Linux target](Native#linux)). A bare-metal kernel that uses `async` fails to build with a message saying so.

- An async function runs on the thread that called it (see [threads](Tasks#threads)); there is no cancellation.

- A future is awaited once.

- Only TCP and UDP over IPv4: TLS only as a client, connected UDP sockets, broadcast, multicast or directory operations, and the `ui` message loop does not yet run other tasks.
