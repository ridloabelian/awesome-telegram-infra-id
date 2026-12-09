<a id="top"></a>
<div align="center">

<img src="https://raw.githubusercontent.com/telegramdesktop/tdesktop/dev/Telegram/Resources/art/icon256.png" alt="Telegram Logo" width="130" />

<h1 align="center">Kitab Telegram ✈️ 🇮🇩<br><sub>(Infra Nol Rupiah)</sub></h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1000&color=229ED9&center=true&vCenter=true&width=640&lines=Bukan+Cuma+Chat%2C+Tapi+Infrastruktur;Penyimpanan+File+Eksperimental;Bot+%3D+Backend+%2B+CRM+%2B+Notifikasi;Bangun+Bisnis+Modal+Rp+0" alt="Typing SVG" />
</p>

Kumpulan *library*, *bot framework*, template, dan proyek *open-source* terbaik yang menjadikan **Telegram sebagai lapisan komunikasi berbiaya rendah** — bukan sekadar aplikasi chat, tapi webhook, penyimpanan file berbasis platform, CRM ringan, dan gateway notifikasi bermodal Rp 0.
Dibangun untuk solopreneur & developer Indonesia, di mana Telegram sudah jadi napas sehari-hari.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Stars](https://img.shields.io/github/stars/ridloabelian/awesome-telegram-infra-id?style=flat&color=229ED9)](https://github.com/ridloabelian/awesome-telegram-infra-id/stargazers)
[![Last Commit](https://img.shields.io/github/last-commit/ridloabelian/awesome-telegram-infra-id?style=flat&color=229ED9)](https://github.com/ridloabelian/awesome-telegram-infra-id/commits/main)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat)](LICENSE)

</div>

> **Audit:** Katalog repositori pihak ketiga diverifikasi **2026-12-05**; seksi **Telegram Serverless (`@tgcloud/cli@0.3.0`)** diverifikasi **2026-12-09**. Kuota dan kebijakan dapat berubah; cek [sumber resmi](https://core.telegram.org/bots/faq) & [dokumentasi serverless](https://core.telegram.org/bots/serverless) sebelum implementasi.
>
> **Disclaimer:** Proyek komunitas independen. Tidak berafiliasi dengan atau didukung oleh Telegram. Telegram dan logonya merupakan merek dagang pemiliknya. Patuhi Bot API Terms dan hindari spam/userbot abuse.

> 🗺️ **Bagian dari seri [Stack Nol Rupiah](https://github.com/ridloabelian/awesome-rp0-id)** — peta lengkap bootstrap gratisan Rp 0 untuk indie hacker Indonesia.

> 🔗 **Seri saudara:** [**Kitab Cloudflare**](https://github.com/ridloabelian/awesome-cloudflare-id) (edge/web) · [**Kitab Google**](https://github.com/ridloabelian/awesome-google-free-id) (automasi bisnis) · [**Kitab Supabase**](https://github.com/ridloabelian/awesome-supabase-id) (database/auth) · [**Kitab Oracle Cloud**](https://github.com/ridloabelian/awesome-oracle-free-id) (compute/self-hosting). **Telegram melengkapi semuanya sebagai lapisan komunikasi, notifikasi, Mini Apps, dan pengiriman file non-kritis.**

Telegram Bot API dapat digunakan gratis dengan **rate limit platform**, sementara file Telegram dapat membantu penyimpanan/pengiriman file non-kritis. Kombinasi ini berguna untuk webhook, CRM ringan, publikasi channel, alerting server, dan notifikasi — tetapi bukan pengganti database atau object storage produksi. Cocok banget untuk pasar Indonesia yang aktivitas bisnisnya banyak berpusat di chat.

**Kriteria Kurasi:**
- Menjadikan Telegram sebagai *tools* produktivitas, backend, atau infrastruktur.
- Gratis dijalankan (Bot API gratis; hosting bisa serverless/free tier).
- *Open-source*, aktif dirawat (tidak `Archived`), dan tidak bergantung pada endpoint yang telah ditutup.
- Relevan untuk solopreneur & developer Indonesia.

**Status kurasi:** `Official` = dikelola vendor/organisasi resmi · `Community` = proyek komunitas · `Experimental` = contoh/POC, audit sebelum produksi · `Archived` = read-only/tidak aktif. Lihat [audit katalog lengkap](CATALOG_AUDIT.md) (status, stars, last push, lisensi, dan sumber README upstream; baseline 2026-12-05 + update Telegram Serverless 2026-12-09).

---

## 💰 Kenapa Telegram = Infra Rp 0?

| Kapabilitas | Bagaimana | Batas |
|-------------|-----------|-------|
| **Bot API** | Webhook, command, inline | Gratis dengan [rate limit resmi](https://core.telegram.org/bots/faq#my-bot-is-hitting-limits-how-do-i-avoid-this) |
| **Telegram Serverless (`tgcloud`)** | V8 isolate + SQLite (DSL mirip Drizzle) + `cache`/`kv` + background `tasks` + cron `schedules` (UTC) + static Mini App di infra Telegram ([docs](https://core.telegram.org/bots/serverless)) | JS murni tanpa paket npm, tanpa timer (`setTimeout`), tanpa foreign key (`PRAGMA foreign_keys` off), tanpa native secrets store/log tail/custom domain/webhook publik eksternal; kuota & harga belum dipublikasikan |
| **Penyimpanan file** | Kirim file ke bot/channel | Bot API standar dibatasi 20 MB unduh / 50 MB unggah; self-hosted Local Bot API Server (`tdlib/telegram-bot-api`, misalnya di Oracle Always Free) menaikkan batas hingga 2 GB, tetap tanpa SLA storage |
| **Distribusi file** | `getFile` untuk pengambilan oleh backend | URL mengandung token bot; wajib diproksi di server, jangan dipublikasikan |
| **CRM ringan / log** | Pesan privat sebagai append-only log | Eksperimental; bukan database, tanpa query/transaksi/SLA |
| **CMS** | Channel + Instant View sebagai publikasi | Gratis |
| **Notifikasi** | Push alert instan ke HP via bot | Gratis, realtime |
| **Mini Apps** | Web app penuh di dalam Telegram | Hosting bawaan di `https://app<app_id>.tgcloud.ai/` (Telegram Serverless) atau hosting sendiri |

> ⚠️ **Catatan:** Selain hosting mandiri di **Cloudflare Workers**, **Google Apps Script**, atau **Oracle Always Free** (lihat seri saudara), Telegram kini menyediakan **Telegram Serverless (`@tgcloud/cli`)** yang langsung meng-host logika bot, SQLite, KV/cache, cron, dan Mini App di infrastruktur Telegram. Namun untuk **SSOT transaksi finansial/pembayaran, callback webhook eksternal (Midtrans/Xendit/GitHub), atau data sensitif yang butuh secret rotation & backup DB otomatis**, tetap pisahkan ke Cloudflare Workers/D1 atau VPS Anda dan hubungkan via `sdk.fetch`. Jangan simpan data sensitif tanpa enkripsi di channel — ini bukan pengganti database aman untuk data kritikal.

---

## Daftar Isi
- [💰 Kenapa Telegram = Infra Rp 0?](#-kenapa-telegram--infra-rp-0)
- [⚙️ Bot Framework (Node.js & TypeScript)](#️-bot-framework-nodejs--typescript)
- [🐍 Bot Framework (Python)](#-bot-framework-python)
- [🦀 Bot Framework (Go & Rust) & Self-Hosted Bot API](#-bot-framework-go--rust--self-hosted-bot-api)
- [☁️ Bot Serverless (Rp 0 Hosting)](#️-bot-serverless-rp-0-hosting)
- [🔔 Notifikasi, Alerting & CI/CD](#-notifikasi-alerting--cicd)
- [💾 Penyimpanan File & Utilitas Transfer (Eksperimental)](#-penyimpanan-file--utilitas-transfer-eksperimental)
- [🖼️ Distribusi Gambar & File via Proxy Aman](#️-distribusi-gambar--file-via-proxy-aman)
- [🤖 Bot AI (ChatGPT, Claude & Gemini)](#-bot-ai-chatgpt-claude--gemini)
- [📱 Mini Apps (Web App)](#-mini-apps-web-app)
- [📚 Referensi](#-referensi)
- [📄 Template Siap Pakai](#-template-siap-pakai)

---

## ⚙️ Bot Framework (Node.js & TypeScript)
Kerangka kerja untuk membangun bot dan klien Telegram dengan JavaScript/TypeScript.

| Nama | Deskripsi |
|------|-----------|
| [telegraf/telegraf](https://github.com/telegraf/telegraf) ![](https://img.shields.io/github/stars/telegraf/telegraf?style=flat&label=%E2%98%85&color=229ED9) | *Bot framework* modern dan matang untuk Node.js; kaya middleware dan teruji di produksi. |
| [grammyjs/grammY](https://github.com/grammyjs/grammY) ![](https://img.shields.io/github/stars/grammyjs/grammY?style=flat&label=%E2%98%85&color=229ED9) | *Bot framework* TypeScript generasi baru; cepat, ringan, ekosistem plugin luas, dan siap jalan di runtime serverless. |
| [yagop/node-telegram-bot-api](https://github.com/yagop/node-telegram-bot-api) ![](https://img.shields.io/github/stars/yagop/node-telegram-bot-api?style=flat&label=%E2%98%85&color=229ED9) | Wrapper klasik Telegram Bot API untuk Node.js yang ringan dan sederhana untuk membangun bot dengan cepat. |
| [bot-base/telegram-bot-template](https://github.com/bot-base/telegram-bot-template) ![](https://img.shields.io/github/stars/bot-base/telegram-bot-template?style=flat&label=%E2%98%85&color=229ED9) | Template bot siap pakai berbasis grammY dengan struktur proyek rapi. |
| [MTKruto/MTKruto](https://github.com/MTKruto/MTKruto) ![](https://img.shields.io/github/stars/MTKruto/MTKruto?style=flat&label=%E2%98%85&color=229ED9) | Library MTProto TypeScript lintas-runtime (Node.js, Deno, Bun, Browser, dan Cloudflare Workers) untuk klien & bot Telegram. |

## 🐍 Bot Framework (Python)
Untuk pengguna Python — dari Bot API *async* modern hingga MTProto.

| Nama | Deskripsi |
|------|-----------|
| [python-telegram-bot/python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot) ![](https://img.shields.io/github/stars/python-telegram-bot/python-telegram-bot?style=flat&label=%E2%98%85&color=229ED9) | Library Python paling populer dan lengkap untuk Bot API dengan dokumentasi sangat detail. |
| [aiogram/aiogram](https://github.com/aiogram/aiogram) ![](https://img.shields.io/github/stars/aiogram/aiogram?style=flat&label=%E2%98%85&color=229ED9) | Framework Bot API Python modern berbasis `asyncio` penuh, modular, dan mendukung router/FSM. |
| [eternnoir/pyTelegramBotAPI](https://github.com/eternnoir/pyTelegramBotAPI) ![](https://img.shields.io/github/stars/eternnoir/pyTelegramBotAPI?style=flat&label=%E2%98%85&color=229ED9) | Library `pyTelegramBotAPI` (`telebot`) yang simpel dan intuitif untuk prototipe cepat maupun produksi. |
| [Lonami/Telethon](https://codeberg.org/Lonami/Telethon) *(Codeberg)* | Library MTProto Python async untuk bot maupun akun user; resmi bermigrasi dari GitHub (`LonamiWebs/Telethon` diarsipkan) ke Codeberg. |
| [kurigram-org/kurigram](https://github.com/kurigram-org/kurigram) ![](https://img.shields.io/github/stars/kurigram-org/kurigram?style=flat&label=%E2%98%85&color=229ED9) | Fork Pyrogram yang aktif dirawat dengan dukungan fitur Telegram terbaru (pengganti `pyrogram/pyrogram` yang telah diarsipkan). |

## 🦀 Bot Framework (Go & Rust) & Self-Hosted Bot API
*Binary tunggal hemat RAM untuk VPS gratis (seperti Oracle Always Free) serta server Bot API resmi.*

| Nama | Deskripsi |
|------|-----------|
| [tdlib/telegram-bot-api](https://github.com/tdlib/telegram-bot-api) ![](https://img.shields.io/github/stars/tdlib/telegram-bot-api?style=flat&label=%E2%98%85&color=229ED9) | Server Telegram Bot API lokal resmi (`Official`). Menjalankan sendiri server ini menaikkan batas file Bot API dari 20 MB/50 MB menjadi hingga 2 GB dan membuka opsi port webhook lokal. |
| [tdlib/td](https://github.com/tdlib/td) ![](https://img.shields.io/github/stars/tdlib/td?style=flat&label=%E2%98%85&color=229ED9) | Telegram Database Library (`Official`) lintas platform untuk membangun klien MTProto berkinerja tinggi. |
| [tucnak/telebot](https://github.com/tucnak/telebot) ![](https://img.shields.io/github/stars/tucnak/telebot?style=flat&label=%E2%98%85&color=229ED9) | Framework bot Telegram populer di Go; menghasilkan satu binary kecil dan hemat memori. |
| [go-telegram/bot](https://github.com/go-telegram/bot) ![](https://img.shields.io/github/stars/go-telegram/bot?style=flat&label=%E2%98%85&color=229ED9) | Framework Bot API Go tanpa dependency eksternal, ringan, dan idiomatik. |
| [teloxide/teloxide](https://github.com/teloxide/teloxide) ![](https://img.shields.io/github/stars/teloxide/teloxide?style=flat&label=%E2%98%85&color=229ED9) | Framework bot Telegram ergonomis untuk Rust dengan konsumsi memori sangat rendah dan type-safety kuat. |

## ☁️ Bot Serverless (Rp 0 Hosting)
Deploy bot tanpa mengelola server/VPS — baik langsung di infrastruktur resmi Telegram (**Telegram Serverless**) maupun di **Cloudflare Workers**, Edge Runtime, atau **Google Apps Script**.

| Nama | Deskripsi |
|------|-----------|
| [Telegram Serverless (`@tgcloud/cli`)](https://core.telegram.org/bots/serverless) ![](https://img.shields.io/badge/Official-MIT%20CLI-229ED9?style=flat) | Platform serverless resmi Telegram (`0.3.0`): V8 isolate + SQLite per-bot (`sdk/db`) + `cache`/`kv` + `tasks`/cron UTC + hosting Mini App (`app<id>.tgcloud.ai`), dikelola dari CLI maupun `@BotFather`. |
| [cvzi/telegram-bot-cloudflare](https://github.com/cvzi/telegram-bot-cloudflare) ![](https://img.shields.io/github/stars/cvzi/telegram-bot-cloudflare?style=flat&label=%E2%98%85&color=229ED9) | Contoh minimal bot Telegram di Cloudflare Workers. Titik awal cepat untuk bot serverless Rp 0. |
| [grammyjs/examples](https://github.com/grammyjs/examples) ![](https://img.shields.io/github/stars/grammyjs/examples?style=flat&label=%E2%98%85&color=229ED9) | Kumpulan setup resmi grammY untuk berbagai runtime gratis seperti Deno Deploy, Vercel, AWS Lambda, dan Supabase Edge Functions. |
| [tuanpb99/cf-worker-telegram](https://github.com/tuanpb99/cf-worker-telegram) ![](https://img.shields.io/github/stars/tuanpb99/cf-worker-telegram?style=flat&label=%E2%98%85&color=229ED9) | Cloudflare Worker sebagai *proxy transparan* untuk Telegram Bot API saat akses langsung terbatas atau butuh middleware. |
| [telegrambotindonesia/GAS-Lib-v3](https://github.com/telegrambotindonesia/GAS-Lib-v3) ![](https://img.shields.io/github/stars/telegrambotindonesia/GAS-Lib-v3?style=flat&label=%E2%98%85&color=229ED9) | Library Google Apps Script untuk Bot API buatan komunitas Indonesia; jalankan bot tanpa VPS bersama Google Sheets. |

### Perbandingan: Telegram Serverless (`tgcloud`) vs Cloudflare Workers + D1

| Aspek | Telegram Serverless (`tgcloud 0.3.0`) | Cloudflare Workers + D1 + Assets |
|---|---|---|
| **Runtime & Ekosistem** | V8 isolate JavaScript murni di `tgcloud/`; **tanpa npm packages**, tanpa `setTimeout`/`Buffer`, tanpa Wasm | V8 isolate penuh (`workerd`) + `nodejs_compat`, bundle npm/TS bebas via Wrangler/esbuild |
| **Auth & Webhook** | `allowed_updates` otomatis sinkron dengan file `handlers/*.js`; `ctx.initData` Mini App otomatis terverifikasi sebelum kode jalan | Harus `setWebhook` + `secret_token` + verifikasi HMAC `initData` sendiri di Worker |
| **Database & KV** | SQLite per-bot (`sdk/db` mirip Drizzle, **tanpa foreign key**, tanpa CLI dump/export) + `cache` & `kv` (max 64 KB/value) | Cloudflare D1 (SQLite global + Time Travel/export backup), Durable Objects, KV, dan R2 |
| **Background Jobs & Cron** | `tasks.enqueue` (at-most-once, max 24 jam, max 10/run) + cron 5-field **UTC** serial di `tgcloud.jsonc` | Cron Triggers (multi-schedule), Cloudflare Queues, & Workflows dengan retry |
| **Secrets & Observability** | **Belum ada** native secrets store (`env`) maupun `tgcloud logs` / live log tail; `console.*` tampil pada `npx tgcloud run` | `wrangler secret put`, environment staging/prod, serta `wrangler tail` & Logpush |
| **Webhook Publik & Domain** | Hosting statis di `app<app_id>.tgcloud.ai` & `endpoints/` khusus Mini App; **tidak menerima** webhook HTTP publik (payment/GitHub) | Custom domain penuh, REST API publik, OAuth callback, dan penerima webhook pihak ketiga |
| **Paling Cocok Untuk** | Bot & Mini App Telegram-native yang ingin nol setup infra/auth `initData` dalam hitungan menit | Backend web/SaaS, SSOT finansial/transaksi, penerima payment callback, atau logika butuh paket npm & observability penuh |

## 🔔 Notifikasi, Alerting & CI/CD
*Jadikan Telegram sebagai saluran alert gratis untuk server, cron job, Prometheus, dan pipeline GitHub Actions.*

| Nama | Deskripsi |
|------|-----------|
| [appleboy/telegram-action](https://github.com/appleboy/telegram-action) ![](https://img.shields.io/github/stars/appleboy/telegram-action?style=flat&label=%E2%98%85&color=229ED9) | GitHub Action untuk mengirim notifikasi status build, rilis, atau deploy CI/CD langsung ke chat/grup Telegram. |
| [rahiel/telegram-send](https://github.com/rahiel/telegram-send) ![](https://img.shields.io/github/stars/rahiel/telegram-send?style=flat&label=%E2%98%85&color=229ED9) | Perkakas CLI Python untuk mengirim pesan dan file ke Telegram dari terminal, skrip backup, atau cron job. |
| [inCaller/prometheus_bot](https://github.com/inCaller/prometheus_bot) ![](https://img.shields.io/github/stars/inCaller/prometheus_bot?style=flat&label=%E2%98%85&color=229ED9) | Bot Telegram berbasis Go untuk meneruskan alert Prometheus Alertmanager secara realtime ke tim Anda. |

## 💾 Penyimpanan File & Utilitas Transfer (Eksperimental)
Eksperimen memanfaatkan file Telegram sebagai penyimpanan atau transfer aset non-kritis. **Bukan pengganti Drive/S3/R2**, tidak memiliki SLA, dan tunduk pada kebijakan platform.

| Nama | Deskripsi |
|------|-----------|
| [iyear/tdl](https://github.com/iyear/tdl) ![](https://img.shields.io/github/stars/iyear/tdl?style=flat&label=%E2%98%85&color=229ED9) | Toolkit CLI Go berkecepatan tinggi untuk mengunduh, mengunggah, meneruskan, dan mengekspor file/pesan Telegram. |
| [caamer20/Telegram-Drive](https://github.com/caamer20/Telegram-Drive) ![](https://img.shields.io/github/stars/caamer20/Telegram-Drive?style=flat&label=%E2%98%85&color=229ED9) | Aplikasi desktop open-source (Tauri, Rust, React) yang memanfaatkan Telegram sebagai ruang penyimpanan file non-kritis bergaya Drive. |
| [ebinxavier/telegramCloudStorage](https://github.com/ebinxavier/telegramCloudStorage) ![](https://img.shields.io/github/stars/ebinxavier/telegramCloudStorage?style=flat&label=%E2%98%85&color=229ED9) | Eksperimen antarmuka penyimpanan file memanfaatkan Telegram File Upload API. |

## 🖼️ Distribusi Gambar & File via Proxy Aman
Distribusikan gambar atau file melalui backend/proxy yang menyembunyikan token. Jangan gunakan URL Bot API bertoken sebagai URL publik. Upload anonim Telegraph resmi ditutup sejak September 2024, sehingga solusi aktif modern menggunakan backend **Telegram Bot API Channel** (atau R2/S3) di balik Cloudflare Pages/Workers.

| Nama | Deskripsi |
|------|-----------|
| [MarSeventh/CloudFlare-ImgBed](https://github.com/MarSeventh/CloudFlare-ImgBed) ![](https://img.shields.io/github/stars/MarSeventh/CloudFlare-ImgBed?style=flat&label=%E2%98%85&color=229ED9) | Solusi hosting gambar dan file open-source di Cloudflare Pages/Workers yang mendukung backend Telegram Bot API, Cloudflare R2, S3, dan WebDAV lengkap dengan autentikasi & panel manajemen. |
| [cf-pages/Telegraph-Image](https://github.com/cf-pages/Telegraph-Image) ![](https://img.shields.io/github/stars/cf-pages/Telegraph-Image?style=flat&label=%E2%98%85&color=229ED9) | Solusi image hosting di Cloudflare Pages dengan backend Telegram Channel via Bot API (`TG_Bot_Token` & `TG_Chat_ID` disimpan aman di environment Cloudflare). |

## 🤖 Bot AI (ChatGPT, Claude & Gemini)
Jadikan bot Telegram sebagai antarmuka AI pribadi Anda.

| Nama | Deskripsi |
|------|-----------|
| [tbxark/ChatGPT-Telegram-Workers](https://github.com/tbxark/ChatGPT-Telegram-Workers) ![](https://img.shields.io/github/stars/tbxark/ChatGPT-Telegram-Workers?style=flat&label=%E2%98%85&color=229ED9) | Deploy bot AI Telegram multi-model di Cloudflare Workers (atau Vercel/Docker), serverless Rp 0. |
| [father-bot/chatgpt_telegram_bot](https://github.com/father-bot/chatgpt_telegram_bot) ![](https://img.shields.io/github/stars/father-bot/chatgpt_telegram_bot?style=flat&label=%E2%98%85&color=229ED9) | Bot AI Python populer dengan dukungan ChatGPT & Claude, streaming balasan, mode peran, dan transkripsi suara. |
| [yym68686/ChatGPT-Telegram-Bot](https://github.com/yym68686/ChatGPT-Telegram-Bot) ![](https://img.shields.io/github/stars/yym68686/ChatGPT-Telegram-Bot?style=flat&label=%E2%98%85&color=229ED9) | Bot AI Telegram multi-model (OpenAI, Gemini, Claude, Groq) dengan fitur web search dan pemrosesan gambar. |
| [H-T-H/Gemini-Telegram-Bot](https://github.com/H-T-H/Gemini-Telegram-Bot) ![](https://img.shields.io/github/stars/H-T-H/Gemini-Telegram-Bot?style=flat&label=%E2%98%85&color=229ED9) | Bot Telegram khusus Google Gemini API berbasis Python/Docker; cocok dipadukan dengan free tier Google AI Studio (lihat Kitab Google). |

## 📱 Mini Apps (Web App)
Bangun aplikasi web penuh yang berjalan di dalam Telegram.

| Nama | Deskripsi |
|------|-----------|
| [Telegram-Mini-Apps/tma.js](https://github.com/Telegram-Mini-Apps/tma.js) ![](https://img.shields.io/github/stars/Telegram-Mini-Apps/tma.js?style=flat&label=%E2%98%85&color=229ED9) | Paket SDK TypeScript, contoh, dan dokumentasi modern untuk membangun Telegram Mini Apps. |
| [Telegram-Mini-Apps/reactjs-template](https://github.com/Telegram-Mini-Apps/reactjs-template) ![](https://img.shields.io/github/stars/Telegram-Mini-Apps/reactjs-template?style=flat&label=%E2%98%85&color=229ED9) | Template starter Mini App siap pakai menggunakan React, TypeScript, Vite, dan `tma.js`. |
| [telegram-mini-apps-dev/TelegramUI](https://github.com/telegram-mini-apps-dev/TelegramUI) ![](https://img.shields.io/github/stars/telegram-mini-apps-dev/TelegramUI?style=flat&label=%E2%98%85&color=229ED9) | Pustaka komponen React yang meniru antarmuka native Telegram (iOS & Android) untuk Mini Apps. |
| [deptyped/notepher-bot](https://github.com/deptyped/notepher-bot) ![](https://img.shields.io/github/stars/deptyped/notepher-bot?style=flat&label=%E2%98%85&color=229ED9) | Contoh nyata Mini App pencatat (*note-taking*) di dalam Telegram. |

## 📚 Referensi
Kumpulan sumber daya dan awesome-list Telegram terbesar.

| Nama | Deskripsi |
|------|-----------|
| [ebertti/awesome-telegram](https://github.com/ebertti/awesome-telegram) ![](https://img.shields.io/github/stars/ebertti/awesome-telegram?style=flat&label=%E2%98%85&color=229ED9) | Koleksi besar grup, channel, bot, dan library Telegram (berbahasa Inggris). |
| [DenisIzmaylov/awesome-telegram-bots](https://github.com/DenisIzmaylov/awesome-telegram-bots) ![](https://img.shields.io/github/stars/DenisIzmaylov/awesome-telegram-bots?style=flat&label=%E2%98%85&color=229ED9) | Kumpulan contoh, library, dan starter-kit khusus pengembangan Bot Telegram. |

## 📄 Template Siap Pakai
Pola paling umum untuk memakai Telegram sebagai infra. Buat bot via [@BotFather](https://t.me/botfather) untuk dapat token dan simpan hanya di environment variable/secret manager (jangan pernah commit token ke git).

### 1. Kirim Notifikasi ke HP (dari script apa pun)
```bash
# Simpan kredensial sebagai env var (jangan hardcode di repo atau riwayat shell publik):
# export TELEGRAM_BOT_TOKEN="..." TELEGRAM_CHAT_ID="..."
curl -sS -X POST "https://api.telegram.org/bot${TELEGRAM_BOT_TOKEN}/sendMessage" \
  --data-urlencode "chat_id=${TELEGRAM_CHAT_ID}" \
  --data-urlencode "text=🔔 Deploy sukses! Server online ✅"

# Cara dapat CHAT_ID: kirim pesan ke bot Anda, lalu cek getUpdates sementara:
# curl -sS "https://api.telegram.org/bot${TELEGRAM_BOT_TOKEN}/getUpdates"
```

### 2. Pengambilan File via Proxy Aman di Cloudflare Worker (token tetap rahasia)
```javascript
// PENTING: URL file Telegram mengandung BOT_TOKEN dan tidak boleh dikirim ke browser/klien.
// Simpan BOT_TOKEN dan PROXY_KEY sebagai Cloudflare Worker Secrets.
export default {
  async fetch(request, env) {
    if (request.headers.get('X-Proxy-Key') !== env.PROXY_KEY) {
      return new Response('Unauthorized', { status: 401 });
    }
    const fileId = new URL(request.url).searchParams.get('file_id') ?? '';
    if (!/^[A-Za-z0-9_-]{10,160}$/.test(fileId)) {
      return new Response('Invalid file_id', { status: 400 });
    }

    const metaRes = await fetch(
      `https://api.telegram.org/bot${env.BOT_TOKEN}/getFile?file_id=${encodeURIComponent(fileId)}`
    );
    if (!metaRes.ok) return new Response('Upstream error', { status: 502 });

    const meta = await metaRes.json();
    const filePath = meta?.result?.file_path;
    if (!meta?.ok || typeof filePath !== 'string' || filePath.includes('..') || !/^[A-Za-z0-9_./-]+$/.test(filePath)) {
      return new Response('File not found', { status: 404 });
    }

    const fileRes = await fetch(`https://api.telegram.org/file/bot${env.BOT_TOKEN}/${filePath}`);
    if (!fileRes.ok) return new Response('Failed to fetch file', { status: 502 });

    return new Response(fileRes.body, {
      headers: {
        'Content-Type': fileRes.headers.get('Content-Type') || 'application/octet-stream',
        'Cache-Control': 'private, max-age=300',
        'X-Content-Type-Options': 'nosniff',
      },
    });
  },
};
```

### 3. Bot Webhook di Cloudflare Worker dengan Verifikasi Secret Token (Rp 0)
```javascript
// Daftarkan webhook sekali dengan secret_token acak (simpan di Worker secret WEBHOOK_SECRET):
// curl -sS -X POST "https://api.telegram.org/bot${TELEGRAM_BOT_TOKEN}/setWebhook" \
//   -H "Content-Type: application/json" \
//   -d '{"url":"https://bot.example.workers.dev","secret_token":"<SECRET_ACAK>"}'
export default {
  async fetch(request, env) {
    if (request.method !== 'POST') return new Response('OK');
    if (request.headers.get('X-Telegram-Bot-Api-Secret-Token') !== env.WEBHOOK_SECRET) {
      return new Response('Unauthorized', { status: 401 });
    }

    const update = await request.json();
    const msg = update.message;
    if (msg?.text) {
      await fetch(`https://api.telegram.org/bot${env.BOT_TOKEN}/sendMessage`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ chat_id: msg.chat.id, text: `Anda bilang: ${msg.text}` }),
      });
    }
    return new Response('OK');
  },
};
```

### 4. Channel sebagai Append-only Log Eksperimental (bukan database)
```javascript
// Hanya untuk log non-kritis/eksperimen. Jangan gunakan untuk PII, transaksi, antrean, atau source of truth.
// Untuk data aplikasi gunakan D1, Supabase, PostgreSQL, atau database lain yang punya query, backup, dan SLA.
async function simpanData(token, channelId, data) {
  const res = await fetch(`https://api.telegram.org/bot${token}/sendMessage`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ chat_id: channelId, text: JSON.stringify(data) }),
  });
  if (!res.ok) throw new Error(`Telegram API error: ${res.status}`);
}
// Jangan bergantung pada getUpdates sebagai mekanisme pembacaan database/riwayat permanen.
```

### 5. Bot + SQLite + Cron di Telegram Serverless (`@tgcloud/cli@0.3.0`)
```javascript
// 1) Aktifkan Serverless di @BotFather -> bot Anda -> Serverless
// 2) Scaffold & login: npm create @tgcloud/bot my_bot && cd my_bot && npx tgcloud login

// tgcloud/schema.js (tanpa .references() / foreignKey())
import { table, integer } from 'sdk/db';

export const counters = table('counters', {
  chatId: integer('chat_id').primaryKey(),
  seen: integer('seen').notNull().default(0),
});
```
```javascript
// tgcloud/handlers/message.js (import relatif wajib berakhiran .js)
import { api, db } from 'sdk';
import { sql } from 'sdk/db';
import { counters } from '../schema.js';

export default async function (message) {
  const [row] = await db.insert(counters)
    .values({ chatId: message.chat.id, seen: 1 })
    .onConflictDoUpdate({
      target: counters.chatId,
      set: { seen: sql`${counters.seen} + 1` },
    })
    .returning()
    .run();

  await api.sendMessage({
    chat_id: message.chat.id,
    text: `Halo! Sudah ${row.seen} pesan tercatat.`,
  });
}
```
```jsonc
// tgcloud.jsonc — cron 5-field selalu UTC
{
  "$schema": "./node_modules/@tgcloud/cli/schema/tgcloud.json",
  "schedules": {
    "daily-digest": { "task": "sendDigest", "cron": "0 6 * * *" }
  }
}
// Deploy & migrasi DB terpisah: npx tgcloud push && npx tgcloud migrate
```

### Checklist Keamanan Produksi
- Selalu verifikasi header `X-Telegram-Bot-Api-Secret-Token` pada endpoint webhook agar pihak luar tidak bisa memalsukan update.
- Selalu proksi endpoint `getFile` melalui server/Worker dengan otorisasi internal; jangan pernah memaparkan `BOT_TOKEN` ke klien atau log publik.
- Untuk Mini Apps, selalu validasi tanda tangan HMAC-SHA256 `initData` di backend sebelum memercayai identitas pengguna.
- Jangan simpan PII, kredensial, atau data sensitif tanpa enkripsi di chat/channel Telegram.

---

## 🤝 Kontribusi
Menemukan *tools* Telegram menarik lainnya? Silakan buat *Pull Request*! Baca dulu [panduan kontribusi](CONTRIBUTING.md).

<a href="https://github.com/ridloabelian/awesome-telegram-infra-id/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=ridloabelian/awesome-telegram-infra-id" alt="Contributors" />
</a>

## 📜 Lisensi
Lisensi MIT - [Ridlo Abelian](https://github.com/ridloabelian)

---

<div align="center">

<a href="#top">⬆️ Kembali ke Atas</a>

</div>
