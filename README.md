
# BACKROOMS: LEVEL 0 🟨🟨🟨
### README — Panduan Instalasi & Gameplay🎮

## 1. Cara Menjalankan Game🎮

1. Buka file `BackroomsLevel0.rbxlx` menggunakan **Roblox Studio**.
2. Tekan **Play (F5)**.
3. Tunggu sampai map selesai dibuat secara otomatis.
4. Game siap dimainkan!

> Catatan: Workspace mungkin terlihat kosong saat mode Edit. Map akan muncul ketika game dijalankan.

## 2. Kontrol Pemain📍

| Tombol | Fungsi |
|---|---|
| W, A, S, D | Bergerak |
| Shift | Berlari |
| E | Mengambil kunci |
| Tombol LARI (HP) | Berlari |

## 3. Memasang Suara🔊

Suara harus diunggah menggunakan akun Roblox milikmu sendiri.

1. Publish game ke Roblox.
2. Buka **View → Asset Manager**.
3. Pilih **Import**, lalu masukkan file dari folder `audio/`.
4. Salin ID setiap audio yang sudah diunggah.
5. Buka `ReplicatedStorage → Config`.
6. Masukkan ID audio pada konfigurasi yang tersedia.

Contoh:

```lua
Hum = "rbxassetid://123456"
```

Jika belum memasang audio, game tetap bisa dimainkan. Namun, suara ambient khusus tidak akan tersedia.

## 4. Tujuan Permainan🎮

Kamu terjebak di Backrooms Level 0.

Untuk menemukan jalan keluar:

1. Cari dan kumpulkan **3 kunci** yang tersebar di map.
2. Setelah mendapatkan semua kunci, cari dinding yang sesekali berkedip atau terlihat tembus.
3. Dekati dinding tersebut untuk menemukan jalan menuju level berikutnya.

## 5. Waspadai The Smiler!👀

Ada entitas yang mengintaimu di dalam Backrooms.

Berikut beberapa hal yang perlu diketahui:

- 30 detik pertama merupakan waktu aman.
- The Smiler berhenti bergerak ketika sedang ditatap.
- Menatapnya terlalu lama akan mengurangi sanity.
- Jika sanity habis, ia tetap bisa bergerak meskipun sedang dilihat.
- Jika terlalu dekat, ia akan berteriak dan mulai mengejar.
- Berlari dapat membuat posisimu lebih mudah diketahui.
- The Smiler juga dapat berpindah tempat secara tiba-tiba.

**Tips:** Jangan berlari sembarangan. Perhatikan lingkungan dan gunakan stamina dengan bijak.

## 6. Pengaturan Game📖

Jika ingin mengubah pengaturan, buka `ReplicatedStorage → Config`.

Beberapa pengaturan yang tersedia:

| Pengaturan | Fungsi |
|---|---|
| `Entity.UnseenSpeed` | Mengatur kecepatan The Smiler |
| `Map.Size` | Mengatur ukuran map |
| `Map.WetPatches` | Mengatur jumlah noda basah |
| `Blackout.MinWait / MaxWait` | Mengatur interval mati lampu |
| `Level1PlaceId` | Mengatur ID game Level 1 |

### Rekomendasi Pengaturan🐸

- **Lebih mudah:** Turunkan `Entity.UnseenSpeed` menjadi 20.
- **Map lebih besar:** Atur `Map.Size = 61`.
- **Lebih ringan untuk HP:** Atur `Map.Size = 31` dan `Map.WetPatches = 80`.

## 7. Jika Terjadi Error🫗

Jika game mengalami masalah:

1. Buka Roblox Studio.
2. Pilih **View → Output**.
3. Cari pesan error berwarna merah.
4. Salin pesan error beserta nama script dan nomor barisnya.

Informasi tersebut akan membantu menemukan dan memperbaiki masalah.

---

### SELAMAT MENJELAJAHI BACKROOMS🟨🟨🟨

*Remember: You're not alone.*
