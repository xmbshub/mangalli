<div align="center">

<img src="apps/mangalli-pos/public/images/brands/mangalli-fnb-logo.png" alt="" width="72">

# Mangalli POS

**Point of sale for cafés and restaurants, free for everyone.**<br>
A web dashboard for the owner and an Android cashier app for tablets and phones that keeps selling without internet.<br>
Made in Indonesia by [1garis Studio](https://1garis.id) for the small businesses that keep our neighbourhoods running.

[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-1f2328?style=flat-square)](LICENSE)
[![Self-hosted](https://img.shields.io/badge/self--hosted-free-ea580c?style=flat-square)](#self-host)
[![Hosted by 1garis Studio](https://img.shields.io/badge/hosted-1garis%20Studio-6e7781?style=flat-square)](https://mangalli.web.id)

[Self-host](#self-host) · [Free or hosted](#free-or-hosted) · [Screenshots](#a-look-inside) · [Changelog](CHANGELOG.md) · [mangalli.web.id](https://mangalli.web.id)

<br>

<img src="docs/screenshots/hero.webp" alt="Mangalli dashboard and cashier tablet" width="100%">

</div>

## Why we made it free

A warung, a coffee cart or a family restaurant deserves the same tools as a
big chain: clear sales numbers, a cashier that keeps working offline, receipts
that look professional. Most of them never get there, because good point-of-sale software
is priced and built for businesses that already have money and an IT person.

1garis Studio builds software for small businesses every day, and we kept
seeing the same thing: owners writing sales in a notebook, guessing their
profit, and losing orders when the internet drops. So we opened Mangalli.
The full cashier app and dashboard our paying customers use is in this
repository, under a license that keeps it free and open for good. Anyone can
run it, learn from it and improve it, with no trial period and no feature
locked behind a plan.

Our hosted service exists for owners who would rather not run a server. Its
income pays for the work on Mangalli, and every improvement to the cashier app
and dashboard lands here too.

## Why Mangalli

- **Built for the counter.** An Android app with large buttons, a landscape layout for tablets and an upright one for phones, Bluetooth receipt and kitchen printers, and QRIS shown on screen or printed on the receipt.
- **Keeps working offline.** Orders, payments and shifts are saved on the device and sync when the connection returns.
- **Numbers owners understand.** Sales, profit and loss, best sellers and a daily email, written in plain words.
- **Made for Indonesia.** Prices, receipts and reports are in Indonesian rupiah (IDR), and QRIS is built in. Other currencies are not supported yet.
- **Yours to run.** Every feature is in this repository. Self-host it for free, or let 1garis Studio run it for you.

## Free or hosted

| **What you get** | **Self-host** | **Hosted by 1garis Studio** |
| --- | --- | --- |
| Cost | Free, forever | [See plans and pricing](https://mangalli.web.id/#harga) |
| Dashboard, cashier app, reports, branches, promotions | ✓ Every feature | ✓ Every feature |
| Server, HTTPS and backups | You run them | Managed for you |
| Updates | Pull and rebuild | Automatic |
| Android cashier app | Build and sign your own APK | Ready to install, updates inside the app |
| Ask Eline (AI assistant, menu import) | Your own OpenAI-compatible key | Included |
| Online payments (Midtrans) | Your own Midtrans keys | Your Midtrans account, set up together |
| Photo uploads | Your own S3, R2 or MinIO | Included |
| Daily report email | Your own SMTP | Included |
| Extra branch | Free | Small monthly add-on |
| Currency | Indonesian rupiah (IDR) | Indonesian rupiah (IDR) |
| Digital menu (QR ordering) | Not included | Optional add-on |
| Help | Community, through GitHub issues | Direct help from the 1garis Studio team |

Current plans and a 14-day trial are at [mangalli.web.id](https://mangalli.web.id). Need help installing on your own server? 1garis Studio can set it up for you once.

## A look inside

Real screens from a demo outlet.

### Dashboard

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/screenshots/dashboard.webp" alt="Overview"><br><b>Overview</b><br><sub>Today's sales, payment methods, best sellers and live orders.</sub></td>
    <td width="50%" valign="top"><img src="docs/screenshots/products.webp" alt="Products and options"><br><b>Menu and options</b><br><sub>Sizes, sugar levels and add-ons, reordered by dragging.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="docs/screenshots/reports.webp" alt="Profit and loss"><br><b>Profit and loss</b><br><sub>Income first, then costs, with CSV export.</sub></td>
    <td width="50%" valign="top"><img src="docs/screenshots/ask-eline.webp" alt="Ask Eline"><br><b>Ask Eline</b><br><sub>Ask about your numbers or turn a menu photo into products.</sub></td>
  </tr>
</table>

### Cashier app

<img src="docs/screenshots/tablet-menu.webp" alt="Cashier tablet menu and current order" width="100%">

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/screenshots/tablet-options.webp" alt="Product options"><br><b>Options in one tap</b><br><sub>Sizes, sugar and extras, with prices shown upfront.</sub></td>
    <td width="50%" valign="top"><img src="docs/screenshots/tablet-qris.webp" alt="QRIS on screen"><br><b>QRIS on screen</b><br><sub>A dynamic QRIS with the exact amount, or printed on the receipt.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="docs/screenshots/tablet-orders.webp" alt="Orders board"><br><b>Orders on one board</b><br><sub>Waiting for payment, being prepared and ready, side by side.</sub></td>
    <td width="50%" valign="top"><img src="docs/screenshots/tablet-offline.webp" alt="Payment completed while offline"><br><b>Sells without internet</b><br><sub>Payments finish offline, and the sync icon counts what still has to be sent.</sub></td>
  </tr>
</table>

### Digital menu

*Optional add-on for hosted plans.*

<p align="center"><img src="docs/screenshots/digital-menu.webp" alt="Digital menu on a phone" width="760"></p>

Customers scan the table QR, choose their options and pay from their phone. Orders arrive on the tablet and in the kitchen. The digital menu is a hosted service and is not part of this repository; the dashboard exposes the menu and order API it uses.

## Self-host

Requirements: Docker with Compose.

```bash
git clone https://github.com/xmbshub/mangalli.git
cd mangalli
cp apps/mangalli-pos/.env.example .env
```

Fill in `.env`: at least `POS_SESSION_SECRET`, `POS_OWNER_EMAIL`,
`POS_OWNER_PASSWORD` and `MANGALLI_PUBLIC_URL`. Then:

```bash
docker compose up -d --build
docker compose exec pos pnpm db:seed
```

Open `http://localhost:4107` and sign in with outlet code `demo` and the owner
email and password from `.env`. Put the dashboard behind HTTPS (Caddy, Nginx or
a tunnel) before connecting tablets or phones.

### Optional services

Every outside service uses your own account and key. Leave a variable empty to
turn that feature off.

| Feature | Variables |
| --- | --- |
| Ask Eline, menu import | `MANGALLI_ROUTER_URL`, `MANGALLI_ROUTER_KEY`, `MANGALLI_ROUTER_MODEL` (any OpenAI-compatible endpoint; the model defaults to `openai/gpt-6-luna`, the OpenRouter name) |
| Online payments | `MIDTRANS_SERVER_KEYS_JSON`, `MIDTRANS_IS_PRODUCTION` |
| Photo uploads | `R2_*` (Cloudflare R2, MinIO or S3) |
| Daily report email | `SMTP_*` |

### Cashier app

Build the APK for your server (Android SDK and JDK 17):

```bash
cd apps/mangalli-pos/android-pos
./gradlew assembleRelease -PmangalliServerUrl=https://pos.example.com
```

Sign it with your own key (see `apps/mangalli-pos/android-pos/README.md`) and
keep that key: devices only accept updates signed with the same key.

## Development

```bash
pnpm install
docker compose up -d db   # or any PostgreSQL; set DATABASE_URL in apps/mangalli-pos/.env.local
pnpm db:migrate && pnpm db:seed
pnpm dev
```

Checks: `pnpm typecheck`, `pnpm lint`, `pnpm test`, and `./gradlew testDebugUnitTest`
in `apps/mangalli-pos/android-pos`.

## Built with the community

Mangalli gets better when the people who use it tell us what they need.

- **Owners and cashiers:** open an issue with what slows you down at the
  counter. Plain language is fine, in English or Bahasa Indonesia.
- **Developers:** pull requests are welcome, from bug fixes to new payment
  methods and printers. This repository is published from the 1garis Studio
  monorepo; accepted changes are applied there and appear here with the next
  sync.
- **Communities and schools:** you are free to use Mangalli to teach, to help
  local businesses go digital, or to run it for a group of small outlets.
  If you do, we would love to hear about it.

### Untuk pelaku usaha di Indonesia

Mangalli gratis dan terbuka untuk semua usaha kecil: warung, kedai kopi,
gerobak, sampai restoran keluarga. Anda boleh memasangnya di server sendiri
tanpa biaya apa pun. Bila tidak ingin repot mengurus server, tim 1garis Studio
siap membantu lewat layanan hosted di [mangalli.web.id](https://mangalli.web.id).
Pertanyaan dan masukan dalam Bahasa Indonesia selalu kami sambut.

## License

GNU Affero General Public License v3.0. See [LICENSE](LICENSE).
Screenshots use demo data; product photos are from [Unsplash](https://unsplash.com).
