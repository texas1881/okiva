<div align="center">

<img src="assets/okiva-banner.png" alt="OKIVA — Yapay zekâ destekli okul yönetim platformu" width="100%" />

# OKIVA Desktop

**Kurum verilerini, ders programını ve nöbet çizelgelerini tek çatı altında yöneten, tamamen yerel çalışan okul yönetim platformu.**

<p>
  <img src="https://img.shields.io/badge/Durum-Kapal%C4%B1%20Beta-2563eb?style=flat-square&labelColor=0f172a" alt="Durum" />
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0ea5e9?style=flat-square&labelColor=0f172a" alt="Platform" />
  <img src="https://img.shields.io/badge/Dil-T%C3%BCrk%C3%A7e-e11d48?style=flat-square&labelColor=0f172a" alt="Dil" />
  <img src="https://img.shields.io/badge/Lisans-Tescilli-475569?style=flat-square&labelColor=0f172a" alt="Lisans" />
</p>

<p>
  <a href="#nedir">Nedir</a> ·
  <a href="#ozellikler">Özellikler</a> ·
  <a href="#mimari">Mimari</a> ·
  <a href="#gereksinimler">Gereksinimler</a> ·
  <a href="#erisim">Erişim</a> ·
  <a href="#guvenlik">Güvenlik</a>
</p>

</div>

---

<a id="nedir"></a>

## Nedir?

**OKIVA Desktop**, okulların günlük idari yükünü tek bir masaüstü uygulamasında toplayan bir kurum yönetim platformudur. Ders programı planlamasından nöbet dağıtımına, resmî belge üretiminden yapay zekâ destekli asistana kadar tüm süreçler **kurumun kendi bilgisayarında**, bulut bağımlılığı olmadan yürütülür.

Uygulamanın tasarım ilkesi tek cümleye indirgenebilir: **veri kurumdan çıkmaz.** Sunucu, hesap, abonelik veya internet bağlantısı gerekmez; kurulum sonrası uygulama tamamen çevrimdışı çalışır.

> Bu depo yalnızca **ürün tanıtımı ve belgelendirme** içindir. OKIVA Desktop tescilli (proprietary) bir yazılımdır; kaynak kodu kamuya açık değildir.

<a id="ozellikler"></a>

## Öne Çıkan Özellikler

| Alan | Yetenek |
| :--- | :--- |
| **Ders Programı** | Haftalık programı kısıtlar, oda uygunluğu ve pedagojik denetim kurallarıyla otomatik oluşturan planlama motoru; elle sabitleme ve takas desteği |
| **Nöbet Yönetimi** | Adil dağıtım kurallarıyla taslak çizelge üretimi ve onay akışı |
| **Belge Stüdyosu** | Kurum içi sürümlenmiş şablonlarla resmî belge üretimi; PDF ve Excel (`.xlsx`) çıktısı |
| **OKIVA AI** | Tamamen yerelde çalışan, kurum verisine araç çağrılarıyla erişen yapay zekâ asistanı — dış servise istek göndermez |
| **Kurum İzolasyonu** | Her kurum kendi izole veri alanında çalışır; kurumlar arası veri karışması mimari düzeyde engellenir |
| **Türkçe Odaklı Deneyim** | Türkçe sıralama ve arama kurallarına uygun arayüz, özel pencere kabuğu ve tutarlı tipografi |
| **Çevrimdışı Çalışma** | İnternet olmadan tüm modüller tam işlevsel; veri egemenliği tamamen kurumda |

<!-- SCREENSHOTS:START -->
## Ekran Görüntüleri

> Görseller, gerçek kişi ve kurum verisi içermeyecek şekilde maskelenerek eklenecektir.
> `docs/screenshots/` klasörüne yerleştirilecek dosyalar bu bölümde sergilenir.

| Modül | Görsel |
| :--- | :--- |
| Ders Programı | _yakında_ |
| Nöbet Çizelgesi | _yakında_ |
| Belge Stüdyosu | _yakında_ |
| OKIVA AI | _yakında_ |
<!-- SCREENSHOTS:END -->

<a id="mimari"></a>

## Mimariye Kuş Bakışı

Uygulama dört katmandan oluşur. Ayrıntılar tescilli olduğu için kapsam dışıdır; aşağıdaki şema yalnızca genel yaklaşımı açıklar.

