# Async Executor

## Eksperimen: menambahkan print setelah `spawner.spawn(...)`

Saya menambahkan baris berikut tepat setelah blok `spawner.spawn(async { ... });`:

```rust
println!("Ishak's Komputer: hey hey!");
```

Hasil eksekusi program:

![Hasil eksekusi async executor](assets/hasil1.png)

Output terminalnya:

```text
Ishak's Komputer: hey hey!
Ishak's Komputer: howdy!
Ishak's Komputer: done!
```

Urutan output tersebut terjadi karena `spawner.spawn(...)` hanya membuat task baru dan memasukkannya ke antrean executor. Blok `async` di dalam `spawn` belum langsung dijalankan pada saat `spawn` dipanggil.

Setelah `spawn`, kode sinkron di fungsi `main` tetap lanjut berjalan. Karena itu, `Ishak's Komputer: hey hey!` muncul lebih dulu. Setelah itu, `executor.run()` mulai mengambil task dari antrean dan melakukan polling terhadap task tersebut, sehingga `Ishak's Komputer: howdy!` dicetak.

Kemudian task menunggu `TimerFuture` selama dua detik. Saat timer selesai, task dibangunkan lagi melalui `waker`, lalu executor melakukan polling ulang sampai task selesai dan mencetak `Ishak's Komputer: done!`.

## Eksperimen: multiple spawn dan menghapus `drop(spawner)`

Pada eksperimen berikutnya, saya mereplikasi `spawner.spawn(...)` menjadi tiga task:

```rust
spawner.spawn(async {
    println!("Ishak's Komputer: howdy1!");
    TimerFuture::new(Duration::new(2, 0)).await;
    println!("Ishak's Komputer: done1!");
});

spawner.spawn(async {
    println!("Ishak's Komputer: howdy2!");
    TimerFuture::new(Duration::new(2, 0)).await;
    println!("Ishak's Komputer: done2!");
});

spawner.spawn(async {
    println!("Ishak's Komputer: howdy3!");
    TimerFuture::new(Duration::new(2, 0)).await;
    println!("Ishak's Komputer: done3!");
});
```

Saya juga menghapus efek `drop(spawner)` dengan cara mengomentari barisnya:

```rust
// drop(spawner);
```

Saat dijalankan, output yang muncul adalah:

```text
Ishak's Komputer: hey hey!
Ishak's Komputer: howdy1!
Ishak's Komputer: howdy2!
Ishak's Komputer: howdy3!
Ishak's Komputer: done2!
Ishak's Komputer: done1!
Ishak's Komputer: done3!
```

![Hasil eksekusi 1.3](assets/hasil2.png)

Setelah output tersebut muncul, program tidak langsung berhenti dan perlu dihentikan manual. Ini terjadi karena `spawner` masih hidup. Selama `spawner` belum di-drop, channel pengirim task masih dianggap terbuka, sehingga `executor.run()` tetap menunggu kemungkinan task baru masuk ke antrean.

Hubungannya adalah: `spawner` bertugas memasukkan task ke antrean, sedangkan `executor` bertugas mengambil task dari antrean dan menjalankannya. `drop(spawner)` memberi tanda bahwa tidak akan ada task baru lagi. Jika `drop(spawner)` dihapus, executor tidak tahu bahwa pekerjaan sudah selesai, sehingga program terlihat seperti berhenti atau menggantung setelah semua task selesai mencetak output.

Pada multiple spawn, setiap task mulai dijalankan saat `executor.run()` melakukan polling. Karena tiap task menunggu `TimerFuture` selama dua detik, bagian `howdy` muncul lebih dulu untuk semua task, lalu setelah timer selesai bagian `done` muncul. Urutan `done1`, `done2`, dan `done3` biasanya mengikuti urutan task yang masuk antrean, tetapi pada program async urutan wake dapat bergantung pada kapan masing-masing timer selesai membangunkan task.
