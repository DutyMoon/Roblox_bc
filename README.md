# Backrooms Level 0

## Cara tercepat

### Di PC/Mac, buka 

1. BackroomsLevel0.rbxlx dengan Roblox Studio.

2. Tekan Play (F5). Map dibuat oleh script saat Play, jadi di mode edit Workspace tampak kosong.

3. Kontrol: WASD, Shift = lari, E = ambil kunci. Di HP ada tombol LARI.

4. Suara (wajib upload sekali)
Suara Roblox terikat akun, jadi ID-nya harus milikmu.

5. Publish game (File > Publish to Roblox).

6. View > Asset Manager > Import, pilih semua file di folder audio/.
Klik kanan tiap audio > Copy ID.
Buka ReplicatedStorage > Config, isi misalnya Hum = "rbxassetid://123456".
Sebelum diisi, game tetap jalan; hanya suara langkah bawaan Roblox yang terdengar.

## Struktur folder

### Workspace                      (StreamingEnabled = true; "Level0", "Level1", "TheSmiler" dibuat saat Play)
Lighting
ReplicatedStorage
  Config               ModuleScript   (folder "Remotes" dibuat saat Play)
ServerScriptService
  Main                 Script
  Modules              Folder
    MapGenerator       ModuleScript
    SanityStamina      ModuleScript
    EntityAI           ModuleScript
    ExitSystem         ModuleScript
    LightSystem        ModuleScript   (jadwal mati lampu)
StarterPlayer
  StarterPlayerScripts
    ClientMain         LocalScript
      HUD              ModuleScript   (GUI dibuat lewat kode, StarterGui kosong)
      Ambient          ModuleScript   (suara, lampu berkedip)
      Minimap          ModuleScript
      Horror           ModuleScript   (glitch, jumpscare)
Kalau membuat manual: buat objek dengan nama dan tipe di atas, lalu tempel isi file dari src/. Di src/, .server.lua = Script, .client.lua = LocalScript, .lua = ModuleScript.
Setting map di Studio
Semua sudah otomatis. Angka di bawah untuk diubah di Config atau kalau mau membangun manual.
Bagian
Ukuran (stud)
Material
RGB
Dinding
tebal 1.5, tinggi 12, panjang kelipatan 18
Fabric
196, 176, 94
Pilar
3 x 12 x 3
Fabric
196, 176, 94
Karpet
738 x 2 x 738
Carpet
139, 122, 62
Noda basah
3-8 x 0.05 x 3-8, Reflectance 0.08, Transparency 0.35
SmoothPlastic
96, 84, 40
Plafon
738 x 1 x 738
SmoothPlastic
201, 190, 140
Lampu
7 x 0.3 x 3, tiap 36 stud
Neon
255, 246, 200
PointLight lampu: Range 34, Brightness 0.9, Shadows mati.
Lighting (sudah diset di file place):
Properti
Nilai
Ambient / OutdoorAmbient
92, 82, 44
Brightness
0
ClockTime
0
GlobalShadows
true
FogColor
96, 84, 40
FogStart / FogEnd
25 / 210
EnvironmentDiffuseScale / SpecularScale
0 / 0
Technology
ShadowMap
Jangan tambahkan objek Atmosphere, karena itu menimpa Fog.
Workspace (hanya bisa diset manual, bukan lewat script): StreamingEnabled = true, StreamingMinRadius = 96, StreamingTargetRadius = 256.
Cara main dan aturan The Smiler
3 kunci tersebar jauh dari titik awal. Setelah lengkap, cari dinding yang sesekali berkedip tembus, lalu jalan ke arahnya.
Ia membeku saat dilihat. Menatapnya menguras sanity, dan kalau sanity habis ia tetap bergerak walau dilihat.
Jarak di bawah 18 stud: berteriak, lalu mengejar 5 detik. Lari!
Lari terdengar olehnya. Tiap 60 detik ia bisa teleport ke dekatmu.
30 detik pertama aman.
Kalau mau diubah
Ingin
Ubah di Config
Lebih mudah
Entity.UnseenSpeed turunkan ke 20
Map lebih besar
Map.Size = 61
Ringan untuk HP lama
Map.Size = 31, Map.WetPatches = 80
Mati lampu lebih sering
Blackout.MinWait / MaxWait
Level 1 sendiri
Level1PlaceId

## Optimasi yang dipakai

StreamingEnabled, dinding segaris digabung jadi satu Part, tanpa bayangan lampu, kedipan dihitung di client, AI memakai BFS grid (tanpa PathfindingService), tubuh entity di-weld ke satu root.

## Kalau ada error
Buka View > Output, salin tulisan merahnya beserta nama script dan nomor baris.
