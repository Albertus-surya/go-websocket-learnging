# Go WebSocket Learning

Belajar WebSocket menggunakan Go dan [`github.com/gorilla/websocket`](https://github.com/gorilla/websocket).

## Folder

### `01-echo`
Contoh echo server dan client WebSocket.

```bash
go run ./01-echo/server.go
go run ./01-echo/client.go
```

### `02-chat`
Contoh chat server multi-client menggunakan `Hub` dan goroutine per client.

```bash
cd 02-chat
go run .
```

## Referensi
Diadaptasi dari [gorilla/websocket examples](https://github.com/gorilla/websocket/tree/main/examples) (BSD-2-Clause License).
