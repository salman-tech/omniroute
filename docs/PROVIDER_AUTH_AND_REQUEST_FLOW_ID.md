# Cara Kerja OmniRoute: OAuth, API Key, Provider, dan Alur Request

> Panduan ini menjelaskan implementasi OmniRoute di repository ini dengan bahasa sederhana, tetapi mencakup alur teknis dan file kode utama. Daftar provider/model di bawah diambil dari konfigurasi repository; provider dapat berubah dan model mungkin perlu koneksi aktif agar tersedia.
>
> **Penting:** "pakai akun/session web tanpa API key" di OmniRoute umumnya berarti **login OAuth atau device-code lalu memakai token akses akun**. Itu bukan berarti OmniRoute membuka situs chat, mengambil cookie browser, atau meneruskan percakapan lewat UI web. Token OAuth tetap merupakan kredensial, dan kuota/izin tetap mengikuti provider.

## Ringkasnya

OmniRoute adalah **penerjemah sekaligus router** di antara aplikasi Anda dan layanan AI.

```text
Aplikasi/IDE/CLI
      │  satu endpoint kompatibel OpenAI
      ▼
OmniRoute
  ├─ memeriksa akses ke gateway
  ├─ membaca provider/model yang diminta
  ├─ memilih akun dan kredensial provider
  ├─ mengubah format request bila perlu
  ├─ mengirim request ke endpoint provider
  ├─ refresh token / mencoba akun atau fallback lain bila memungkinkan
  └─ menerjemahkan response kembali ke format yang dimengerti klien
      │
      ▼
Layanan provider AI (API resmi/endpoint layanan yang dikonfigurasi)
```

Satu endpoint lokal yang umum adalah `http://localhost:20128/v1`. Aplikasi klien mengirim request ke OmniRoute; OmniRoute yang berkomunikasi ke provider.

## Tiga hal yang sering tertukar

| Istilah | Dipakai untuk | Contoh |
|---|---|---|
| **Login/provider credential** | Membuktikan OmniRoute boleh menggunakan akun/provider upstream | OAuth `accessToken` + `refreshToken`, atau API key provider |
| **API key OmniRoute** | Mengizinkan aplikasi klien menggunakan gateway OmniRoute; tergantung konfigurasi, mode lokal dapat mengizinkan tanpa key | Key yang dibuat di halaman API Manager/Endpoints |
| **Session ID request** | Menjaga afinitas/identitas rangkaian request klien untuk session tracking atau fitur konteks tertentu | `X-Session-Id` atau header session internal |

API key klien OmniRoute **bukan** API key OpenAI/Anthropic. Sebaliknya, OAuth token provider **bukan** API key OmniRoute. Jika `REQUIRE_API_KEY=true`, setiap request `/v1/*` harus membawa key gateway yang valid. Tanpa mode wajib itu, server dapat berjalan dalam local mode tanpa API key; jangan menganggap ini aman untuk server yang terbuka ke jaringan.

## Apa arti “tanpa API key provider”?

Untuk provider OAuth, alurnya kira-kira seperti ini:

1. Di dashboard, pilih **Providers → Connect** untuk provider.
2. OmniRoute memulai alur autentikasi yang didukung provider—misalnya authorization-code/PKCE, device code, atau alur khusus.
3. Anda login dan memberikan persetujuan langsung pada halaman/flow provider.
4. Provider mengembalikan token kepada OmniRoute. Biasanya ada access token yang dipakai untuk request dan refresh token untuk meminta access token baru.
5. OmniRoute menyimpan koneksi provider secara lokal. Field sensitif koneksi dienkripsi oleh lapisan database.
6. Saat request datang, OmniRoute menggunakan access token pada header/body yang diperlukan provider.

Jadi, yang tidak perlu adalah **API key provider yang dibuat manual**. OmniRoute tetap memakai kredensial akun yang didapat lewat OAuth/device login. Token dapat kedaluwarsa, dicabut, dibatasi kuota, atau ditolak provider. OAuth tidak otomatis memberi akses gratis/tanpa batas.

> Untuk provider dengan API key, Anda tetap perlu memperoleh API key dari provider. Untuk provider yang mendukung beberapa cara autentikasi, pilih jenis koneksi yang memang dikonfigurasi/diaktifkan di UI dan didukung implementasinya.

