# Sumber resmi Zevrigo (ZVRG)

> Ditetapkan pencipta 18 November 2026 (DEC-40). Dokumen ini adalah rujukan untuk mengenali Zevrigo yang asli: jaringan, repo,
> rilis, domain, dan logo resmi. Hanya pencipta yang mengubahnya, lewat repo inti `badakbesi/zevrigo`. Domain resmi
> `zevrigo.online` sejak 22 November 2026 (DEC-42).

Zevrigo terdiri dari **pusat publik tunggal** dan **bagian desentral**:

| Pusat publik tunggal | Desentral |
|---|---|
| Satu titik yang sama dan terbuka untuk semua orang: repo resmi, rilis resmi, seed resmi, explorer, gerbang RPC, faucet, blog, dan domain resmi (satu VPS resmi, DEC-38, DEC-48) | Node, penambang, dan wallet milik peserta, di komputer siapa pun; kunci dipegang pemiliknya sendiri |

Pusat tidak memegang kunci siapa pun dan tidak bisa mengubah aturan chain. Tidak ada kunci admin, tombol pembekuan, atau hak
istimewa di protokol untuk pihak mana pun, termasuk pencipta ([AGENTS.md](AGENTS.md)).

## Repo resmi

Semua repo resmi ada di akun GitHub `badakbesi`. Repo inti dan blog dipakai semua jaringan; setiap jaringan punya repo aplikasi
sendiri (pemisahan per jaringan 1 Desember 2026). Repo regtest dan testnet:

| Repo | Isi |
|---|---|
| [badakbesi/zevrigo](https://github.com/badakbesi/zevrigo) | Repo inti: aturan konsensus, node, miner, CLI, dokumen protokol, dan dokumen ini |
| [badakbesi/zevrigo-wallet-regtest](https://github.com/badakbesi/zevrigo-wallet-regtest) | Zevrigo Wallet Regtest (Windows, Linux, Android) |
| [badakbesi/zevrigo-explorer-regtest](https://github.com/badakbesi/zevrigo-explorer-regtest) | Block explorer dan aplikasi Zevrigo Explorer Regtest |
| [badakbesi/zevrigo-node-regtest](https://github.com/badakbesi/zevrigo-node-regtest) | Layanan dan paket Docker jaringan demo; paket peserta dan paket VPS |
| [badakbesi/zevrigo-node-desktop-regtest](https://github.com/badakbesi/zevrigo-node-desktop-regtest) | Zevrigo Node Regtest (Windows, Linux) |
| [badakbesi/zevrigo-node-vps-remote-regtest](https://github.com/badakbesi/zevrigo-node-vps-remote-regtest) | Zevrigo Node VPS Regtest (Android, kendali node di VPS) |
| [badakbesi/zevrigo-wallet-testnet](https://github.com/badakbesi/zevrigo-wallet-testnet) | Zevrigo Wallet Testnet (Windows, Linux, Android) |
| [badakbesi/zevrigo-explorer-testnet](https://github.com/badakbesi/zevrigo-explorer-testnet) | Block explorer dan aplikasi Zevrigo Explorer Testnet |
| [badakbesi/zevrigo-node-testnet](https://github.com/badakbesi/zevrigo-node-testnet) | Layanan dan paket Docker jaringan testnet; paket peserta dan paket VPS |
| [badakbesi/zevrigo-node-desktop-testnet](https://github.com/badakbesi/zevrigo-node-desktop-testnet) | Zevrigo Node Testnet (Windows, Linux) |
| [badakbesi/zevrigo-node-vps-remote-testnet](https://github.com/badakbesi/zevrigo-node-vps-remote-testnet) | Zevrigo Node VPS Testnet (Android, kendali node di VPS) |
| [badakbesi/zevrigo-blog](https://github.com/badakbesi/zevrigo-blog) | Blog resmi dan dokumentasi |

Repo mainnet dicantumkan di sini saat jaringannya dibuka untuk publik. Repo lama `badakbesi/zevrigo-wallet`,
`badakbesi/zevrigo-explorer`, dan pembungkus `badakbesi/zevrigo-regtest` (diarsipkan 13 Desember 2026) bukan tempat rilis lagi.

Riwayat pengembangan sebelum repo dipublikasikan bersih (18 November 2026) tidak dipublikasikan. Riwayat repo regtest dimulai
lagi dari satu commit pada 13 Desember 2026; kode commit yang disebut dokumen sebelum tanggal itu merujuk riwayat lama.

## Jaringan

| Jaringan | Status | Pengenal (`network_id` = id blok genesis) |
|---|---|---|
| Mainnet | Belum diluncurkan | Ditetapkan saat peluncuran |
| Testnet | Diluncurkan 18 Desember 2026 pukul 12.00 WIB (genesis percobaan sebelumnya, cap waktu 0, dihentikan) | `d2742fa63b84119390a3d3cbbb2c0eb07ebc78fa6fd812193c832c82d7ddce4f` |
| Regtest (jaringan demo publik) | Dimulai ulang 13 Desember 2026 (chain, seed, dan wallet operator sebelumnya dihapus; seed baru); koin demo tidak bernilai | `8b9eb3187250bbdfe1577ebcb668c30003213a9ee6a4424427b08e38da364dab` |

Genesis regtest sama di setiap komputer, jadi jaringan demo resmi dikenali dari seed resminya. Alamat ini juga tertanam di
node (DEC-43): `zevrigo-node --regtest --datadir <folder> --seed-resmi` menyambung ke sana tanpa perlu disalin.

```
/dns4/zevrigo-regtest-seed-p2p.zevrigo.online/tcp/443/tls/sni/zevrigo-regtest-seed-p2p.zevrigo.online/ws/p2p/12D3KooWScr7iS3F2o8Ffd5ffpSPkXcJ4Yz11Jezgrud2aXQZXZc
```

Seed resmi testnet tersambung otomatis secara bawaan (DEC-43; `--tanpa-seed-resmi` untuk melepaskannya), beda dari regtest yang
perlu `--seed-resmi`:

```
/dns4/testnet-seed-p2p.zevrigo.online/tcp/443/tls/sni/testnet-seed-p2p.zevrigo.online/ws/p2p/12D3KooWJoBdaV8kawi8uGwX5EeZbFYqfNuGvVM2y6tam6hDwZri
```

| Layanan | Alamat |
|---|---|
| Situs utama (blog) | https://zevrigo.online |
| Explorer demo | https://zevrigo-regtest-explorer.zevrigo.online |
| Gerbang RPC demo untuk wallet | https://zevrigo-regtest-gerbang-rpc.zevrigo.online |
| Faucet demo | https://zevrigo-regtest-faucet.zevrigo.online |
| Explorer testnet | https://testnet-explorer.zevrigo.online |
| Gerbang RPC testnet untuk wallet | https://testnet-gerbang-rpc.zevrigo.online |
| Faucet testnet | https://testnet-faucet.zevrigo.online |

Alamat Zevrigo hanya di domain `zevrigo.online` (dan repo serta rilis di akun GitHub `badakbesi`). Alamat di domain lain
bukan bagian Zevrigo. Sejak 2 Desember 2026 layanan regtest memakai nama `zevrigo-regtest-*`; alamat `demo-*` lama mati.
Aplikasi hanya dari GitHub Releases repo tiap aplikasi, ditautkan dari dokumentasi blog resmi.

Jaringan dengan genesis lain, atau yang tidak tersambung ke seed resmi, bukan jaringan Zevrigo walaupun memakai kode yang sama.
Di Proof of Work siapa pun bisa menjalankan node dengan aturan berbeda; chain resmi adalah chain sah dengan kerja kumulatif
terbanyak menurut aturan di repo inti, tanpa checkpoint.

**Risiko jaringan demo (diumumkan 19 November 2026, tetap berlaku sesudah mulai ulang 13 Desember 2026).** Jaringan demo memakai Proof of Work regtest yang sangat murah. Siapa pun yang
menjalankan node dan penambang bisa membuat chain lebih panjang dan menulis ulang riwayat jaringan demo. Itu disengaja agar
siapa pun bisa mencoba menambang tanpa alat khusus. Koin demo tidak bernilai, tidak bisa dijual, dan bisa hilang saat reset
atau saat chain ditulis ulang. Jangan menerima koin demo sebagai pembayaran apa pun.

**Risiko jaringan testnet (diumumkan 18 Desember 2026).** Jaringan testnet dipakai untuk menguji sebelum mainnet. Chain bisa
direset lagi tanpa pemberitahuan sebelumnya bila ditemukan cacat serius sebelum mainnet diluncurkan (seperti yang terjadi pada
genesis percobaan sebelumnya). Koin testnet tidak bernilai, tidak bisa dijual, dan bisa hilang saat reset. Jangan menerima
koin testnet sebagai pembayaran apa pun.

## Rilis

Semua rilis regtest dimulai lagi dari versi 0.1.0 sesudah jaringan demo dimulai ulang 13 Desember 2026. Rilis regtest
sebelumnya (repo `zevrigo-wallet`, `zevrigo-explorer`, `zevrigo-regtest`, tag `peserta-demo-zevrigo`, `demo-zevrigo-*`,
`zevrigo-regtest-gui`, dan `explorer-app-v0.1.0` tanggal 3 Desember 2026) dihapus; berkas dan sidiknya tidak berlaku lagi.

- **APK Android regtest** ditandatangani kunci rilis regtest, sidik sertifikat SHA-256:
  `44dc10a5991293f34f6621f8948430b915cdf2d23241568f9fc61fb68fc94767`.
  APK regtest dengan sertifikat lain bukan rilis resmi.
- **Installer Windows** dan **AppImage Linux** belum bertanda tangan kode; Windows bisa menampilkan peringatan SmartScreen.
  Jalankan hanya bila SHA-256 cocok dengan `SHA256SUMS.txt` rilis.
- **Zevrigo Wallet Regtest 0.1.0:** hanya di
  [badakbesi/zevrigo-wallet-regtest/releases](https://github.com/badakbesi/zevrigo-wallet-regtest/releases), tag `wallet-v0.1.0`
  (terbit 14 Desember 2026, commit `0f00b53`, repo inti `16060e0`):

  | Berkas | SHA-256 |
  |---|---|
  | `zevrigo-wallet-regtest-0.1.0-x64-setup.exe` | `34ff941650d85256c19fee1a27d3b6d7c8c501e19d8992557d6948a588212fc9` |
  | `zevrigo-wallet-regtest-0.1.0-android.apk` | `470b0ef7e5ef9b2a5fa6291c2b04374b978530056e849a98b8c72e817f7e97be` |
  | `zevrigo-wallet-regtest-0.1.0-x86_64.AppImage` | `a7cb94108b44d5012f9df8e896e305aa09f3378c22711f0d947beb633f75ac01` |

- **Zevrigo Explorer Regtest 0.1.0 (aplikasi):** hanya di
  [badakbesi/zevrigo-explorer-regtest/releases](https://github.com/badakbesi/zevrigo-explorer-regtest/releases), tag
  `explorer-app-v0.1.0` (terbit 14 Desember 2026, commit `8058dd4`):

  | Berkas | SHA-256 |
  |---|---|
  | `zevrigo-explorer-regtest-0.1.0-x64-setup.exe` | `de60670f75b45245a4340c1f9991c0255de6f88de730bade6953d0958713d8bb` |
  | `zevrigo-explorer-regtest-0.1.0-android.apk` | `4e9f0efbbc81d4dc8ba7e40fe8ca8f9273277faff7016e8679bdebca286adc2f` |
  | `zevrigo-explorer-regtest-0.1.0-x86_64.AppImage` | `1ea56d91627b943787e7dc1f2e9201bfd0db7168cd582595a3566c32c89c36e9` |

  AppImage Linux (x86_64, glibc 2.35 atau lebih baru) wallet dan explorer ditambahkan ke rilis yang sama 15 Desember 2026,
  dibangun GitHub Actions dari tag yang sama.
- **Belum dirilis (sedang diuji):** Zevrigo Node Regtest (`zevrigo-node-desktop-regtest`, tag `zevrigo-node-desktop-gui`),
  Zevrigo Node VPS Regtest (`zevrigo-node-vps-remote-regtest`, tag `zevrigo-node-vps-remote-android`), paket peserta
  (`zevrigo-node-regtest`, tag `zevrigo-regtest-peserta`), dan paket VPS (`zevrigo-node-regtest`, tag `zevrigo-regtest-vps`).
  Sampai terbit, node, miner, dan CLI bisa dibangun sendiri dari repo ini (`cargo build --release --locked`) dan tersambung ke
  jaringan demo dengan `--seed-resmi`.

Rilis testnet dimulai dari versi 0.1.0 bersamaan dengan peluncuran publik 18 Desember 2026.

- **APK Android testnet** ditandatangani kunci rilis testnet sendiri (beda dari kunci regtest), sidik sertifikat SHA-256:
  `c3a22e04583a61fe6f133a35c4315e22ef78f7dcfa7a4b798ce4ed715f196cf6`. APK testnet dengan sertifikat lain bukan rilis resmi.
- **Installer Windows** dan **AppImage Linux** belum bertanda tangan kode, sama seperti regtest.
- **Zevrigo Wallet Testnet 0.1.0:** hanya di
  [badakbesi/zevrigo-wallet-testnet/releases](https://github.com/badakbesi/zevrigo-wallet-testnet/releases), tag `wallet-v0.1.0`
  (terbit 18 Desember 2026, commit `05f1885`, repo inti `bc6c0d8`):

  | Berkas | SHA-256 |
  |---|---|
  | `zevrigo-wallet-testnet-0.1.0-x64-setup.exe` | `7d2b569ffda93660f553ac5a8e7de0e6cb3b2e8fa1674b33965c199e2da9fddc` |
  | `zevrigo-wallet-testnet-0.1.0-android.apk` | `40eef5cb7f3bd5e39f39ae04b3b6fd3575179f0071acc0c3f665b9da98a7ab92` |
  | `zevrigo-wallet-testnet-0.1.0-x86_64.AppImage` | `8ea2a2c112f094470e5e03bae20e2f77ec3d7c425594bcc68200a26f6d75e319` |

- **Zevrigo Explorer Testnet 0.1.0 (aplikasi):** hanya di
  [badakbesi/zevrigo-explorer-testnet/releases](https://github.com/badakbesi/zevrigo-explorer-testnet/releases), tag
  `explorer-app-v0.1.0` (terbit 18 Desember 2026, commit `95a025c`):

  | Berkas | SHA-256 |
  |---|---|
  | `zevrigo-explorer-testnet-0.1.0-x64-setup.exe` | `94166fc207db17c5977c7c051bc66b5fd17d1df0dc9064ead72827018c71b257` |
  | `zevrigo-explorer-testnet-0.1.0-android.apk` | `d90753909b94226b838386eeba086960be9b2e000f73e78c1e11f68a3297bbc4` |
  | `zevrigo-explorer-testnet-0.1.0-x86_64.AppImage` | `0e331c03d184845c6be9dc56e59dda09ce7b98dd2de7399925bddc67fec81afa` |

  Windows, Android, dan AppImage Linux (x86_64, glibc 2.35 atau lebih baru) dirilis bersamaan 18 Desember 2026.
- **Belum dirilis (sedang diuji):** Zevrigo Node Testnet (`zevrigo-node-desktop-testnet`), Zevrigo Node VPS Testnet
  (`zevrigo-node-vps-remote-testnet`), paket peserta dan paket VPS (`zevrigo-node-testnet`). Sampai terbit, node, miner, dan CLI
  bisa dibangun sendiri dari repo ini dan tersambung otomatis ke seed resmi testnet.

## Logo dan nama

Logo resmi ada di [merek/](merek/README.md). Sidik SHA-256:

| Berkas | SHA-256 |
|---|---|
| `merek/zevrigo-logo-lengkap.png` | `f7ddc77a52ea67f26b7e9eceb7c2a57bbfa5fe02344b63b55cd069a0d44456aa` |
| `merek/zevrigo-tanda-1024.png` | `51b3c8cb1e21ccd440e5450924efb9eeb1c0ffad10d7c8e1dc913fbcb21545c7` |
| `merek/zevrigo-tanda-512.png` | `928c6aa380b27f9b63623634b93e0de631495581db683b705b3bf24a7d27bdc5` |
| `merek/zevrigo-tanda-256.png` | `05eccc37a0ae941e1f29d9334638c97190d8240f2d4f53c7ff96b21e432a6b99` |
| `merek/zevrigo-tanda-192.png` | `88fe8c33affbfc0d02f134bce253bbe07b145729ab33f1e30092975350ae098c` |
| `merek/zevrigo-ikon-aplikasi-1024.png` | `ec2776ec7448fb44dacbbf2703c324a6b794adfd84777a2f3e1bc84a70110816` |
| `merek/favicon.ico` | `246194d71e4964d876d735a02031e338eaf1b75b28901a344456f7e66e1de8cf` |
| `merek/favicon-32.png` | `51182bd4a606b43e77e3ef3805eb72a0f67ffa9c55ee9381f9764b53245f1608` |
| `merek/favicon-16.png` | `a15be4df94552baa5baf1153a650680c1128eb0593e8b7270df0937b36872ffc` |
| `merek/apple-touch-icon.png` | `e777a3a043124ff9059cbc23143e531510e172edd72c2737254e89627677d3f4` |
| `merek/zevrigo-pratinjau-sosial-1280x640.png` | `18fceaaddfd5d3916c689d84d75595f1bb5a1c5f997f3782aba9b4ca58a07224` |
| `merek/zevrigo-logo-sumber.jpg` | `7818ff4d7dfd7bc805a667c8b3edc64acf1b251f2e2a1a5d875af0173744a528` |

Kode Zevrigo berlisensi MIT OR Apache-2.0 dan boleh disalin. Lisensi itu tidak memberi hak atas nama "Zevrigo", ticker
"ZVRG", maupun logo (Apache-2.0 Bagian 6). Proyek turunan wajib memakai nama, logo, dan genesis lain.

## Melaporkan tiruan

Laporkan repo, situs, aplikasi, atau jaringan yang mengaku Zevrigo tetapi tidak tercantum di sini lewat Issues di
[badakbesi/zevrigo](https://github.com/badakbesi/zevrigo/issues).
