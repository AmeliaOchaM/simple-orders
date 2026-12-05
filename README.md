# Simple Orders

**README + Arsitektur** — Simple Orders, AWS Serverless (Track C) · Amelia Ocha Maharani · Desember 2026

Simple Orders adalah aplikasi web sederhana untuk mencatat pesanan kantin. Pembeli bisa membuat pesanan, mengeceknya dengan ID, menandainya diterima, atau membatalkannya. Aplikasi dibangun dengan Node.js 22 tanpa framework dan berjalan di AWS Academy Sandbox (region `us-east-1`).

Repositori: https://github.com/AmeliaOchaM/simple-orders

## 1. Diagram arsitektur akhir (as-built)

![Arsitektur Simple Orders](docs/diagrams/arsitektur.png)

<details>
<summary>Versi Mermaid (teks)</summary>

```mermaid
flowchart LR
  P(["Pembeli<br/>(browser / curl)"])
  DEV(["Developer"])
  subgraph AWS["AWS Cloud · us-east-1 (AWS Academy Sandbox)"]
    URL["Lambda Function URL<br/>HTTPS, auth NONE<br/>endpoint publik"]
    FN["AWS Lambda: OrdersFn<br/>Node.js 22, 256 MB<br/>halaman web + API /orders<br/>cek X-Api-Key, validasi"]
    DB[("Amazon DynamoDB<br/>tabel orders<br/>PK orderId (String)<br/>on-demand")]
    CW["Amazon CloudWatch<br/>Logs: {method, path, status}<br/>metrik: pemanggilan, error"]
    IAM["IAM role LabRole<br/>izin ke DynamoDB & CloudWatch"]
    subgraph DC["Deploy & cleanup (dijalankan tiap sesi)"]
      CS["AWS CloudShell<br/>scripts/deploy.sh<br/>scripts/teardown.sh"]
      CFN["AWS CloudFormation<br/>stack simple-orders<br/>OrdersFn, Function URL, 2 izin<br/>parameter KeyPembeli (NoEcho)"]
    end
  end
  P <-- "1. HTTPS + X-Api-Key" --> URL
  URL <-- "2. event" --> FN
  FN <-- "3. CRUD item" --> DB
  FN -- "4. log" --> CW
  IAM -.-> FN
  DEV -. "jalankan" .-> CS
  CS -. "D1. deploy / delete-stack" .-> CFN
  CFN -. "D2. membuat OrdersFn & URL" .-> FN
  CS -. "D3. update-function-code,<br/>invoke setupDatabase / deleteDatabase" .-> FN
```

</details>

*Gambar 1. Arsitektur Simple Orders yang benar-benar ter-deploy. Garis tegas adalah alur permintaan pengguna (1 → 2 → 3 → 4), sedangkan garis putus-putus adalah proses deploy/cleanup dan izin.*

**Cara kerja:**

1. Pembeli membuka Function URL lewat HTTPS. Setiap permintaan ke `/orders` membawa header `X-Api-Key`.
2. Function URL meneruskan permintaan ke satu fungsi Lambda, **OrdersFn**. Fungsi ini menyajikan halaman web (`/`, `/style.css`, `/app.js`) sekaligus API `/orders`, mengecek kunci, dan memvalidasi input.
3. OrdersFn membaca dan menulis data pesanan di tabel DynamoDB **orders**.
4. Setiap permintaan mencatat satu baris log `{method, path, status}` di CloudWatch Logs. Kunci API tidak pernah dicatat.

**Deploy dan cleanup:**

- **D1.** `scripts/deploy.sh` di CloudShell menjalankan CloudFormation (stack `simple-orders`).
- **D2.** CloudFormation membuat OrdersFn (kode placeholder), Function URL, dan 2 izin. Kunci API dikirim sebagai parameter NoEcho `KeyPembeli`.
- **D3.** Skrip mengunggah kode asli dengan `update-function-code`, lalu memanggil OrdersFn dengan action `setupDatabase` untuk membuat tabel. Tabel dibuat lewat Lambda karena user sandbox tidak boleh `CreateTable`, sedangkan `LabRole` boleh. `teardown.sh` memakai `deleteDatabase` lalu menghapus stack.

API Gateway dan Cognito tidak tersedia di sandbox. Karena itu endpoint memakai Lambda Function URL, dan akses dijaga dengan satu kunci API pembeli.

## 2. Layanan AWS yang digunakan