## Alur koneksi provider (OAuth/device login)

```mermaid
sequenceDiagram
    participant U as Pengguna
    participant UI as Dashboard Providers
    participant R as /api/oauth/[provider]/[action]
    participant P as Auth server provider
    participant DB as SQLite provider_connections

    U->>UI: Klik Connect
    UI->>R: Minta mulai OAuth/device code
    R->>P: Mulai authorization atau device flow
    P-->>R: URL login / device code
    R-->>UI: Instruksi login
    U->>P: Login dan setujui akses
    UI->>R: Kirim callback code atau poll device code
    R->>P: Tukar code/device code dengan token
    P-->>R: Access token + refresh token (+ data khusus)
    R->>DB: Simpan koneksi provider
    DB-->>UI: Koneksi aktif / hasil validasi
```

Detailnya berbeda-beda: callback lokal/PKCE untuk sebagian provider, device code untuk sebagian lainnya, dan sejumlah provider punya pertukaran token atau data tambahan sendiri. Jangan menganggap semua tombol Connect menjalankan alur yang sama.

## Alur satu request chat

Contoh: aplikasi mengirim model `cx/gpt-5.3-codex` ke `POST /v1/chat/completions`.

1. **Route menerima request.** Route kompatibilitas OpenAI memanggil handler chat. Inisialisasi translator dan security guard dilakukan sebelum request diteruskan.
2. **Validasi klien.** OmniRoute membaca Bearer key bila dikirim. Jika API key diwajibkan, key harus valid; key klien tidak menggantikan kredensial provider.
3. **Model diurai.** Prefix `cx/` mengarah ke provider Codex; bagian model setelah prefix menentukan model yang diminta. Combo/model alias dan aturan routing dapat mengubah target.
4. **Kredensial dipilih.** OmniRoute mengambil koneksi provider aktif yang sesuai (termasuk akun, status quota/rate limit, dan kebijakan key bila berlaku).
5. **Request disiapkan.** Core mendeteksi format sumber, menerjemahkan payload bila perlu, dan melakukan transformasi khusus provider. Contoh: Codex memakai Responses API; Kiro memakai bentuk request AWS CodeWhisperer.
6. **Executor mengirim request.** Executor menentukan URL, headers, body, stream, proxy, dan aturan autentikasi provider.
7. **Pemulihan jika gagal.** Untuk error autentikasi tertentu, core dapat mencoba refresh token dan mengulang request. Jika credential/account/model gagal dengan kondisi yang memenuhi aturan, sistem bisa mencoba akun lain, model combo berikutnya, atau fallback yang diaktifkan. Tidak semua error dapat di-fallback.
8. **Response dikembalikan.** Response JSON atau SSE/stream diterjemahkan kembali ke format yang dimengerti klien; usage/log disimpan sesuai pengaturan.

```mermaid
flowchart TD
  A[Klien: POST /v1/chat/completions] --> B[Validasi request dan API key gateway]
  B --> C[Parse provider/model atau combo]
  C --> D[Pilih koneksi dan credentials]
  D --> E[Translate/normalisasi request]
  E --> F[Provider executor khusus atau default]
  F --> G[Endpoint provider dengan OAuth token atau API key]
  G --> H{Response berhasil?}
  H -- Ya --> I[Translate response/SSE dan catat usage]
  I --> J[Kirim ke klien]
  H -- Token kedaluwarsa --> K[Refresh token jika didukung]
  K --> F
  H -- Akun/model dapat diganti --> L[Account/model/combo fallback jika dikonfigurasi]
  L --> D
  H -- Tidak dapat dipulihkan --> M[Kembalikan error provider]
```

## Mengapa tiap AI/provider berbeda?

Provider bukan sekadar nama model. Masing-masing dapat berbeda dalam:

- **Cara login:** OAuth authorization code/PKCE, device code, AWS OIDC, GitHub OAuth, atau API key.
- **Kredensial request:** Bearer token, header khusus seperti `x-api-key` atau `x-goog-api-key`, token tambahan, atau metadata akun/workspace.
- **Endpoint dan protokol:** OpenAI Chat Completions, OpenAI Responses, Anthropic Messages, Google `generateContent`, AWS EventStream, atau protokol khusus.
- **Bentuk request/response:** field, tool calling, reasoning, gambar, dan streaming tidak selalu seragam.
- **Refresh, quota, dan batas:** mekanisme refresh token, telemetry quota, rate limit, serta model yang tersedia berbeda.

