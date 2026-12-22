# İTS Mobil Eczane — Mobil Eczane ve İlaç Takip Sistemi

İlaç stok takibi, hastaya ulaşana kadarki süreçlerin online takibi ve denetimini sağlayarak ilaç hatalarını ve israfı önleyen; eczaneye erişimi kısıtlı hastaların ilaç taleplerini karşılamayı hedefleyen uçtan uca bir tedarik zinciri simülasyonu. Üretici/İthalatçı → Ecza Deposu → Eczane → Hasta zincirindeki tüm tarafları ve kargo süreçlerini tek bir platformda bir araya getirir.

> Bu proje, İstinye Üniversitesi Yazılım Mühendisliği bölümü "Yazılım Proje Yönetimi" dersi kapsamında geliştirilmiş akademik bir projedir; canlı/production bir servis değildir.

## Paydaşlar / Roller

Sistemde 5 farklı kullanıcı rolü ve her biri için ayrı bir panel bulunur:

- 🏭 **Üretici / İthalatçı** — ürün (ilaç) ekleme/güncelleme, ecza deposundan gelen siparişleri yönetme
- 📦 **Ecza Deposu** — üreticiden ilaç siparişi verme, eczanelerden gelen siparişleri karşılama
- 💊 **Eczane** — ecza deposundan ilaç siparişi verme, hastalardan gelen siparişleri ve mesajları yönetme
- 🙍 **Hasta** — kayıt/giriş, ürün katalog/arama, sepete ekleme, sipariş verme, eczaneye mesaj gönderme, sipariş durumu takibi
- 🚚 **Kargo** — kendisine atanan siparişleri "yolda" / "teslim edildi" olarak güncelleme (güncelleme hem eczane hem hasta panelinde anlık yansır)

## Ekran Görüntüleri

**Hasta — Ana Sayfa**
![Hasta Ana Sayfa](docs/screenshots/01-hasta-anasayfa.jpg)

**Hasta — Mağaza / Ürün Listesi**
![Hasta Mağaza](docs/screenshots/02-hasta-magaza.jpg)

**Hasta — Ürün Detayları**
![Ürün Detayları](docs/screenshots/03-hasta-urun-detay.jpg)

**Eczane Paneli — Genel Bakış**
![Eczane Paneli Genel Bakış](docs/screenshots/04-eczane-paneli-genel-bakis.jpg)

**Eczane Paneli — Ürünler**
![Eczane Paneli Ürünler](docs/screenshots/05-eczane-paneli-urunler.jpg)

**Ecza Deposu Paneli — Genel Bakış**
![Ecza Deposu Paneli](docs/screenshots/06-eczane-deposu-paneli.jpg)

**Üretici Paneli — Yeni Ürün Ekle**
![Üretici Paneli](docs/screenshots/07-uretici-paneli-yeni-urun.jpg)

**Kargo Paneli**
![Kargo Paneli](docs/screenshots/08-kargo-paneli.jpg)

## Özellikler

- Role özel kayıt/giriş akışı (hasta, eczane, ecza deposu, üretici, kargo)
- Ürün arama, filtreleme ve sepete ekleme
- Sipariş oluşturma, teslimat adresi ve ödeme yöntemi seçimi
- Zincirleme sipariş akışı: Hasta → Eczane → Ecza Deposu → Üretici, her aşamada durum güncellemesi bir üst/alt panele yansır
- Kargo firması seçimi ve teslimat durumu takibi ("beklemede" → "yolda" → "teslim edildi")
- Eczaneye doğrudan mesaj gönderme
- Her rol için genel bakış / gösterge panosu (toplam ürün, görüntülenme, bekleyen ödeme, düşük stok vb.)
- Ürün görseli ve detaylı bilgi (bileşim, yan etkiler, kullanım alanları, son kullanma tarihi, barkod)

## Teknoloji Yığını

**Backend:** PHP (prosedürel)
**Veritabanı:** MySQL / phpMyAdmin
**Frontend:** HTML, CSS, JavaScript

## Demo Giriş Bilgileri

Bu proje canlı olarak barındırılmadığı için (okul ödevi), incelemek isteyenlerin kendi ortamlarında çalıştırıp giriş yapabilmesi amacıyla aşağıdaki demo hesaplar bırakılmıştır. **Gerçek/üretim verisi değildir.**

| Rol | E-posta | Şifre |
|---|---|---|
| Hasta | fatmanura@gmail.com | 123321 |
| Hasta | kubrab@gmail.com | 1231230 |
| Hasta | ebrars@gmail.com | 123789 |
| Eczane | burcub@gmail.com | 123123 |
| Eczane | zeynepa@gmail.com | 1230 |
| Ecza Deposu | haticek@gmail.com | 123456 |
| Ecza Deposu | ahmety@gmail.com | 1230 |
| Ecza Deposu | mehmeta@gmail.com | 12345 |
| Üretici | feyzanur@gmail.com | 123654 |

**Kargo firmaları** (giriş: firma adı + aşağıdaki kod):

| Kargo Firması | Kod |
|---|---|
| Aras Kargo | 000000 |
| MNG Kargo | 111111 |
| Sürat Kargo | 222222 |
| Yurtiçi Kargo | 333333 |
| PTT Kargo | 444444 |

## Kurulum

1. `pharmacyyy/` klasörünü bir PHP sunucusuna (ör. XAMPP/WAMP `htdocs`) kopyalayın
2. `pharmacy_db.sql` dosyasını phpMyAdmin üzerinden içe aktararak veritabanını oluşturun
3. `pharmacyyy/config.php` içindeki veritabanı bağlantı bilgilerini kendi ortamınıza göre güncelleyin
4. `ilaçlar.csv` dosyasını (örnek ilaç verisi) veritabanına aktarın veya üretici panelinden manuel ekleyin