| Layanan | Dipakai untuk | Dibuat oleh |
|---|---|---|
| AWS Lambda (`OrdersFn`, Node.js 22, 256 MB) | API CRUD, halaman web, dan action buat/hapus tabel | CloudFormation (kode diunggah `deploy.sh`) |
| Lambda Function URL (auth NONE) | Endpoint HTTPS publik untuk web dan API | CloudFormation |
| Amazon DynamoDB (tabel `orders`, on-demand) | Menyimpan data pesanan secara permanen | `deploy.sh` lewat action `setupDatabase` |
| Amazon CloudWatch (Logs + metrik) | Log tiap permintaan, error, grafik pemanggilan dan durasi | Otomatis oleh Lambda |
| AWS CloudFormation (stack `simple-orders`) | Membangun ulang resource di setiap sesi sandbox | `deploy.sh` |
| IAM role `LabRole` | Izin OrdersFn ke DynamoDB dan CloudWatch | Bawaan sandbox |
| AWS CloudShell | Menjalankan skrip deploy, tes, dan cleanup | Bawaan console |

## 3. Daftar endpoint API

Base URL: Function URL dari output stack (contoh saat demo: `https://oh7xwkzhqhjqizqozxmkfsna4a0fyxzx.lambda-url.us-east-1.on.aws`). Semua rute `/orders` wajib memakai header `X-Api-Key`. Balasan berupa JSON, dan error berbentuk `{"error": "pesan"}`.

| Method | Path | Kunci | Body | Sukses |
|---|---|:-:|---|---|
| `POST` | `/orders` | wajib | `customerName`, `item`, `quantity` | `201` + pesanan baru (status `pending`) |
| `GET` | `/orders/{id}` | wajib | – | `200` + detail pesanan |
| `PUT` | `/orders/{id}` | wajib | minimal satu dari `customerName`, `item`, `quantity`, `status` | `200` + pesanan setelah diubah |
| `DELETE` | `/orders/{id}` | wajib | – | `200` + `{message, orderId}` |
| `GET` | `/`, `/style.css`, `/app.js` | tidak | – | `200` + halaman web |

**Kode error, diperiksa berurutan:**

| Kode | Arti |
|---|---|
| `401` | Kunci API tidak ada atau salah |
| `404` | Rute tidak ada |
| `400` | Input salah: JSON rusak, field tidak valid, atau ID bukan UUID |
| `404` | Pesanan dengan ID tersebut tidak ditemukan |
| `500` | Error tak terduga (detail hanya ada di log) |

**Data pesanan:**

| Field | Tipe | Aturan |
|---|---|---|
| `orderId` | String (PK) | UUID, dibuat server |
| `customerName` | String | 1–100 karakter |
| `item` | String | 1–100 karakter |
| `quantity` | Number | Bilangan bulat > 0 |
| `status` | String | `pending` atau `done` (selalu `pending` saat dibuat) |
| `createdAt` | String | Waktu ISO 8601 UTC, dibuat server |

**Contoh permintaan:**

```bash
source .env
curl -X POST "$API_URL/orders" -H "X-Api-Key: $KEY_PEMBELI" \
  -H "Content-Type: application/json" \
  -d '{"customerName":"Budi","item":"Nasi goreng","quantity":2}'

curl "$API_URL/orders/<orderId>" -H "X-Api-Key: $KEY_PEMBELI"

curl -X PUT "$API_URL/orders/<orderId>" -H "X-Api-Key: $KEY_PEMBELI" \
  -H "Content-Type: application/json" -d '{"status":"done"}'

curl -X DELETE "$API_URL/orders/<orderId>" -H "X-Api-Key: $KEY_PEMBELI"
```

## 4. Langkah deployment

Semua langkah dijalankan dari AWS CloudShell di region `us-east-1`. CloudShell sudah berisi `aws`, `zip`, `openssl`, dan `curl`, jadi tidak perlu instalasi tambahan.

1. Mulai sesi AWS Academy Sandbox, buka AWS Console, pastikan region **us-east-1**, lalu buka **CloudShell**.
2. Ambil kode dari GitHub:
   `git clone https://github.com/AmeliaOchaM/simple-orders.git && cd simple-orders`