OmniRoute menyatukan interface bagi klien sebisa mungkin, tetapi tidak menghapus perbedaan upstream. Karena itu ada konfigurasi registry, translator, executor, dan logika token khusus per provider.

## Provider dan jenis autentikasi

Registry runtime berada di `open-sse/config/providerRegistry.ts`. Kategori di bawah adalah panduan membaca konfigurasi, bukan jaminan semua model/fitur selalu aktif. Status koneksi, model yang muncul, dan metode login yang tersedia di dashboard adalah sumber kebenaran saat runtime.

### Provider dengan alur akun/OAuth atau token akun

| Provider (ID/prefix umum) | Alur/kredensial yang tampak di implementasi | Kekhususan request |
|---|---|---|
| **Claude / Claude Code** (`claude`, alias `cc`) | OAuth tersedia untuk koneksi Claude Code; terdapat juga konfigurasi API-key pada produk/konfigurasi terkait | Anthropic Messages format; header dan tool/prompt handling khusus. Bukan otomatis memakai cookie web claude.ai. |
| **OpenAI Codex** (`codex`, `cx`) | OAuth authorization-code dengan PKCE; callback lokal digunakan oleh CLI flow | Backend Codex memakai OpenAI Responses API. Executor memaksa streaming upstream pada jalur Responses normal, menangani instruksi/tools dan metadata workspace/quota. |
| **Gemini CLI** (`gemini-cli`, `gc` pada sejumlah model) | Google OAuth | Menggunakan Cloud Code internal API dan memperbarui project ID melalui `loadCodeAssist`; ini berbeda dari Gemini API key/AI Studio. |
| **Google Antigravity** (`antigravity`) | OAuth Google | Executor dan payload Google/Antigravity khusus; dapat mendukung beberapa model upstream melalui gateway itu. |
| **GitHub Copilot** (`github`, `gh`) | GitHub OAuth lalu credential/token Copilot | Executor khusus mengurus token/header Copilot dan format respons yang sesuai. |
| **Kiro / AWS CodeWhisperer** (`kiro`, `kr`) | AWS Builder ID/IDC device flow atau Google/GitHub social login pada layanan Kiro | Memanggil AWS CodeWhisperer streaming; respons binary AWS EventStream dikonversi menjadi SSE. Ada token refresh khusus Kiro. |
| **Qwen / Qwen Code** (`qwen`, `qw`) | Device-code/OAuth di layanan Qwen; registry juga mendukung API-key provider mode | Endpoint, header `X-Dashscope-*`, resource/region dan error quota/session khusus. Ada retry terbatas untuk kasus tertentu. |
| **Qoder** (`qoder`, `if`) | OAuth/integrasi akun Qoder | Executor Qoder khusus untuk endpoint/payload dan refresh sesuai konfigurasi layanan. |
| **Cursor** (`cursor`, `cu`) | Koneksi akun/token Cursor | Protokol ConnectRPC/protobuf dan checksum berbeda dari JSON OpenAI biasa; memakai executor/translator khusus. |
| **Kimi Coding** (`kimi-coding`, `kmc`) | OAuth/device authorization pada layanan Kimi Coding | Endpoint coding menggunakan format Anthropic Messages; berbeda dari provider Kimi umum yang memakai API key. |
| **KiloCode** (`kilocode`, `kc`) | OAuth device flow | API Kilo/OpenRouter-style; model dapat dirutekan lewat layanan Kilo. |
| **Cline** (`cline`, `cl`) | OAuth | Endpoint Cline kompatibel OpenAI; model katalog dapat berisi model dari banyak vendor lewat layanan Cline. |

Catatan: nama model yang disediakan gateway/aggregator (contohnya Copilot, Kilo, Cline) tidak selalu berarti koneksi OmniRoute langsung ke akun vendor model asal. Request pertama kali memakai layanan/provider yang tertera pada prefix model.

### Provider yang umumnya meminta API key

