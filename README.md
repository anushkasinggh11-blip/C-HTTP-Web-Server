# C-HTTP-Web-Server

An HTTP/1.1 web server in C++17 using POSIX sockets and pthreads (zero external libraries)

![Task board running on C-HTTP-Web-Server](screenshots/tasks.png)

It listens on localhost, handles connections on 4 worker threads, serves static pages from public/ and runs a local task board saved in tasks.db

> You can find curl examples at the bottom of this document, the API is pretty simple so the examples in the end should be enough to test everything

# Motive

* web frameworks hide all the socket and HTTP parsing stuff, so i wanted to see how a server actually works from raw TCP bytes
* built this in C++17 using POSIX sockets, poll() and a 4 thread pool with zero external libraries
* added a small task board frontend on top so there is something real to click around and test

# How to Run/Test

## Run & Build locally

* clone the repo
* cd to root directory
* then run `make` to build the code (or run `c++ -O2 -std=c++17 -Wall -Wextra -Wpedantic -pthread main.cpp tasks.cpp api.cpp metrics.cpp -o server` directly)
* then run `./server` (runs on port 8080) or `./server <port>` for any port from 1 to 65535

### Note

* Make sure you run `./server` from the repository root
* this is because it reads HTML, CSS and JS files from public/ using relative paths and creates tasks.db in whatever folder you run it from
* It only binds to 127.0.0.1 and rejects Host headers other than localhost or 127.0.0.1 (with an optional port)
* Built for POSIX systems (Linux and macOS) using arpa/inet.h, poll.h and sys/socket.h, so it wont compile directly on Windows without WSL

> Use `make clean` whenever you want to remove the compiled server binary

### Note for macOS