```text
┌──────────────────────────────────────────────┐
│  Arayüz katmanı  ·  masaüstü kabuk & modüller│
├──────────────────────────────────────────────┤
│  Uygulama köprüsü  ·  yerel komut arayüzü    │
├──────────────────────────────────────────────┤
│  Native çekirdek  ·  iş kuralları, planlama  │
├──────────────────────────────────────────────┤
│  Yerel depolama  ·  kurum bazlı izole veri   │
└──────────────────────────────────────────────┘
              ↕ (yalnızca yerel)
        Yerel yapay zekâ çalışma zamanı
```

- Tüm iş mantığı **native** tarafta yürür; arayüz yalnızca sunum yapar.
- Yapay zekâ çalışma zamanı **yalnızca yerel geri döngü** üzerinden erişilir; dış ağ çağrısı yoktur.
- Veritabanı dosyaları kurum bazında ayrıştırılır ve depoya/dağıtıma dahil edilmez.

### Teknoloji

`Tauri v2` · `React 19` · `TypeScript` · `Rust` · `SQLite` · `Tailwind CSS` · `Vite` · `Ollama` (yerel yapay zekâ)

<a id="gereksinimler"></a>

## Sistem Gereksinimleri

| Bileşen | Gereksinim |
| :--- | :--- |
| **İşletim Sistemi** | Windows 10 / 11 (64-bit) |
| **Çalışma Zamanı** | Microsoft Edge WebView2 Runtime |
| **Disk** | Kurulum için ~250 MB, veri için kurum büyüklüğüne göre değişken |
| **Ağ** | Zorunlu değil — uygulama tamamen çevrimdışı çalışır |
| **Yapay Zekâ (isteğe bağlı)** | Yerel model çalışma zamanı; yoksa AI modülü devre dışı kalır, diğer modüller etkilenmez |

<a id="erisim"></a>

## Kurulum ve Erişim

OKIVA Desktop, **kurumsal lisans** kapsamında dağıtılmaktadır. Kaynak kodu herkese açık olmadığı için depodan derleme adımları paylaşılmaz.

- **Demo / değerlendirme talebi:** [mertali9812@gmail.com](mailto:mertali9812@gmail.com?subject=OKIVA%20Demo%20Talebi)
- **Kurumsal lisans ve fiyatlandırma:** aynı adres üzerinden
- **Hata bildirimi:** bu depodaki *Issues* bölümü (lütfen kişisel/kurumsal veri paylaşmayın)

Kurulum paketleri imzalı olarak, yalnızca lisanslı kurumlara özel kanaldan iletilir.

<a id="guvenlik"></a>

## Güvenlik ve Gizlilik

- **Veri yerelde kalır:** Kurum verisi hiçbir bulut servisine gönderilmez; ağ üzerinden dışarı aktarım yapılmaz.
- **Kurum izolasyonu:** Her kurum ayrı veri alanında çalışır; yetkisiz erişim mimari düzeyde engellenir.
- **KVKK uyumu:** Kişisel veriler yalnızca kurumun kendi donanımında işlenir; veri işleyen üçüncü taraf yoktur.
- **Yerel yapay zekâ:** Model çıktıları ve komutlar cihaz dışına çıkmaz.
- **Sorumlu açıklama:** Güvenlik açığı bildirimi için lütfen [`SECURITY.md`](SECURITY.md) dosyasındaki süreci izleyin — herkese açık *Issue* açmayın.

## Lisans

OKIVA Desktop **tescilli (proprietary)** bir yazılımdır. Telif hakkı saklıdır; MIT, Apache, GPL veya benzeri bir açık kaynak lisansı altında sunulmaz. Ayrıntılar için [`LICENSE.txt`](LICENSE.txt).

Bu depodaki marka varlıkları (logo, banner, ekran görüntüleri) yalnızca tanıtım amaçlıdır; çoğaltılması veya ticari kullanımı yazılı izin gerektirir.

---

<div align="center">

<img src="assets/okiva-icon.svg" width="64" alt="OKIVA" />

**OKIVA** · Yapay Zekâ Destekli Okul Yönetim Platformu

<a href="mailto:mertali9812@gmail.com">İletişim</a> · <a href="../../issues">Hata Bildirimi</a>

</div>