Berikut provider API-key yang tercantum di registry repository ini. Anda biasanya membuat/menyediakan key provider masing-masing di dashboard OmniRoute:

- **OpenAI API** (`openai`)
- **Anthropic API** (`anthropic`)
- **Gemini API / AI Studio** (`gemini`; executor juga punya jalur access-token bila koneksi OAuth yang sesuai disimpan)
- **OpenRouter** (`openrouter`)
- **Z.AI/GLM** (`glm`, `zai`)
- **Moonshot/Kimi** (`kimi`); Kimi Coding API-key variant (`kimi-coding-apikey`)
- **MiniMax** (`minimax`, `minimax-cn`)
- **DeepSeek** (`deepseek`)
- **Groq** (`groq`)
- **xAI/Grok** (`xai`)
- **Mistral** (`mistral`)
- **Perplexity** (`perplexity`)
- **Together AI** (`together`)
- **Fireworks AI** (`fireworks`)
- **Cerebras** (`cerebras`)
- **Cohere** (`cohere`)
- **NVIDIA NIM** (`nvidia`)
- **Nebius** (`nebius`)
- **SiliconFlow** (`siliconflow`)
- **Hyperbolic** (`hyperbolic`)
- **Hugging Face Inference** (`huggingface`)
- **Synthetic** (`synthetic`)
- **Kilo Gateway** (`kilo-gateway`)
- **Vertex AI** (`vertex`; konfigurasi kredensial/project/region dapat memiliki kebutuhan tambahan)
- **Alibaba/DashScope** (`alibaba`, `alicode`, `alicode-intl`, `bailian-coding-plan`)
- **LongCat** (`longcat`)
- **Ollama Cloud** (`ollama-cloud`)
- **Cloudflare Workers AI** (`cloudflare-ai`)
- **Scaleway** (`scaleway`)
- **AI/ML API** (`aimlapi`)
- **Puter** (`puter`; konfigurasi registry menyebut auth API-key/Bearer token—lihat halaman provider, jangan asumsikan anonymous access)
- **OpenAI-compatible / Anthropic-compatible custom provider nodes** (`openai-compatible-*`, `anthropic-compatible-*`): base URL, jenis API, dan key ditentukan pengguna.

Beberapa layanan menyediakan tier gratis, kredit percobaan, atau metode login berbeda. Itu adalah kebijakan provider yang dapat berubah, bukan janji OmniRoute bahwa layanan tersebut selalu gratis atau unlimited. Detail registry bisa bertambah; cek dashboard dan `open-sse/config/providerRegistry.ts` pada branch yang sedang Anda jalankan.

## Apa yang unik pada beberapa provider?

### Codex

- Login akun berjalan melalui OAuth, menggunakan authorization code dan PKCE.
- Executor mengirim ke backend Codex Responses, bukan endpoint OpenAI Chat Completions biasa.
- Request dinormalisasi agar sesuai schema Responses (misalnya `instructions`, `store=false`, reasoning effort, dan tools).
- Refresh token dan batas quota Codex mempunyai penanganan khusus.

File utama: `src/lib/oauth/services/codex.ts`, `src/lib/oauth/providers/codex.ts`, `open-sse/config/providerRegistry.ts`, `open-sse/executors/codex.ts`, `open-sse/services/tokenRefresh.ts`.

### Gemini CLI dibanding Gemini API

Keduanya bukan koneksi yang sama:

- **Gemini CLI** memakai login Google/OAuth dan Cloud Code API beserta project/metadata CLI.
- **Gemini API** biasanya memakai API key `x-goog-api-key` dan Gemini `generateContent`.

File executor Gemini CLI menyegarkan project ID dan token; jalur Gemini API menggunakan konfigurasi/provider berbeda.

File utama: `src/lib/oauth/providers/gemini.ts`, `open-sse/config/providerRegistry.ts`, `open-sse/executors/gemini-cli.ts`, `open-sse/executors/default.ts`.

### Kiro

- Bisa menggunakan AWS Builder ID/Identity Center device authorization atau social login yang didukung Kiro.
- Upstream memakai protokol AWS EventStream, bukan JSON/SSE standar.
- Executor membaca event, mengeluarkan text/tool call/usage, lalu membungkusnya menjadi SSE untuk klien.

