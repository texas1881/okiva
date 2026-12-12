<div align="center">

<img src="assets/okiva-banner.png" alt="OKIVA — Yapay zekâ destekli okul yönetim platformu" width="100%" />

# OKIVA Desktop

**Kurum verilerini, ders programını ve nöbet çizelgelerini tek çatı altında yöneten, bulut yapay zekâ asistanlı okul yönetim platformu.**

<p>
  <img src="https://img.shields.io/badge/Durum-Kapal%C4%B1%20Beta-2563eb?style=flat-square&labelColor=0f172a" alt="Durum" />
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0ea5e9?style=flat-square&labelColor=0f172a" alt="Platform" />
  <img src="https://img.shields.io/badge/Dil-T%C3%BCrk%C3%A7e-e11d48?style=flat-square&labelColor=0f172a" alt="Dil" />
  <img src="https://img.shields.io/badge/YZ-Bulut%20API-7c3aed?style=flat-square&labelColor=0f172a" alt="YZ: Bulut API" />
  <img src="https://img.shields.io/badge/Lisans-Tescilli-475569?style=flat-square&labelColor=0f172a" alt="Lisans" />
</p>

<p>
  <a href="#nedir">Nedir</a> ·
  <a href="#ozellikler">Özellikler</a> ·
  <a href="#yapay-zeka">Yapay Zekâ</a> ·
  <a href="#mimari">Mimari</a> ·
  <a href="#planlar">Planlar</a> ·
  <a href="#guvenlik">Güvenlik</a>
</p>

</div>

---

<a id="nedir"></a>

## Nedir?

**OKIVA Desktop**, okulların günlük idari yükünü tek bir masaüstü uygulamasında toplayan bir kurum yönetim platformudur. Ders programı planlamasından nöbet dağıtımına, resmî belge üretiminden yapay zekâ destekli asistana kadar tüm süreçler tek arayüzde yürütülür.

Mimari iki parçalıdır:

- **Kurumun çekirdek verisi** (öğrenci ve personel kayıtları, ders programı, nöbet çizelgesi, belgeler) kurumun kendi bilgisayarında, yerel veritabanında saklanır ve işlenir. Çekirdek modüller internet bağlantısı olmadan çalışır.
- **Yapay zekâ asistanı** OKIVA tarafından sağlanan **bulut API** üzerinden çalışır. Müşterinin model indirmesi, GPU donanımı veya yerel yapay zekâ kurulumu yapması gerekmez; model OKIVA tarafında barındırılır ve güncel tutulur.

Yapay zekâ özellikleri **ücretli planlara** dahildir ve kullanım kotasına göre faturalandırılır.

> Bu depo yalnızca **ürün tanıtımı ve belgelendirme** içindir. OKIVA Desktop tescilli (proprietary) bir yazılımdır; kaynak kodu kamuya açık değildir.

<a id="ozellikler"></a>

## Öne Çıkan Özellikler

| Alan | Yetenek |
| :--- | :--- |
| **Ders Programı** | Haftalık programı kısıtlar, oda uygunluğu ve pedagojik denetim kurallarıyla otomatik oluşturan planlama motoru; elle sabitleme ve takas desteği |
| **Nöbet Yönetimi** | Adil dağıtım kurallarıyla taslak çizelge üretimi ve onay akışı |
| **Belge Stüdyosu** | Kurum içi sürümlenmiş şablonlarla resmî belge üretimi; PDF ve Excel (`.xlsx`) çıktısı |
| **OKIVA AI** | Bulut API üzerinden çalışan, kurum verisine araç çağrılarıyla erişen yapay zekâ asistanı — model OKIVA tarafından sağlanır ve güncellenir |
| **Kurum İzolasyonu** | Her kurum kendi izole veri alanında çalışır; kurumlar arası veri karışması mimari düzeyde engellenir |
| **Türkçe Odaklı Deneyim** | Türkçe sıralama ve arama kurallarına uygun arayüz, özel pencere kabuğu ve tutarlı tipografi |
| **Yerel Öncelikli Çekirdek** | Çekirdek modüller çevrimdışı çalışır; ağ bağımlılığı yalnızca yapay zekâ özelliklerinde söz konusudur |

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

<a id="yapay-zeka"></a>

## Yapay Zekâ Nasıl Çalışır?

| Konu | Açıklama |
| :--- | :--- |
| **Modelin yeri** | OKIVA tarafında barındırılır; istemci uygulama modele **API** üzerinden erişir |
| **Müşteri kurulumu** | Model indirme, GPU, CUDA veya yerel çalışma zamanı gerekmez |
| **Ücretlendirme** | Ücretli plan; kullanım kotası / kredi bazlı |
| **Gönderilen veri** | Yalnızca istemi yanıtlamak için gereken bağlam gönderilir; tüm veritabanı topluca yüklenmez |
| **İletim güvenliği** | Trafik TLS ile şifrelenir; API anahtarları istemcide güvenli biçimde saklanır |
| **Çevrimdışı davranış** | İnternet yoksa yalnızca YZ modülü devre dışı kalır; ders programı, nöbet ve belge modülleri çalışmaya devam eder |

