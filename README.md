# octotv-file — Open Global Live TV Channels (`.octotv`, 27,000+ Public FTA Channels)

[![Format](https://img.shields.io/badge/format-.octotv%20(JSON%20v2)-38E8FF?style=flat-square)](./octotv-file.octotv)
[![Channels](https://img.shields.io/badge/channels-27%2C255%20public%20FTA-22C55E?style=flat-square)](./octotv-file.octotv)
[![Countries](https://img.shields.io/badge/countries-216-6366F1?style=flat-square)](./octotv-file.octotv)
[![Categories](https://img.shields.io/badge/categories-72%20(15%20main%20%2B%2057%20sub)-F59E0B?style=flat-square)](./octotv-file.octotv)
[![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey?style=flat-square)](./LICENSE)

An open, community-maintained **`octotv-file`** directory of **27,255 publicly accessible Free-to-Air (FTA) live TV channels** across **216 countries** and **72 hierarchical categories & sub-categories**, packaged in the portable **`.octotv`** (JSON v2) channel pack format.

> **Disclaimer:** This repository does **not** host, re-stream, or redistribute any video or audio content. It indexes publicly available, unencrypted Free-to-Air broadcast URLs aggregated from open community directories (such as `iptv-org` and `Free-TV`). Paid, encrypted, or pirated streams are strictly prohibited. Broadcasters or rights holders can request immediate removal via [DMCA.md](./DMCA.md).

---

## Direct `octotv-file` Download & Import Links (Copy & Paste)

Paste **any** of the links below directly into your `.octotv`-compatible TV player:

- **Latest Release (Fast CDN — Recommended):**
  ```text
  https://github.com/octotv-global-channels/octotv-file/releases/latest/download/octotv-file.octotv
  ```
- **Direct Raw GitHub URL:**
  ```text
  https://raw.githubusercontent.com/octotv-global-channels/octotv-file/main/octotv-file.octotv
  ```
- **GitHub File Page (auto-converted to Raw in OctoTV):**
  ```text
  https://github.com/octotv-global-channels/octotv-file/blob/main/octotv-file.octotv
  ```

Or download [`octotv-file.octotv`](https://github.com/octotv-global-channels/octotv-file/releases/latest/download/octotv-file.octotv) directly to your computer or phone and open / drag-and-drop it into your player.

---

## What's Inside `octotv-file.octotv`

| Metric | Details |
|---|---|
| **Public FTA Channels** | **27,255** channels (**32,718** multi-mirror streams) |
| **Countries & Regions** | **216** countries (US, UK, Turkey, Germany, Spain, France, Italy, Brazil, Canada, India, Japan, South Korea, and more) |
| **Categories & Sub-Categories** | **72** organized categories (15 main + hierarchical sub-categories) |
| **Sports Sub-Categories** | Football, Basketball, Tennis, Olympics, Motorsport & F1, Volleyball, Boxing & MMA, Golf, Winter & Hockey, Cycling, Esports, Extreme & Outdoor |
| **Other Categories** | News, Movies & Cinema, Series & Drama, Documentary & History, Science & Tech, Kids & Cartoons, Music, Culture & Arts, Travel, Cooking & Food, Business & Finance, Education, Weather |
| **Format** | Portable `.octotv` JSON v2 with channel logos, country codes, geo-block flags, and automatic failover mirrors |

---

## Compatible Players / Uyumlu Oynatıcılar

This open `octotv-file` pack is designed to work seamlessly with modern cross-platform Free-to-Air TV & IPTV players:

- **[OctoTV](https://octopuson.com/en/octotv)** *(macOS, Android, iOS, Chrome & Firefox Extension)* — Native `.octotv` v2 support with automatic 72-category browsing, 3D World Globe Atlas, DVR timeshift rewind, multi-view (`1×1 / 2×1 / 2×2`), EPG guide, Picture-in-Picture, and automatic GitHub Raw link detection. ([Türkçe sayfa →](https://octopuson.com/tr/octotv))
- Any JSON / IPTV developer tool or parser that reads the open `octotv-catalog` v2 schema documented below.

### How to Load in 3 Steps (English)

1. Copy the **Latest Release** or **Raw** URL above (or download `octotv-file.octotv`).
2. Open **[OctoTV](https://octopuson.com/en/octotv)** on macOS, Android, iOS, or the Chrome/Firefox browser extension.
3. Paste the URL into the **Channel Pack / `.octotv` URL** field and click **Load** — or simply **drag & drop** `octotv-file.octotv` onto the OctoTV window.

---

## Türkçe Kurulum Rehberi (3 Adımda Hemen İzle)

Bu açık kaynak **`octotv-file`** topluluk paketi; **216 ülkeden 27.255 herkese açık (şifresiz / Free-to-Air)** canlı TV kanalını **72 kategori ve alt kategori** (Spor → Futbol, Basketbol, Tenis, Olimpiyat, Formula 1/Motorsporları, Voleybol, Boks & MMA, Golf, Kış Sporları, Bisiklet, E-Spor vb.; ayrıca Haber, Sinema, Belgesel, Çocuk, Müzik) altında toplar.

1. Yukarıdaki **Latest Release** veya **Raw** `.octotv` bağlantısını kopyalayın (veya `octotv-file.octotv` dosyasını bilgisayarınıza/telefonunuza indirin).
2. **[OctoTV](https://octopuson.com/tr/octotv)** uygulamasını (macOS, Android, iOS veya Chrome/Firefox eklentisi) açın.
3. Bağlantıyı **Kanal Paketi / `.octotv` Adresi** kutusuna yapıştırıp **Yükle** deyin — ya da indirdiğiniz `octotv-file.octotv` dosyasını doğrudan OctoTV penceresine **sürükleyip bırakın**.

---

## Open `.octotv` Format (Schema v2)

`.octotv` is an open, human-readable UTF-8 JSON container for portable channel catalogs:

```json
{
  "format": "octotv-catalog",
  "schemaVersion": 2,
  "name": "Open TV Pack",
  "catalogVersion": "2026.12.03.1",
  "countries": [{ "code": "TR", "name": "Turkey", "flag": "🇹🇷", "channelCount": 326 }],
  "categories": [{ "id": "sports.football", "name": "Football", "parentID": "sports" }],
  "channels": [
    {
      "id": "example-channel",
      "name": "Example Public TV",
      "countryCode": "TR",
      "categories": ["sports", "sports.football"],
      "logoURLString": "https://example.org/logo.png",
      "streamUrl": "https://example.org/live/stream.m3u8",
      "streams": [{ "url": "https://example.org/live/stream.m3u8", "isGeoBlocked": false }]
    }
  ]
}
```

---

## Frequently Asked Questions (FAQ)

- **What is an `octotv-file` (`.octotv`)?**  
  A portable JSON v2 channel directory file containing public Free-to-Air TV stream metadata, country mappings, logos, failover mirrors, and hierarchical categories.
- **Are these channels free and legal to watch?**  
  This repository only indexes publicly accessible, unencrypted Free-to-Air (FTA) television streams published openly on the web. No paid, encrypted, or pirated broadcasts are included.
- **Why do some channels show as geo-blocked?**  
  Certain public broadcasters restrict their open streams to viewers within their home country. Compatible players like [OctoTV](https://octopuson.com/en/octotv) let you filter out geo-blocked streams with one click.
- **How can I request removal of a channel or report a broken stream?**  
  See [DMCA.md](./DMCA.md) or open a [Channel Removal Issue](https://github.com/octotv-global-channels/octotv-file/issues/new?template=channel-removal.md).

---

## Takedown & Copyright Policy

We respect intellectual property and broadcaster distribution rights. If you are a broadcaster or authorized copyright holder and wish to have a stream link removed from this index, please review [DMCA.md](./DMCA.md) and open an issue with the channel name/ID and stream URL — valid removal requests are processed promptly.