File utama: `src/lib/oauth/services/kiro.ts`, `src/lib/oauth/providers/kiro.ts`, `open-sse/config/providerRegistry.ts`, `open-sse/executors/kiro.ts`.

### Claude

- Konfigurasi provider Claude dan Anthropic API-key adalah dua cara/koneksi yang perlu dibedakan.
- Claude Code OAuth dan Anthropic API key tidak identik dalam kuota, entitlement, endpoint, maupun headers.
- Format Messages dan tool calling perlu transformasi untuk klien OpenAI.

File utama: `src/lib/oauth/providers/claude.ts`, `open-sse/config/providerRegistry.ts`, `open-sse/translator/request/openai-to-claude.ts`, `open-sse/executors/default.ts`.

### GitHub Copilot, Cursor, Antigravity

Ketiganya memakai executor khusus karena token, protokol, header, atau bentuk request berbeda. Jangan menganggap mengganti prefix model saja menjadikan akses setara dengan API vendor asal.

File utama: `src/lib/oauth/providers/github.ts`, `src/lib/oauth/providers/cursor.ts`, `src/lib/oauth/providers/antigravity.ts`; executor terkait berada pada `open-sse/executors/github.ts`, `cursor.ts`, dan `antigravity.ts`.

## Daftar file penting yang terlibat

### Endpoint dan routing request

| File | Peran |
|---|---|
| `src/app/api/v1/chat/completions/route.ts` | Route HTTP OpenAI-compatible untuk chat; menjalankan inisialisasi translator/security guard lalu memanggil handler chat. |
| `src/app/api/v1/messages/route.ts` | Endpoint Messages-compatible yang juga masuk ke pipeline chat. |
| `src/app/api/v1/responses/route.ts` | Jalur OpenAI Responses API. |
| `src/sse/handlers/chat.ts` | Menerima body, memeriksa API key klien, menyelesaikan model/combo, memilih credentials dan menangani fallback akun. |
| `src/sse/services/model.ts` | Mengurai prefix/model menjadi provider dan model. |
| `src/sse/services/auth.ts` | Memilih credentials/koneksi provider untuk request. |
| `src/sse/handlers/chatHelpers.ts` | Helper resolusi model, provider credentials, proxy, pipeline gates, dan eksekusi. |

### OAuth dan penyimpanan credentials

| File | Peran |
|---|---|
| `src/app/api/oauth/[provider]/[action]/route.ts` | Route dinamis untuk aksi OAuth/device-code per provider. |
| `src/lib/oauth/providers.ts` | Facade: memilih provider OAuth, membuat auth data, exchange code, meminta/poll device token. |
| `src/lib/oauth/providers/index.ts` | Registry provider OAuth dan modul per provider. |
| `src/lib/oauth/providers/*.ts` | Konfigurasi flow, token exchange/mapping tiap provider. |
| `src/lib/oauth/services/*.ts` | Implementasi layanan/alur autentikasi khusus provider yang memerlukan service tersendiri. |
| `src/lib/db/providers.ts` | CRUD koneksi provider; menulis access/refresh token, tipe auth, status, dan metadata koneksi. |
| `src/lib/db/encryption.ts` | Enkripsi/dekripsi field credential koneksi pada penyimpanan lokal. |
| `src/lib/db/core.ts` | SQLite dan schema/migrasi penyimpanan. |
| `src/lib/db/secrets.ts` | Pengelolaan rahasia/secret database. |

### Provider config, translator, executor

