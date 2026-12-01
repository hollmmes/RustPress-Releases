# Değişiklikler

Sürümler `vMAJOR.MINOR.PATCH` etiketiyle herkese açık [RustPress-Releases](https://github.com/hollmmes/RustPress-Releases) deposunda yayımlanır; her sürümde `rustpress.exe` ve
`rustpress.exe.sha256` bulunur. Uygulama Ayarlar'dan bunları denetler, indirir, doğrular ve kurar.

## 0.1.1 (2026-12-01)

- Güncellemeler artık herkese açık sürüm deposundan gelir:
  [hollmmes/RustPress-Releases](https://github.com/hollmmes/RustPress-Releases). Kaynak kod gizli kalır.
- Sürüm derlemesinde exe'ye geliştiricinin yerel klasör yolları yazılmaz.

## 0.1.0 (2026-12-01)

İlk sürüm.

- **Ortam:** Apache 2.4 + mod_fcgid, PHP 8.4, MariaDB 10.11 (iki cPanel sunucusuyla uyumlu: `utf8mb4_unicode_ci`,
  PHP sınırları); SHA-256 doğrulamalı kurulum; tek tıkla başlat/durdur.
- **Siteler:** 4 adımlı Yeni Site sihirbazı; `http://localhost:<port>/` (20001+, Local'in portları atlanır);
  `%USERPROFILE%\RustPressSites`; tek tıkla WP Admin; portu değiştir (serileştirme güvenli ara-değiştir); silme.
- **Local'den içe aktarma:** çalışan Local sitesinin veritabanı ve dosyaları, MySQL 8 → MariaDB düzeltmesiyle.
- **Kütüphane:** WordPress'in resmi agent skill'leri gömülü; alanlara göre kenar çubuğu, ayrıntı, sitelere ekleme.
- **Yapay zekâ:** site başına `AGENTS.md` / `CLAUDE.md`, WP-CLI (`wp.cmd`), MCP sunucusu (`rustpress.exe mcp`).
- **Arayüz:** cam pencere, Dashboard'da sürüm takibi, uzun işler için süreç görünümü.
- **Güncelleme:** Ayarlar → Sürüm ve güncelleme.