* if you downloaded an unsigned copy of `server`, your macbook might block it the first time you try to run it
* Apple uses Developer ID to verify who signed it, and thats part of the Apple Developer Program ($99 a year) [Apple Developer Program](https://developer.apple.com/programs/)
* try running `./server` once first, macOS might block it but you still gotta do this step
* then go to **System Settings > Privacy & Security** and scroll down to **Security**, you should see the message saying `server` was blocked
* if you trust the copy you downloaded, click **Open Anyway** and then **Open** when it asks you again [Apple's steps](https://support.apple.com/en-us/102445)

## Flow

* build and start `./server`
* open `http://127.0.0.1:8080/` in your browser for the home page
* open `http://127.0.0.1:8080/tasks` to use the task board (create, edit, filter and delete tasks)

![Home page served by C-HTTP-Web-Server](screenshots/home.png)

![Editing a task on the board](screenshots/task_edit.png)

# Features

### Implementation of the HTTP Server

* Accept Loop : A single thread polls the listening socket every 200 ms so Ctrl+C (SIGINT) or SIGTERM stops the server cleanly
* Thread Pool & Queue : 4 worker threads pull client sockets from a 16 connection queue; if the queue is full the accept thread sends 503 Service Unavailable with Retry-After: 1 right away
* Non-blocking I/O : uses poll() with 3 second timeouts for reading headers, reading the body and sending replies (if a client stalls it gets 408 Request Timeout)
* HTTP/1.1 Parser : checks request lines and headers up to 8192 bytes (431), caps request bodies at 16 KiB (413) and static files at 64 KiB
* Connection & Errors : sends Connection: close on every reply and rejects Transfer-Encoding (501), Expect (417) and non-HTTP/1.1 requests (505)
* Task Store : keeps up to 500 tasks in memory behind a mutex and writes them to tasks.db via tasks.db.tmp + rename so a crash doesnt corrupt the file
* Metrics : atomic counters tracking uptime, accepted and dropped connections, active workers, timeouts, average and peak worker time in microseconds and 2xx to 5xx counts

## Task Board & API

* Static Typed C++ structs (`Request`, `Response`, `Task`, `TaskFilter`, `ServerMetrics`)
* states : `todo`, `doing`, `done`
* priorities : `low`, `normal`, `high`
* validation : single line UTF-8 `title` (1 to 120 bytes, required) and UTF-8 `notes` up to 1200 bytes
* payloads : `POST` and `PUT` expect `application/x-www-form-urlencoded` form data (`415` otherwise) and return JSON with `Cache-Control: no-store`
* origin check : `POST`, `PUT` and `DELETE` requests that send an `Origin` header must match `http://<Host>` (`403 Forbidden` otherwise)
* filter and sort : search text `q`, `state`, `priority`, `sort` (`newest`, `oldest`, `priority`, `title`), `limit` (1 to 100) and `offset`

## Database Format (tasks.db)

tasks.db stores a plain text header (`TASKS-1 <nextId> <count>`) followed by one quoted line per task:

```
TASKS-1 3 2
1 doing high "Read HTTP/1.1 spec" "Check header length and Host rules"
2 todo normal "Test /slow queue" ""
```

## Routes

* `/`, `/index.html` --> home page (`public/index.html`)
* `/tasks` -> task board UI (`public/tasks.html`)
* `/style.css`, `/board.css`, `/board.js` -> static CSS and JS files from `public/`
* `/health` -> prints `ok` (`200 OK`)
* `/metrics` -> JSON server stats
* `/slow` -> sleeps 400 ms then replies `slow response` (useful for testing the 4 workers and queue limit)
* `POST /echo` -> sends back whatever body you posted
* `GET`, `POST /api/tasks` and `GET`, `PUT`, `DELETE /api/tasks/<id>` -> task CRUD endpoints
* `GET /api/summary` -> total counts broken down by state and priority

![Live metrics JSON output](screenshots/metrics.png)

![Task API JSON output sorted by priority](screenshots/api_tasks.png)

## Project Files

* `main.cpp`, `http.h` -> socket setup, poll loop, HTTP parser, thread pool and routing
* `api.cpp`, `api.h` -> `/api/tasks` and `/api/summary` handlers
* `tasks.cpp`, `tasks.h` -> task store in memory and `tasks.db` file saving
* `metrics.cpp`, `metrics.h` -> atomic counters and `/metrics` JSON output
* `public/` -> HTML, CSS and JS for the home page and task board
* `Makefile` -> `all` and `clean` targets

# The Challenges I Faced

* parsing HTTP from raw TCP bytes took a bit to get right, sometimes one `recv()` only gives you half a header so i had to keep those bytes and read agian. sometimes the same read already has part of the body too
* figuring out what to do with slow clients took a while, i used `poll()` with timeouts so one client doesnt hold a worker forever. once the 16 spots in the queue fill up the next connection gets a `503`
* saving the tasks sounded easy until 4 workers could be writing them, so i used a mutex and wrote to `tasks.db.tmp` first before renaming it. that way a failed write doesnt leave half a `tasks.db` behind

# Future Versions

* HTTP/1.1 keep-alive so browsers can reuse one TCP socket across requests
* JSON request bodies alongside URL-encoded form data
* flag to bind to a custom IP address (currently hardcoded to 127.0.0.1)

## Resources

https://beej.us/guide/bgnet/html/
https://man7.org/linux/man-pages/man2/socket.2.html
https://man7.org/linux/man-pages/man2/poll.2.html
https://developer.mozilla.org/en-US/docs/Web/HTTP/Messages
https://en.cppreference.com/w/cpp/utility/from\_chars
https://en.cppreference.com/w/cpp/io/manip/quoted

# AI Use

* used to learn and simplify socket programming articles and HTTP/1.1 spec rules (especially non-blocking `poll()` loops and header parsing edge cases)
* used some code snippets here and there in code, mainly for the non-blocking socket timeout logic, UTF-8 byte validation and JSON string escaping

# Some Example Requests

```
curl -i http://127.0.0.1:8080/health
curl -s http://127.0.0.1:8080/metrics
```

# Echo

```
curl -X POST http://127.0.0.1:8080/echo -d "hello from curl"
```

# Create a Task

```
curl -i -X POST http://127.0.0.1:8080/api/tasks \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "title=Read HTTP/1.1 spec" \
  --data-urlencode "notes=Check header length and Host rules" \
  --data-urlencode "state=doing" \
  --data-urlencode "priority=high"
```

# Filter & Summary

```
curl -s "http://127.0.0.1:8080/api/tasks?state=doing&sort=priority&limit=10"
curl -s http://127.0.0.1:8080/api/summary
```

# Update & Delete

```
curl -i -X PUT http://127.0.0.1:8080/api/tasks/1 \
  -H "Content-Type: application/x-www-form-urlencoded" \
  --data-urlencode "title=Read HTTP/1.1 spec" \
  --data-urlencode "state=done" \
  --data-urlencode "priority=normal"

curl -i -X DELETE http://127.0.0.1:8080/api/tasks/1
```