| File | Peran |
|---|---|
| `open-sse/config/providerRegistry.ts` | Sumber utama provider ID/alias, format, endpoint, metode auth, header, model, OAuth metadata, dan executor name. |
| `open-sse/config/constants.ts` | Membuat konfigurasi runtime provider, memuat credential konfigurasi eksternal, serta endpoint OAuth yang dipakai layanan token. |
| `open-sse/config/credentialLoader.ts` | Opsional memuat client ID/secret dan OAuth URL dari `provider-credentials.json` di data directory; bukan tempat umum untuk token user provider. |
| `open-sse/translator/index.ts` | Memilih/mengorkestrasi penerjemah format request/response. |
| `open-sse/translator/request/*` | Konversi request dari format klien ke format provider. |
| `open-sse/translator/response/*` | Konversi response provider ke format klien. |
| `open-sse/handlers/chatCore.ts` | Core pipeline: translate, executor dispatch, token refresh/retry, stream conversion, usage dan logs. |
| `open-sse/executors/base.ts` | Perilaku umum URL/headers/fetch/timeout/retry. Access token atau API key dipasang sebagai header sesuai kredensial. |
| `open-sse/executors/default.ts` | Executor generik dengan variasi header/URL untuk provider umum. |
| `open-sse/executors/index.ts` | Memilih executor khusus atau fallback ke `DefaultExecutor`. |
| `open-sse/executors/<provider>.ts` | Penanganan khusus provider seperti Codex, Gemini CLI, Kiro, Cursor, Copilot, Antigravity, Qoder, dan lainnya. |
| `open-sse/services/tokenRefresh.ts` | Utilitas refresh access token provider (provider-specific behavior). |

### Fallback, keamanan, usage

| File | Peran |
|---|---|
| `open-sse/services/combo.ts` | Menjalankan model berurutan/strategi combo dan fallback sesuai konfigurasi. |
| `open-sse/services/accountFallback.ts` | Klasifikasi kegagalan dan ketersediaan akun. |
| `open-sse/services/rateLimitManager.ts` | Rate limit per provider/koneksi/model. |
| `src/domain/policyEngine.ts`, `src/domain/fallbackPolicy.ts` | Kebijakan routing/fallback pada domain. |
| `src/shared/utils/apiKey.ts`, `src/shared/utils/apiKeyPolicy.ts` | Validasi/aturan API key gateway klien, bukan token upstream provider. |
| `src/middleware/promptInjectionGuard.ts`, `src/shared/utils/inputSanitizer.ts` | Guard/sanitasi input pada jalur yang menggunakannya. |
| `src/lib/usageDb.ts`, `src/lib/usage/*`, `open-sse/utils/usageTracking.ts` | Penyimpanan usage, call logs dan normalisasi usage. |

## Format model yang dikirim klien

Banyak model memakai pola:

```text
<prefix-provider>/<model-id>
```

Contoh yang dapat ditemukan pada registry:

```text
cx/gpt-5.3-codex
 gc/gemini-3-flash-preview
 kr/claude-sonnet-4.5
 gh/gpt-5
 ds/deepseek-chat
```

Spasi di depan `gc/` pada contoh kedua hanya agar daftar mudah dibaca—**jangan sertakan spasi** ketika memasukkan ID model. Gunakan persis ID yang ditampilkan pada dashboard/catalog untuk versi aplikasi Anda. Sebagian model tidak memakai alias pendek atau format prefix tunggal yang sama; endpoint model/catalog adalah pemeriksaan runtime yang lebih akurat.

## Contoh request sederhana

Contoh ini memakai endpoint lokal. Ganti `<OMNIROUTE_KEY>` dengan key gateway jika Anda telah membuatnya/diwajibkan oleh konfigurasi, dan gunakan model yang benar-benar tersedia di dashboard.

```bash
curl http://localhost:20128/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <OMNIROUTE_KEY>' \
  -d '{
    "model": "cx/gpt-5.3-codex",
    "messages": [
      {"role": "user", "content": "Jelaskan fungsi router ini."}
    ],
    "stream": false
  }'
```

Alur autentikasi request itu:

```text
Authorization Bearer <OMNIROUTE_KEY>  → akses ke gateway OmniRoute (jika diperlukan)
Provider connection OAuth/API key     → akses OmniRoute ke provider upstream
```

Simpan kedua rahasia dengan aman. Jangan pernah mengirim provider token kepada aplikasi klien atau menaruhnya di log publik.

## Cara mengecek model/provider yang benar-benar tersedia

1. Buka dashboard → **Providers**. Pastikan koneksi terlihat aktif/valid.
2. Buka **Models/Catalog** atau halaman provider untuk melihat model yang tersedia pada koneksi tersebut.
3. Buka **Endpoints** untuk base URL dan API key gateway.
4. Pilih model dengan provider prefix yang sesuai, atau gunakan combo yang sudah dikonfigurasi.
5. Jika gagal, lihat **Logs**, **Usage**, **Health**, status quota, dan error connection.