### Veri Akışı

| Veri | Nerede bulunur |
| :--- | :--- |
| Öğrenci/personel kayıtları, ders programı, nöbet çizelgesi, belgeler | **Kurumun cihazında** — yerel veritabanı |
| YZ istemi ve isteğe özel bağlam | **OKIVA YZ API (bulut)** — yalnızca istek işlenirken |
| Müşteri verisiyle model eğitimi | **Yapılmaz** |

<a id="mimari"></a>

## Mimariye Kuş Bakışı

Ayrıntılar tescilli olduğu için kapsam dışıdır; aşağıdaki şema yalnızca genel yaklaşımı açıklar.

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
                 │ TLS
                 ▼
      OKIVA Yapay Zekâ API (bulut)
      ·  barındırılan model, güncel tutulur
      ·  yalnızca YZ özellikleri için
```

- Çekirdek iş mantığı **yerelde** yürür; arayüz yalnızca sunum yapar.
- Kurum verisi yerel veritabanında kalır; ağa çıkan tek akış **YZ istemleridir**.
- Yapay zekâ erişimi OKIVA hesabı ve API anahtarı ile yetkilendirilir.

### Teknoloji

`Tauri v2` · `React 19` · `TypeScript` · `Rust` · `SQLite` · `Tailwind CSS` · `Vite` · `Bulut LLM API` (OpenAI-uyumlu)

<a id="gereksinimler"></a>

## Sistem Gereksinimleri

| Bileşen | Gereksinim |
| :--- | :--- |
| **İşletim Sistemi** | Windows 10 / 11 (64-bit) |
| **Çalışma Zamanı** | Microsoft Edge WebView2 Runtime |
| **Disk** | Kurulum için ~250 MB, veri için kurum büyüklüğüne göre değişken |
| **Ağ** | Çekirdek modüller için **gerekmez**; yapay zekâ özellikleri için **gerekir** |
| **GPU** | Gerekmez — model bulutta çalışır |

<a id="planlar"></a>

## Planlar ve Erişim

OKIVA Desktop, **kurumsal lisans** kapsamında dağıtılır; yapay zekâ özellikleri ücretli plana dahildir. Kaynak kodu herkese açık olmadığı için depodan derleme adımları paylaşılmaz.

| Plan | Kapsam |
| :--- | :--- |
| **Değerlendirme** | Sınırlı süre ve YZ kotası ile ürün denemesi |
| **Kurumsal** | Tam modül erişimi, tanımlı YZ kullanım kotası, destek |
| **Genişletilmiş** | Daha yüksek YZ kotası ve öncelikli destek |

Güncel fiyatlandırma, kota miktarları ve sözleşme koşulları talebe göre iletilir:

- **Demo / değerlendirme talebi:** [mertali9812@gmail.com](mailto:mertali9812@gmail.com?subject=OKIVA%20Demo%20Talebi)
- **Kurumsal lisans ve fiyatlandırma:** aynı adres üzerinden
- **Hata bildirimi:** bu depodaki *Issues* bölümü (lütfen kişisel/kurumsal veri paylaşmayın)

Kurulum paketleri imzalı olarak, yalnızca lisanslı kurumlara özel kanaldan iletilir.

<a id="guvenlik"></a>

## Güvenlik ve Gizlilik

- **Çekirdek veri kurumda kalır:** Öğrenci/personel kayıtları, ders programı ve belgeler kurumun cihazındaki yerel veritabanında saklanır.
- **Yapay zekâda veri aktarımı açıktır:** YZ özellikleri kullanıldığında, istemi yanıtlamak için gereken bağlam OKIVA YZ API'sine gönderilir. Bu aktarım TLS ile şifrelenir ve yalnızca istek işlenirken gerçekleşir.
- **Veri işleyen ilişkisi:** YZ hizmeti kapsamında OKIVA, kurum adına veri işleyen konumundadır; aktarım, saklama ve silme koşulları kurumsal sözleşmede ve aydınlatma metninde düzenlenir.
- **Model eğitimi:** Müşteri verisi model eğitimi veya iyileştirmesi için kullanılmaz.
- **KVKK uyumu:** Kurum, veri sorumlusu olarak aydınlatma ve açık rıza yükümlülüklerini yerine getirir; OKIVA gerekli teknik ve idari tedbirleri sağlar.
- **Kurum izolasyonu:** Her kurum ayrı veri alanında çalışır; yetkisiz erişim mimari düzeyde engellenir.
- **API anahtarı güvenliği:** Erişim anahtarları istemcide güvenli biçimde saklanır, paylaşılmaz ve iptal edilebilir.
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
