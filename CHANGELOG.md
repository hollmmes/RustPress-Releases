# Değişiklikler

Sürümler `vMAJOR.MINOR.PATCH` etiketiyle herkese açık [RustPress-Releases](https://github.com/hollmmes/RustPress-Releases) deposunda yayımlanır; her sürümde `rustpress.exe` ve
`rustpress.exe.sha256` bulunur. Uygulama Ayarlar'dan bunları denetler, indirir, doğrular ve kurar.

## 0.2.0 (2026-12-11)

RustPress 0.2.0 ile masaüstü ve MCP aynı proje listesini kullanır. Yedekler sekmesi yerel SQL ve Carpe Aktar arşivlerini birlikte gösterir. Site bazında başlatma ve durdurma, mobil ve masaüstü Lighthouse raporları, telefon önizlemesi, medya inceleme ve MCP kullanım rehberi bu sürümde yer alır.

Windows'ta kurulu RustPress 0.1.1 ve sonraki sürümlerde Ayarlar → Sürüm ve güncelleme bölümünden güncellemeyi yükleyip uygulamayı yeniden başlatabilirsiniz. 0.1.0 kullananlar aşağıdaki Windows dosyasını elle kurabilir.

## 0.1.5 (2026-12-02)

- **Tüm veriler tek klasörde:** `%USERPROFILE%\.rustpress` (ortam, veritabanları, e-postalar, skill'ler, ayarlar,
  site kaydı). Önceden `%LOCALAPPDATA%\RustPress` ve `%APPDATA%\RustPress` arasında bölünüyordu; başka bir
  uygulamanın içinden (ör. Claude masaüstü, MCP) açılan RustPress, Windows'un paket yönlendirmesi yüzünden farklı
  bir AppData görüyordu. Artık pencere ve MCP aynı verileri görür.
- İlk açılışta eski veriler kendiliğinden taşınır: hiçbir dosyanın üstüne yazılmaz, eski siteler kayda eklenir,
  iki farklı veritabanı klasörü asla birleştirilmez. Eski klasörlere `TASINDI.txt` notu bırakılır, ayrıntı
  `migration.log` dosyasında. Eski konumdaki Apache/MariaDB çalışıyorsa taşıma bir sonraki açılışa ertelenir.
- Sitelerin `AGENTS.md` ve `wp.cmd` dosyaları yeni yollarla yeniden yazılır.

## 0.1.4 (2026-12-01)

- Siteler, Bağlantılar, Kütüphane ve Ayarlar Dashboard ile aynı içerik genişliğini kullanır. Site sekmeleri dar pencerelere uyum sağlar.
- Yeni site sihirbazında port kontrolü arka planda yapılır. Site adı yazılırken port yeniden taranmaz.
- Apache Lounge paketinde Apache24 alt klasörü korunduğunda site kurulumu doğru Apache yolunu kullanır.
- **Dashboard geniş ekranda:** içerik ortada (en fazla ~1200 px), site kartları ekran genişliğine göre 2-4 sütun.
- Saate göre karşılama, tek satırlık özet ve üstte **Yeni site** / **Local'den içe aktar** düğmeleri.
- Yol gösteren boş durumlar: ortam kurulu değilse "Başlamak için ortamı kur", site yoksa "İlk siteni oluştur".

## 0.1.3 (2026-12-01)

- **Yeni Dashboard:** ortam durum şeridi (Apache, MariaDB, e-posta; tümünü başlat/durdur), son siteler kart olarak
  (Aç, tek tıkla WP Admin, klasör, e-posta sayısı), Yeni site / Local'den içe aktar kartı, **Dikkat** listesi
  (sitede yeni WordPress sürümü, okunmamış e-posta, eski ya da hiç olmayan veritabanı yedeği, RustPress
  güncellemesi), son etkinlik ve küçük sürüm kutucukları.
- **Bağlantılar (cPanel, salt okuma):** sunucu + kullanıcı + API anahtarı (Windows Kimlik Bilgisi Yöneticisi'nde);
  alan adları, alan adı başına PHP, veritabanı, disk ve yerel ortamla uyum denetimi. Hosting'in bot koruması
  (Imunify360) isteği engellerse bunu açıkça söyler.
- MCP: `what_needs_attention`, `list_connections`, `connection_overview`.

## 0.1.2 (2026-12-01)

- **Veritabanı sekmesi:** bağlantı bilgisi (parolasız), tablolar (gerçek satır sayısı, boyut), tek tıkla `.sql`
  dışa aktarma site klasöründeki `backups` altına (public dışı), onaylı içe aktarma. MCP: `db_tables`, `db_export`.
- **E-postalar (mail yakalayıcı):** WordPress'in gönderdiği e-postalar RustPress'te toplanır, dışarı gitmez;
  site ekranında E-postalar sekmesi. Yerelde `wordpress@localhost` göndereni yüzünden başarısız olan `wp_mail()`
  düzeltildi. MCP: `list_mails`, `get_mail`.
- Site `AGENTS.md` dosyasında yedek klasörü ve e-posta notu.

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
