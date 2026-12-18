# Alexandr Kokh

**Mobile & Applied AI Engineer** · 4+ Years Commercial Experience · Flutter, Native iOS / C++ Bridges & Production LLM Systems

I build native-bridged mobile and web products (**Flutter**, **Swift / Core ML**, **C++ via Dart FFI**) and run server-side LLM pipelines backed by regression evaluations, database isolation, and predictable unit economics. Published two AI apps to the App Store (**Lova**, **Neli**) and around 30 mobile releases overall across the App Store and Google Play.

- **Engineering Portfolio (EN / RU):** [alexandrkokh.vercel.app](https://alexandrkokh.vercel.app/)
- **Resume / CV (PDF):** [Alexandr_Kokh_CV.pdf](https://alexandrkokh.vercel.app/Alexandr_Kokh_CV.pdf)
- **Contacts:** [LinkedIn](https://www.linkedin.com/in/alexandrkokh/) · [Telegram `@simplesanya`](https://t.me/simplesanya) · [alexandrkokh@icloud.com](mailto:alexandrkokh@icloud.com)

---

### Selected Production & Systems Work

- **[Lova](https://apps.apple.com/app/lova-couples-app/id6794865457)** ([withlova.com](https://withlova.com/)) – Production AI couples app on iOS & Android.
  - **4.5× Faster TTFT (`~5.0s → ~1.1s`):** timeline tracing pinpointed pre-prompt delay in sequential PostgreSQL context reads across a regional hop; co-located the Deno/TypeScript Edge Function with the DB and parallelized SQL reads.
  - **Controlled LLM Contour:** 193-scenario safety regression eval (caught a `180/193 → 176/193` prompt drop pre-release, rolled back, and moved hard rules into deterministic code), DB prompt versioning, per-request cost caps, strict PostgreSQL RLS + `*_wall.test.ts`, Swift WidgetKit, RevenueCat webhooks, and `~2,000` automated tests.
- **[W3 Wallet](https://play.google.com/store/apps/details?id=app.w3wallet.w3wallet)** – Commercial multi-chain crypto client on Google Play (`2 years` owning the Flutter client).
  - Integrated `6` blockchain networks (`Bitcoin`, `Ethereum`, `Solana`, `TRON`, `TON`, `Algorand`), bridged C++ **Trust Wallet Core** via **Dart FFI** (`ffigen`, Protobuf, manual native memory cleanup) with `0` keys in Dart, built two-step ERC-20 `approve → swap` & EVM revert decoding, WalletConnect v2 / Solana signing, and remediated an external security audit.
- **[Bureau of Repeats](https://bureau-of-repeats.vercel.app/)** ([Methodology & Holdout](https://bureau-of-repeats.vercel.app/methodology)) – Cost-gated bilingual GitHub AI observatory (Next.js, TypeScript, Supabase RLS, GitHub Actions).
  - `$0` deterministic prefilter (`-20%` noise, `0` false negatives) → strict JSON Schema LLM with budget circuit breaker → `0.80` confidence gate + `/admin` HITL. Verified on an untouched `100`-repo holdout: **`98.0%`** precision at **`$0.13 / 1,000`** repos, cutting manual review from `92%` to `25%`.
- **[Neli](https://apps.apple.com/us/app/neli-nail-art-try-on/id6835183257)** – Real-time iOS computer vision app on the App Store.
  - Working camera prototype in `2 days` → App Store release. Trained a custom **PyTorch** nail segmentation network (IoU), converted to **Core ML + Apple Vision + Core Image** in Swift, and streamed zero-copy frames via **Pigeon** into a Flutter `Texture` widget (`~30 FPS`, `p95 ~21 ms`, `$0/frame`).
- **[Happy House (JS Global)](https://jsglobal.by/en/mobile-app-development-for-property-management-company/)** – Commercial B2B/B2C PropTech platform (`−40%` dispatch calls, `−30%` ticket handling time, `85%+` user satisfaction).
  - Unified `3`-role platform: resident mobile app (live-status tickets, dispatcher chat, polls, Firebase push), auto-assigned technician workflow by address & category, and solo-built **Flutter Web** dispatcher/supervisor console with RBAC, live WebSockets, and isolated dev/prod flavors.
- **Radio-Voice ("ALLO")** – Hardware PTT & Realtime Voice AI bridge.
  - Process-isolated Python `PortAudio / CoreAudio` audio workers decoupled from active OpenAI Realtime SSL/WebSocket threads, `400 ms` pre-roll local VAD, macOS Keychain secret isolation, and physical walkie-talkie keying via **Arduino Nano** serial PTT.

---

### Core Stack

- **Mobile & Native:** Flutter (iOS, Android, Web), Dart, Riverpod, BLoC, Clean Architecture, Swift, Core ML, Apple Vision, WidgetKit, Pigeon, C++ via Dart FFI (`ffigen`, Protobuf)
- **Applied AI & Voice/Vision:** Production LLM pipelines, JSON Schema Structured Outputs, regression eval suites, prompt versioning, cost controls, OpenAI Realtime API, local VAD, PyTorch, FAISS
- **Backend & Delivery:** TypeScript, Deno, Next.js, Python, FastAPI, PostgreSQL (RLS, RPC), Supabase, Firebase, WebSockets, SSE, Codemagic CI/CD, GitHub Actions
