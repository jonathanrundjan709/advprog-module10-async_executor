# Async Executor

## Eksperimen: menambahkan print setelah `spawner.spawn(...)`

Saya menambahkan baris berikut tepat setelah blok `spawner.spawn(async { ... });`:

```rust
println!("Ishak's Komputer: hey hey!");
```

Hasil eksekusi program:

![Hasil eksekusi async executor](assets/hasil-eksekusi.png)

Output terminalnya:

```text
Ishak's Komputer: hey hey!
Ishak's Komputer: howdy!
Ishak's Komputer: done!
```

Urutan output tersebut terjadi karena `spawner.spawn(...)` hanya membuat task baru dan memasukkannya ke antrean executor. Blok `async` di dalam `spawn` belum langsung dijalankan pada saat `spawn` dipanggil.

Setelah `spawn`, kode sinkron di fungsi `main` tetap lanjut berjalan. Karena itu, `Ishak's Komputer: hey hey!` muncul lebih dulu. Setelah itu, `executor.run()` mulai mengambil task dari antrean dan melakukan polling terhadap task tersebut, sehingga `Ishak's Komputer: howdy!` dicetak.

Kemudian task menunggu `TimerFuture` selama dua detik. Saat timer selesai, task dibangunkan lagi melalui `waker`, lalu executor melakukan polling ulang sampai task selesai dan mencetak `Ishak's Komputer: done!`.
