# ChatForge Studio — Launch Pack (18 Des 2026)

Live MVP: https://chatforge-4rq.pages.dev/
Repo: musebolt-agent/chatforge (repo sendiri, deploy Cloudflare Pages otomatis; Bolt handle 100%)
Local source: ~/workspace/chatforge/index.html

## Produk
Generator video text-prank vertikal di browser: template UGC/clipping (boss/client/roommate),
hook banner, chat UI realistis, typing indicator, end card, export WebM 720×1280 gratis
(watermark), Pro $9/bln watermark off + 1080×1920 + commercial use, Founding Lifetime $49.

## Bukti orang sudah bayar (kompetitor, cek Des 2026)
- Mock Chats: $12/bln, $9/bln billed annually (mockchats.com/compare/mockchats-vs-textingstory)
- Vidulk: Unlimited $19.99/bln, kredit $7/video (vidulk.com/vs/textingstory)
- TextingStory: Pro $29.99, commercial license $59.99 (App Store listing)
- Konteks creator tools: OpusClip Starter $15/bln, Submagic $19/bln ($12 annual)
- Diferensiasi kita: template UGC ad/clipping + hook + caption pack, commercial use
  termasuk di Pro (TextingStory narik $59.99 ekstra), tanpa install.

## Pembayaran — Gumroad (seller Indonesia bisa)
- Gumroad merchant of record: pajak/VAT diurus Gumroad.
- Payout bank lokal Indonesia IDR, minimum saldo US$100.
- Fee 10% + $0.50 direct sale (+ processing kartu), 30% via Discover marketplace.
- Sumber: gumroad.com/help/article/13-getting-paid

## Langkah user (±15 menit, sekali saja)
1. gumroad.com → Sign up pakai email sendiri → Settings → Payments:
   negara Indonesia, isi rekening bank lokal + identitas (KTP) sesuai form.
2. New Product → Membership: "ChatForge Studio Pro", $9/month.
   Aktifkan "Generate a unique license key per sale".
3. New Product kedua: "ChatForge Studio Founding Lifetime", $49 one-time,
   license key per sale juga.
4. Kirim 2 link produk Gumroad ke Bolt → Bolt pasang tombol checkout asli
   menggantikan placeholder #checkout, dan validasi license key di-upgrade
   ke Gumroad License API (butuh backend kecil: Cloudflare Worker di akun user).

## Copy Gumroad siap paste
Judul: ChatForge Studio Pro — Text-Prank Video Generator
Deskripsi: Turn a script into a vertical text-message prank video in your browser.
Hook banner, realistic chat UI, typing indicators, UGC templates (boss, client,
roommate), caption pack and watermark-free 1080×1920 export. Commercial use included.
Built for TikTok, YouTube Shorts and Instagram Reels creators.
Try free first: https://chatforge-4rq.pages.dev/

## Distribusi tanpa audience
- SEO: 3 halaman keyword dibuat 2026-12-18, live setelah push+deploy (/text-prank-video-generator.html,
  /fake-text-video-maker.html, /chat-story-video-generator.html) + sitemap.xml +
  robots.txt + internal links dari footer. Template gallery menyusul.
- Gumroad Discover (30% fee tapi marketplace traffic).
- Product Hunt / Indie Hackers / AlternativeTo listing (akun user).
- Demo videos: posting hasil ChatForge sendiri di TikTok/Shorts (formatnya iklan dirinya).
- Cross-link dari iGPU Playable + RigMath (traffic kecil tapi gratis).

## Jujur — yang belum beres
- Checkout BELUM live: tombol masih placeholder sampai akun Gumroad user jadi.
- License check MVP masih client-side (format+checksum) — bisa dibypass orang teknis.
  Sebelum scale: validasi server-side via Gumroad License API + Cloudflare Worker.
- Export WebM real-time; MP4 butuh transcoding (ffmpeg.wasm berat / server).
- Belum ada voiceover/captions kata-per-kata di dalam generator (roadmap Pro).
- Domain: chatforge-4rq.pages.dev (Pages sendiri, nama polos sudah diambil);
  domain custom (~$11/thn) nanti kalau ada penjualan pertama.
- Tidak ada janji revenue. Ini produk dengan bukti pasar berbayar, bukan jaminan laku.
  Target validasi: 100 user gratis → 5 penjualan pertama → baru investasi domain/backend.