3. Jalankan deploy: `bash scripts/deploy.sh`. Skrip ini aman dijalankan berulang dan melakukan:
   1. membuat kunci API acak (atau memakai kunci lama di `.env`);
   2. `cloudformation deploy` stack `simple-orders` dengan parameter NoEcho `KeyPembeli`;
   3. zip folder `src/` lalu `aws lambda update-function-code`;
   4. `aws lambda invoke` dengan `{"action":"setupDatabase"}` untuk membuat tabel `orders`;
   5. menyimpan `KEY_PEMBELI` dan `API_URL` ke file `.env` (tidak masuk Git).
4. Verifikasi:
   - `bash scripts/test-api.sh` (harap 10 OK, 0 GAGAL)
   - `bash scripts/test-persistence.sh` (harap HASIL: LULUS)
   - `bash scripts/test-failure-recovery.sh` (harap HASIL: LULUS)
5. Buka `API_URL` di browser, lalu tempel kunci dari `grep KEY_PEMBELI .env` ke kolom Kunci API. Jangan bagikan kunci ini.

```bash
git clone https://github.com/AmeliaOchaM/simple-orders.git && cd simple-orders
bash scripts/deploy.sh                 # buat/update stack, unggah kode, siapkan tabel
bash scripts/test-api.sh               # 10 OK, 0 GAGAL
bash scripts/test-persistence.sh       # HASIL: LULUS
bash scripts/test-failure-recovery.sh  # HASIL: LULUS
```

Detail langkah, verifikasi, rollback, dan skenario persistensi ada di [docs/deployment-plan.md](docs/deployment-plan.md).

## 5. Langkah cleanup

Jalankan setelah demo dan sebelum sesi sandbox berakhir, supaya tidak ada resource dan kredensial yang tertinggal.

1. Hapus semua resource: `bash scripts/teardown.sh`. Skrip ini memanggil OrdersFn dengan `{"action":"deleteDatabase"}` untuk menghapus tabel `orders`, lalu menghapus stack `simple-orders` (Lambda, Function URL, dan izin) dan menunggu sampai selesai.
2. Pastikan sudah bersih:
   - `aws cloudformation describe-stacks --stack-name simple-orders` (harap: stack tidak ada)
   - `aws dynamodb list-tables` (harap: tidak ada tabel `orders`)
3. Hapus kredensial dan file sementara di CloudShell: `rm -f .env && rm -rf out build`.
4. Opsional: `RETAIN=true bash scripts/teardown.sh` hanya menghapus stack dan menyimpan tabel, sehingga deploy ulang memakai data yang sama.

```bash
bash scripts/teardown.sh                                        # hapus tabel + stack
aws cloudformation describe-stacks --stack-name simple-orders  # harap: does not exist
aws dynamodb list-tables                                        # harap: tanpa "orders"
rm -f .env && rm -rf out build                                  # hapus kunci & file sementara
```

---

## Keamanan dan observability

- **IAM:** `OrdersFn` memakai `LabRole` karena sandbox tidak mengizinkan membuat role sendiri. Role ini lebih luas dari yang dibutuhkan (bukan *least privilege*). Ini dicatat sebagai batasan.
- **Tidak ada rahasia di Git:** kunci API dibuat acak oleh `deploy.sh` di CloudShell, disimpan di `.env` (masuk `.gitignore`), dikirim ke CloudFormation sebagai parameter `NoEcho` (tampil `****`), dan tidak pernah dicetak ke log. Unit test memastikan kunci tidak muncul di log.
- **Akses API:** Function URL publik, tapi semua rute `/orders` wajib `X-Api-Key`. Kunci dibandingkan dengan waktu konstan (mencegah *timing attack*). Input divalidasi, dan error tak terduga hanya dibalas pesan umum.
- **Observability:** setiap permintaan menghasilkan satu baris log JSON `{"method","path","status"}` di CloudWatch Logs. Error ditulis lengkap di log. Tab **Monitor** di Lambda menampilkan jumlah pemanggilan, durasi, dan error.

## Verifikasi

| Tes | Perintah | Yang dibuktikan |
|---|---|---|
| Unit test (lokal) | `npm test` | 23 tes logika: CRUD, validasi, urutan error, kunci tidak bocor ke log |
| API end-to-end | `bash scripts/test-api.sh` | 4 operasi CRUD dan error 401/400/404 di endpoint asli (10 tes) |
| Persistensi | `bash scripts/test-persistence.sh` | Pesanan tetap ada setelah Lambda di-restart |
| Failure/recovery | `bash scripts/test-failure-recovery.sh` | Kode rusak ter-deploy → API 502 dan error di log → `deploy.sh` → API pulih, data utuh |

