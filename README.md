# Go WebSocket Learning

Eksperimen dan catatan belajar WebSocket menggunakan Go dan [`github.com/gorilla/websocket`](https://github.com/gorilla/websocket).

## Daftar Eksperimen

### `01-echo`
Dasar upgrade koneksi HTTP ke WebSocket dan pertukaran pesan teks.

Modifikasi yang ditambahkan pada `01-echo/server.go`:
- Logging saat client terhubung dan terputus menggunakan `r.RemoteAddr`.
- Penanganan perintah sederhana (`ping` -> `pong`, `time` -> jam server, lainnya -> `[ECHO] <pesan>`).

Cara menjalankan:
```bash
# Terminal 1: jalankan server
go run ./01-echo/server.go

# Terminal 2: jalankan Go client (atau buka http://127.0.0.1:8080 di browser)
go run ./01-echo/client.go
```

## Referensi
Kode contoh dasar diadaptasi dari [gorilla/websocket examples](https://github.com/gorilla/websocket/tree/main/examples) (BSD-2-Clause License) untuk keperluan belajar.