Daftar statis di source code tidak memastikan akun Anda punya entitlement atau model tersebut tersedia pada upstream saat ini.

## OAuth, kuota, biaya, dan kepatuhan

- **OAuth bukan jalan pintas untuk menghilangkan kuota.** Pemakaian dibatasi entitlement, quota, rate limit dan kebijakan akun provider.
- **“Free” di katalog bukan SLA atau jaminan tetap gratis/unlimited.** Provider dapat mengubah tier, membatasi akun, atau mengubah endpoint/model.
- **API key mode biasanya ditagih oleh provider sesuai billing akun/key.** Periksa billing/provider console Anda.
- **Akun OAuth dapat memakai entitlement subscription/CLI tertentu**, tetapi jangan menyimpulkan semua penggunaan melalui OmniRoute tercakup subscription; syarat tiap provider berbeda.
- Request akan meninggalkan mesin OmniRoute ke upstream provider. Jangan mengirim data sensitif tanpa memahami kebijakan data provider.
- Fitur fallback/combo dapat mengirim request ke provider/model lain. Pastikan semua target combo diizinkan untuk data yang sama.
- Log request/payload terperinci mungkin menyimpan konten sensitif jika diaktifkan. Batasi akses ke dashboard, database, log, backup, dan direktori data.
- Bila instance diakses LAN/VPS, aktifkan autentikasi API, HTTPS/reverse proxy yang aman, firewall/IP allowlist, dan lindungi `DATA_DIR`. Jangan mengekspos gateway terbuka.
- OAuth token bisa dicabut atau kedaluwarsa. Refresh gagal berarti pengguna mungkin harus Connect/login ulang.

## Batas fallback

Fallback hanya berjalan untuk kondisi yang memang dikenali dan konfigurasi yang sesuai. Misalnya:

- provider memberi 401/403: executor/core dapat mencoba refresh apabila provider mendukung refresh;
- satu akun kena rate limit: dapat mencoba koneksi akun lain jika ada;
- model/provider gagal dalam combo: dapat mencoba langkah combo berikutnya jika strateginya mengizinkan;
- token invalid permanen, model tidak didukung, payload tidak kompatibel, atau semua koneksi habis: request tetap dapat gagal.

Pindah ke provider lain dapat berarti perubahan kualitas, fitur, privasi, latency, biaya dan aturan pemrosesan data.

## Istilah cepat

- **Provider:** layanan/adapter yang menerima request, misalnya `codex`, `gemini-cli`, `deepseek`, atau `openrouter`.
- **Model:** model spesifik di dalam provider, misalnya `gpt-5.3-codex`.
- **Connection:** satu akun/kredensial provider yang disimpan di OmniRoute. Satu provider bisa punya beberapa koneksi/akun.
- **OAuth access token:** kredensial sementara untuk memanggil API atas nama akun yang menyetujui login.
- **Refresh token:** kredensial yang dipakai untuk meminta access token baru bila diizinkan provider.
- **Executor:** adapter yang mengetahui cara mengirim request provider tertentu.
- **Translator:** kode yang mengubah format request/response antara klien dan provider.
- **Combo:** daftar model/provider dengan strategi urutan/balancing/fallback.
- **API key gateway:** key klien untuk melewati autentikasi OmniRoute; berbeda dari API key provider.

## Rujukan kode

- [Provider registry](../open-sse/config/providerRegistry.ts)
- [OAuth facade](../src/lib/oauth/providers.ts)
- [OAuth provider modules](../src/lib/oauth/providers/index.ts)
- [Chat-compatible route](../src/app/api/v1/chat/completions/route.ts)
- [Chat handler dan pemilihan model/kredensial](../src/sse/handlers/chat.ts)
- [Chat core dan translasi/eksekusi](../open-sse/handlers/chatCore.ts)
- [Base executor](../open-sse/executors/base.ts)
- [Executor registry](../open-sse/executors/index.ts)
- [Provider connection storage](../src/lib/db/providers.ts)
- [Credential encryption](../src/lib/db/encryption.ts)
- [API Reference](./API_REFERENCE.md)
- [Architecture overview](./ARCHITECTURE.md)
- [User Guide](./USER_GUIDE.md)
