# RustPress

Windows için yerel WordPress geliştirme ortamı. Siteler bilgisayarında `http://localhost:<port>/` adresinde
çalışır; ortam cPanel sunucularıyla uyumlu tutulur, böylece WPvivid yedeğiyle taşınan site canlıda da aynı çalışır.

Bu depo yalnızca **sürümleri ve notları** içerir. Kaynak kod gizlidir.

## Neler var

- **Ortam:** Apache 2.4 + PHP 8.4 + MariaDB 10.11, cPanel ayarlarıyla (`utf8mb4_unicode_ci`, PHP sınırları).
  Bileşenler resmi kaynaklarından indirilir ve doğrulanır.
- **Siteler:** adım adım yeni site sihirbazı, tek tıkla WP Admin, port değiştirme (adresler veritabanında güvenle
  değişir), Local by Flywheel'den içe aktarma.
- **Yapay zekâ ile geliştirme:** her sitede asistan için `AGENTS.md`, WP-CLI (`wp.cmd`), WordPress'in resmi
  agent skill'leri ve bir MCP sunucusu (`rustpress.exe mcp`).
- **Güncelleme:** Ayarlar → Sürüm ve güncelleme; yeni sürüm bu depodan indirilir ve SHA-256 ile doğrulanır.

## Kurulum

Gereken: Windows 10/11 (64 bit), Microsoft Visual C++ 2015–2022 çalışma zamanı (x64).

1. [Son sürümden](https://github.com/hollmmes/RustPress-Releases/releases/latest) `rustpress.exe` ve
   `rustpress.exe.sha256` dosyalarını indir.
2. Doğrula (PowerShell):

   ```powershell
   (Get-FileHash .\rustpress.exe -Algorithm SHA256).Hash.ToLower() -eq (Get-Content .\rustpress.exe.sha256).Split(' ')[0]
   ```

   `True` yazmalı.
3. `rustpress.exe` dosyasını `%LOCALAPPDATA%\Programs\RustPress\` klasörüne koy ve çalıştır. Uygulama
   güncellemeleri bu konumdaki kopyaya kurar.

## MCP (Claude Code vb.)

```powershell
claude mcp add --scope user rustpress -- "$env:LOCALAPPDATA\Programs\RustPress\rustpress.exe" mcp
```

Asistan siteleri listeleyebilir, oluşturabilir, başlatıp durdurabilir, WP-CLI ve skill kullanabilir. Hiçbir araç
parola döndürmez; silme açık onay ister.

## Değişiklikler ve lisanslar

- [CHANGELOG.md](CHANGELOG.md)
- [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md): uygulamada kullanılan üçüncü taraf parçalar
- [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt): exe içindeki Rust kütüphanelerinin lisans metinleri
- [licenses/](licenses/): WordPress Agent Skills (GPL-2.0-or-later); kaynağı
  [WordPress/agent-skills](https://github.com/WordPress/agent-skills)

WordPress logosu WordPress Foundation'ın ticari markasıdır. RustPress, WordPress veya Local by Flywheel ile
bağlantılı değildir.