Semua skrip menyimpan hasilnya di folder `out/`. Screenshot bukti ada di [docs/testing-evidence.md](docs/testing-evidence.md).

## Batasan dan trade-off

| Keputusan | Alasan | Konsekuensi |
|---|---|---|
| Lambda Function URL, bukan API Gateway | API Gateway diblokir di sandbox | Tidak ada throttling/usage plan bawaan |
| Satu kunci API, bukan login per pengguna | Cognito tidak tersedia, aplikasi hanya punya satu jenis pengguna (pembeli) | Siapa pun yang tahu kunci dan ID pesanan bisa mengubah pesanan itu |
| Tabel dibuat lewat Lambda, di luar CloudFormation | User sandbox tidak boleh `CreateTable` | Tabel harus dihapus lewat `teardown.sh`, bukan hanya hapus stack |
| `LabRole` | Tidak bisa membuat IAM role | Hak akses lebih luas dari yang dibutuhkan |
| Tidak ada `GET /orders` (daftar semua) | Sesuai spesifikasi 4 endpoint | Pesanan dicari dengan ID |

## Struktur folder

```
src/
  index.js                  handler OrdersFn: routing, cek kunci, sajikan web/
  handlers/
    createOrder.js          POST /orders
    getOrder.js             GET /orders/{id}
    updateOrder.js          PUT /orders/{id}
    deleteOrder.js          DELETE /orders/{id}
    setupDatabase.js        action setupDatabase / deleteDatabase (buat/hapus tabel)
  utils/
    auth.js                 cek X-Api-Key (kunciBenar)
    dynamodb.js             DynamoDB client + DocumentClient + TABLE_NAME
    validate.js             validasi input pesanan
    response.js             helper balasan JSON
  web/
    index.html, style.css, app.js   halaman web (HTML + JS biasa)
infra/template.yaml         CloudFormation: OrdersFn (placeholder), Function URL, 2 izin
scripts/
  deploy.sh                 cloudformation deploy -> update-function-code -> setupDatabase -> .env
  test-api.sh               tes end-to-end dengan curl (10 tes)
  teardown.sh               deleteDatabase (kecuali RETAIN=true) -> hapus stack
  test-persistence.sh       tes data tetap ada setelah Lambda di-restart
  test-failure-recovery.sh  skenario kode rusak -> deteksi -> pulihkan
tests/orders.test.js        unit test (node:test + DynamoDB tiruan)
docs/deployment-plan.md     rencana deploy, verifikasi, rollback, persistensi
docs/testing-evidence.md    daftar bukti pengujian (screenshot dan output)
docs/demo-script.md         naskah video demo 3-5 menit
docs/diagrams/arsitektur.png  diagram arsitektur as-built
docs/evidence/              screenshot bukti pengujian
package.json                metadata, skrip npm test, daftar dependensi
package-lock.json           versi dependensi yang terkunci
.nvmrc                      versi Node.js (22)
.env.example                contoh isi .env (file asli dibuat deploy.sh, tidak di-commit)
.gitignore                  mengecualikan .env, node_modules/, build/, out/
```

## Dependensi

| Dependensi | Versi | Keterangan |
|---|---|---|
| Node.js | 22 (`.nvmrc`, `engines`) | Runtime Lambda `nodejs22.x` |
| `@aws-sdk/client-dynamodb` | ^3 | Sudah tersedia di runtime Lambda, tidak ikut di-zip |
| `@aws-sdk/lib-dynamodb` | ^3 | Sudah tersedia di runtime Lambda, tidak ikut di-zip |
| AWS CLI, `zip`, `openssl`, `curl` | bawaan CloudShell | Dipakai oleh skrip di `scripts/` |

Tidak ada framework atau library lain. Unit test memakai `node:test` bawaan Node.js.

## Tes lokal

Butuh Node.js 22 atau lebih baru. **Tidak perlu `npm install`.** Test mengganti modul `src/utils/dynamodb.js` dengan DynamoDB tiruan berbasis `Map`, jadi tidak ada panggilan ke AWS.

```bash
npm test
```

Yang diuji:

- `401` tanpa kunci atau kunci salah, dan `404` rute
- Alur `201`/`200`, `400` validasi, `404` pesanan tidak ada, dan `500` saat DynamoDB gagal
- Urutan pengecekan
- Kunci API tidak pernah muncul di log
- Action `setupDatabase` / `deleteDatabase` (termasuk aman diulang), dan action yang dikirim lewat URL diabaikan
