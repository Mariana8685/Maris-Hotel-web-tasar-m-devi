# Otel ve Konaklama Hizmetleri İçin Duyarlı Web Arayüzü Tasarımı: Maris Hotel

**Kocaeli Üniversitesi, Teknoloji Fakültesi, Bilişim Sistemleri Mühendisliği Bölümü**  
**2026–2027 Güz Dönemi TBL303: Web Tasarımı Dersi**

- **Öğrenci Adı Soyadı:** Marjana Ruzyyeva
- **Öğrenci Numarası:** 231307001
- **GitHub Deposu:** https://github.com/Mariana8685/Maris-Hotel-web-tasar-m-devi
- **Canlı Site:** https://mariana8685.github.io/Maris-Hotel-web-tasar-m-devi/
- **Proje Dosyaları (Arşiv):** https://drive.google.com/file/d/1yyOP71Rtbbti6vULLvyLu7ClKMbg-z9o/view?usp=sharing
## İçindekiler

- [Proje Hakkında](#proje-hakkında)
- [Sistem Mimarisi ve İstemci Taraflı Akışlar](#sistem-mimarisi-ve-istemci-taraflı-akışlar)
- [Özellikler](#özellikler)
- [Sayfalar ve İçerikleri](#sayfalar-ve-içerikleri)
- [Yönetim Paneli (Arka Yüz)](#yönetim-paneli-arka-yüz)
- [İstatistiksel Gösterimler](#istatistiksel-gösterimler)
- [Kullanılan Teknolojiler](#kullanılan-teknolojiler)
- [Proje Yapısı](#proje-yapısı)
- [Çalışma Planı](#çalışma-planı)
- [Temel Gereksinimler ve Uygulama Kapsamı](#temel-gereksinimler-ve-uygulama-kapsamı)
- [Karşılaşılan Zorluklar ve Çözümler](#karşılaşılan-zorluklar-ve-çözümler)
- [Gelecek Çalışmalar](#gelecek-çalışmalar)
- [Lisans ve Kaynakça](#lisans-ve-kaynakça)

## Proje Hakkında

**Otel ve Konaklama Hizmetleri İçin Duyarlı Web Arayüzü Tasarımı: Maris Hotel** projesi, konaklama ve misafir ağırlama sektörüne yönelik olarak geliştirilen web platformunun ön yüz mimarisini, etkileşimli arayüz bileşenlerini, veri görselleştirme modüllerini ve sunucu tarafı programlama gerektirmeyen içerik yönetim kurgusunu ele almaktadır. Çalışma, Kocaeli Üniversitesi Teknoloji Fakültesi Bilişim Sistemleri Mühendisliği Bölümü 2026–2027 Güz Dönemi TBL303 Web Tasarımı dersi kapsamında hazırlanmıştır.

Geliştirme sürecinde responsive yapıya sahip, daha önce başka bir çalışmada kullanılmadığı kontrol edilerek kayıt altına alınan hazır bir şablon iskeleti temel alınmış; şablonun yapısı marka kimliği, kullanıcı deneyimi (UX) ilkeleri ve otelcilik sektörünün işlevsel ihtiyaçları doğrultusunda özelleştirilmiştir. Sunucu tarafı kodlama veya veritabanı gerektirmeyen mimari sayesinde ön yüz etkileşimleri ve içerik giriş akışları istemci tarafında bütüncül bir yapı içinde sunulmaktadır.

## Sistem Mimarisi ve İstemci Taraflı Akışlar

Uygulama, sunucu tarafı veritabanı veya arka uç kodu olmadan istemci taraflı ön yüz katmanları üzerinden çalışmaktadır. Sayfa düzeni ve bileşenler Bootstrap 5 ve özel CSS/SCSS kurallarıyla yapılandırılırken; slider geçişleri, modal pencereler, kronolojik duyuru listeleme, form akışları ve yönetim paneli etkileşimleri JavaScript ve jQuery ile desteklenmektedir.

- **Ana Sayfa ve Yönlendirme Akışı:** Ziyaretçi `index.html` üzerinden otomatik geçişli slider öğelerine tıkladığında ilgili konaklama (`room.html`), hizmet (`service.html`) veya rezervasyon (`booking.html`) sayfalarına yönlendirilir.
- **Duyuru ve Arşiv Akışı:** Ana sayfadaki en az beş duyuru kartına tıklandığında ayrıntılar ve ek dosya bilgileri açılır pencerede (modal) gösterilir. "Daha Fazla" bağlantısı ile erişilen `announcements.html` sayfasında tüm duyurular en yeniden en eskiye kronolojik sırayla listelenir.
- **İletişim ve İstatistik Akışı:** `contact.html` sayfasında Google Haritalar üzerinde konum işaretlemesi, müşteri temsilcisine e-posta iletim mantığına dayalı iletişim formu ve başlık-içerik alanlı şikayet-öneri formu yer alır. `stats.html` sayfasında ise otelcilik metrikleri grafiksel ve sayısal olarak sunulur.
- **Yönetim Paneli Akışı:** `admin.html` üzerinden oda/hizmet bilgisi düzenleme ile başlık, içerik ve PDF, Word, görsel dosyalarını içeren duyuru oluşturma mantığı istemci tarafında kurgulanmıştır.

## Özellikler

| Özellik | Açıklama |
| :--- | :--- |
| Responsive Tasarım | Bootstrap 5 ızgara sistemi ve medya sorguları ile masaüstü, tablet ve mobil ekranlarda uyumlu görünüm; dar ekranlarda açılır menü |
| Menü ve Alt Menüler | Tüm sayfalarda tutarlı üst menü; doğrudan erişilen sayfalar ile alt menüler üzerinden tek tıklamayla ulaşılabilen ekranlar |
| Slider ve Detay Akışı | En az üç oda veya hizmet seçeneğini tanıtan, otomatik geçişli ve tıklanabilir slider; detay ve rezervasyon sayfalarına yönlendirme |
| Duyurular ve Modal Pencere | En az beş duyurudan oluşan liste; her duyuruya tıklandığında ayrıntıların ve ekli dosya bilgilerinin modal pencerede açılması |
| Duyuru Arşivi | "Daha Fazla" bağlantısı ile erişilen `announcements.html` sayfasında duyuruların en yeniden en eskiye kronolojik sıralanması |
| Rezervasyon Formu | Tarih seçici, misafir sayısı, oda seçimi ve özel istek alanlarını içeren rezervasyon talep ekranı |
| Google Haritalar | İletişim sayfasında (`contact.html`) tesisin konumunun harita üzerinde işaretlenmiş olarak gösterilmesi |
| İletişim ve Şikayet-Öneri Formları | Müşteri ilişkileri temsilcisine e-posta iletim mantığına dayalı iletişim formu ile başlık ve içerik alanlarından oluşan şikayet-öneri formu |
| İstatistiksel Görselleştirme | Kurum verileri doğrudan kopyalanmadan konaklama senaryosuna uyarlanmış sayısal göstergeler ve grafik sunumları |
| Sunucu Kodsuz Yönetim Paneli | Oda/hizmet düzenleme, duyuru oluşturma ve PDF, Word ile görsel dosya seçimine yönelik istemci taraflı yönetim arayüzü (`admin.html`) |
| Görsel, Animasyon ve Erişilebilirlik | Kurumsal renk/tipografi uyumu, geçiş/animasyon efektleri, alternatif metinler, form etiketleri ve klavye erişilebilirliği |

## Sayfalar ve İçerikleri

| Sayfa | Dosya | İçerik |
| :--- | :--- | :--- |
| Ana Sayfa | `index.html` | Otomatik geçişli slider, öne çıkan oda/hizmet yönlendirmeleri, duyuru kartları ve modal tetikleyiciler |
| Hakkımızda | `about.html` | Tesis tanıtımı, misyon-vizyon kurgusu, özet göstergeler, ekip kesitleri ve bülten alanı |
| Hizmetlerimiz | `service.html` | Otel hizmet birimleri ve olanaklarının kart ve modal görünümleri |
| Odalarımız | `room.html` | Konaklama seçeneklerinin özellikleri, açıklamaları, gecelik ücret bilgileri ve görselleri |
| Rezervasyon | `booking.html` | Misafir bilgileri, giriş/çıkış tarihleri, yetişkin/çocuk sayısı, oda seçimi ve özel istek akışı |
| Ekibimiz | `team.html` | Otel kadrosu ve birim tanıtımları |
| Yorumlar | `testimonial.html` | Misafir değerlendirmeleri, memnuniyet göstergeleri ve yorum formu |
| Tüm Duyurular | `announcements.html` | Duyuruların en yeniden en eskiye kronolojik listesi ve modal detay görünümü |
| İletişim | `contact.html` | Google Haritalar konum işaretlemesi, müşteri temsilcisine e-posta mantıklı iletişim formu ve şikayet-öneri formu |
| İstatistikler | `stats.html` | Otelcilik metriklerine uyarlanmış sayısal göstergeler ve grafik sunumu |
| Yönetim Paneli | `admin.html` | Sunucu kodu gerektirmeyen içerik girişi, oda/hizmet düzenleme, duyuru oluşturma ve çoklu dosya seçimi |

Tüm sayfalarda ortak **header** (tasarımcıya ilişkin temel bilgiler, kısa tanıtım ifadeleri, menü ve alt menüler) ve ortak **footer** (açık adres, telefon ve iletişim bilgileri, hızlı erişim ve sayfa bağlantıları) bileşenleri tutarlı biçimde korunmaktadır.

## Yönetim Paneli (Arka Yüz)

Geliştirilen yönetim paneli (`admin.html`), sunucu tarafında veritabanı veya arka uç programlama gerektirmeyen istemci taraflı bir içerik yönetimi arayüzü olarak kurgulanmıştır. Ön yüz ile aynı renk ve Bootstrap 5 bileşen dilini paylaşan panelde şu temel işlevler yer almaktadır:

- **Özet Göstergeler:** Oda, duyuru, rezervasyon ve mesaj durumlarına ilişkin özet kartlar.
- **Duyuru ve Kampanya Oluşturma:** Başlık ve içerik alanlarının yanı sıra **PDF**, **Word** ve **görsel** dosyalarının seçilebilmesine yönelik giriş yapıları.
- **Oda ve Hizmet Bilgisi Düzenleme:** Seçilen oda veya hizmete ait özellik, açıklama ve ücret alanlarının düzenlenmesi.
- **Form Doğrulama ve Hata Önleme:** Zorunlu alan kontrolleri, uygun format/ücret girişi ve desteklenen dosya türlerinin seçilmesine yönelik istemci taraflı kısıtlar.

## İstatistiksel Gösterimler

İstatistik ekranında (`stats.html`), veriler konaklama ve otelcilik senaryosuna uyarlanmış sayısal göstergeler ve grafik bileşenleri halinde sunulmaktadır:

| Gösterge / Kategori | Değer |
| :--- | :--- |
| Lüks Oda Kapasitesi | 125 |
| Yıllık Mutlu Misafir | 45.200 |
| Uluslararası Ödül | 15 |
| Restoran ve Bar Birimi | 4 |
| Personel İlgisi Memnuniyeti | %99 |
| Temizlik ve Hijyen Memnuniyeti | %98 |
| Konum ve Ulaşım Memnuniyeti | %96 |
| Yemek Kalitesi Memnuniyeti | %95 |

## Kullanılan Teknolojiler

| Teknoloji / Bileşen | Kullanım Amacı |
| :--- | :--- |
| HTML5 ve CSS3 | Semantik sayfa yapısı, medya sorguları ve özel stil kuralları (`css/style.css`) |
| Bootstrap 5 | Duyarlı ızgara sistemi, menü, alt menüler, kartlar, formlar ve modal pencereler |
| JavaScript ve jQuery | Slider kontrolü, modal tetiklemeleri, kronolojik duyuru listeleme, form doğrulama ve admin etkileşimleri (`js/main.js`) |
| Chart.js ve Görsel Göstergeler | İstatistik sayfasında verilerin grafiksel ve sayısal sunumu |
| Google Haritalar | İletişim sayfasında tesis konumunun işaretlenmesi |
| Eklenti ve Stil Kütüphaneleri | Owl Carousel, WOW.js, Animate.css, CounterUp, Waypoints, Tempus Dominus, Font Awesome, Bootstrap Icons ve Google Fonts |

Renk kurgusunda kehribar/altın sarısı vurgu tonları (`#FEA116`) ile lacivert (`#0F172B`) ve açık zemin (`#F1F8FF`) kontrast dengesi birlikte kullanılarak kurumsal görünüm ve okunabilirlik desteklenmiştir.

## Proje Yapısı

```text
Maris Hotel/
├── index.html            # Ana sayfa (slider, duyurular, modal tetikleyiciler)
├── about.html            # Hakkımızda ve misyon-vizyon kurgusu
├── service.html          # Hizmet birimleri ve olanaklar
├── room.html             # Oda ve konaklama seçenekleri
├── booking.html          # Rezervasyon talep sayfası
├── team.html             # Ekip tanıtım sayfası
├── testimonial.html      # Ziyaretçi yorumları ve memnuniyet göstergeleri
├── announcements.html    # Tüm duyurular arşivi (yeniden eskiye sıralı)
├── contact.html          # İletişim, harita, iletişim formu ve şikayet-öneri formu
├── stats.html            # Otelcilik istatistikleri ekranı
├── admin.html            # Sunucu kodu gerektirmeyen içerik yönetim paneli
├── css/
│   ├── bootstrap.min.css # Bootstrap 5 stil dosyası
│   └── style.css         # Kurumsal renk, tipografi ve özel stil kuralları
├── js/
│   └── main.js           # Menü, sayaç, slider ve arayüz etkileşim betikleri
├── img/                  # Slider, oda, ekip, yorum ve tanıtım görselleri
├── lib/                  # animate, counterup, easing, owlcarousel, tempusdominus, waypoints, wow
├── scss/                 # Bootstrap kaynak SCSS dosyaları
├── LICENSE.txt           # Şablon lisansı (HTML Codex, CC BY 4.0)
└── README.md             # Proje dokümantasyonu
```

## Çalışma Planı

Proje geliştirme süreci, planlı çalışma yaklaşımı doğrultusunda aşağıdaki aşamalar halinde yürütülmüştür:

1. **Sektör Araştırması:** Konaklama ve turizm sektörüne yönelik ön araştırma ve gereksinim listesinin oluşturulması.
2. **Şablon Seçimi ve Kayıt:** Gereksinimleri karşılayan benzersiz responsive şablonun belirlenmesi ve çakışma kontrolü yapılarak kayıt listesine işlenmesi.
3. **Site Haritası ve Menü Yapısı:** Site haritasının, üst menü ve alt menü yapısının planlanması.
4. **Sayfa İçerikleri:** Hakkımızda, misyon-vizyon, hizmetler, odalar, ekip ve iletişim içeriklerinin sektöre uygun hazırlanması.
5. **Duyuru, Modal ve Formlar:** Slider, en az beş duyuru, açılır pencereler (modal), rezervasyon, iletişim ve şikayet-öneri formlarının tasarlanması.
6. **Yönetim Paneli:** Sunucu kodu gerektirmeyen yönetim paneli (`admin.html`) ve çoklu dosya (PDF, Word, görsel) seçme mantığının kurgulanması.
7. **İstatistik Sayfası:** Otelcilik metriklerine uyarlanmış istatistik sayfasının hazırlanması.
8. **Görsel Düzen ve Erişilebilirlik:** Renk paleti, tipografi, görsel materyaller, mikro animasyonlar ve erişilebilirlik kontrollerinin tamamlanması.
9. **Test, Rapor ve Sunum:** Farklı ekran çözünürlüklerinde testlerin yapılması, proje raporunun hazırlanması ve canlı sunum.

## Temel Gereksinimler ve Uygulama Kapsamı

| Gereksinim | Uygulama Karşılığı |
| :--- | :--- |
| Responsive Tasarım ve Özgün Şablon | Çakışma kontrolü yapılarak kaydedilen duyarlı şablon iskeletinin çoklu ekran boyutlarına uyumlu biçimde özelleştirilmesi |
| Ana Sayfa Slider ve Detay Akışı | En az üç oda/hizmet seçeneğini otomatik geçişle sunan, tıklanabilir slider ve detay/rezervasyon sayfalarına yönlendirme |
| Duyurular, Modal ve Kronolojik Arşiv | En az beş duyuru kartı, tıklanınca açılan modal pencere, "Daha Fazla" bağlantısı ve yeniden eskiye sıralanan arşiv (`announcements.html`) |
| Menü, Header ve Footer Tutarlılığı | Tüm sayfalarda ortak header ve footer; doğrudan açılan sayfalar ile alt menüler üzerinden tek tıklamayla erişim |
| Google Haritalar ve Formlar | İletişim sayfasında harita üzerinde işaretli konum, müşteri temsilcisine e-posta iletim mantıklı iletişim formu ve başlık-içerik alanlı şikayet-öneri formu |
| İstatistik Sayfası | Konaklama senaryosuna uyarlanmış sayısal ve grafiksel sunum (`stats.html`) |
| Sunucu Kodsuz Yönetim Paneli | Arka uç kodu gerektirmeyen içerik yönetim arayüzü, form doğrulamaları ve duyurularda PDF, Word ve görsel dosya seçimi (`admin.html`) |

## Karşılaşılan Zorluklar ve Çözümler

| Karşılaşılan Zorluk | Uygulanan Çözüm |
| :--- | :--- |
| Hazır şablonda arka yüz yönetim ekranının bulunmaması | Ön yüz tasarım dili ve Bootstrap 5 bileşenleriyle uyumlu, sunucu tarafı eylem gerektirmeyen `admin.html` arayüzü sıfırdan tasarlandı |
| Özgün ve daha önce kullanılmamış şablon bulma gereksinimi | Kapsamlı araştırma yapılarak çakışma kontrolü tamamlandı ve seçilen şablon yalnızca başlangıç iskeleti olarak değerlendirildi |
| Şablonun genel demo içeriklerinin otelcilik kimliğine uyarlanması | Tüm metinler, ücret bilgileri, görseller, renk paleti ve sayfa hiyerarşisi Maris Hotel senaryosuna göre yeniden yapılandırıldı |
| Çok sayfalı statik HTML yapısında gezinme tutarlılığının korunması | Ortak header ve footer yapıları tüm sayfalarda standartlaştırılarak kesintisiz gezinme sağlandı |
| Sunucu tarafı programlama olmadan form ve dosya ekleme mantığının gösterilmesi | İstemci taraflı doğrulamalar, e-posta iletim kurgusu ve PDF, Word ile görsel dosya seçim alanları arayüz düzeyinde yapılandırıldı |

## Gelecek Çalışmalar

- Yönetim panelinin kalıcı bir veritabanı ve sunucu tarafı arka uç altyapısına bağlanması.
- İletişim ve şikayet-öneri formlarının gerçek zamanlı e-posta gönderim servisleriyle bütünleştirilmesi.
- Rezervasyon ekranında oda tipi, tarih aralığı ve misafir sayısına göre anlık müsaitlik ve fiyat hesaplama mekanizmasının eklenmesi.
- Ücretsiz taksi ve güzellik salonu gibi ayrıcalıklı hizmetler için saatlik planlama ve müsaitlik takibi akışlarının geliştirilmesi.
- Ziyaretçi yorumları ve ekip tanıtımlarının dinamik veri kaynaklarıyla güncellenmesi ve çok dilli (Türkçe / İngilizce) arayüz desteği sunulması.

## Lisans ve Kaynakça

Bu çalışma bir üniversite ders projesi kapsamında eğitim amaçlı geliştirilmiştir. Projede yer alan işletme, kişi, ücret, duyuru ve istatistik verileri konaklama senaryosuna uygun olarak kurgulanmıştır. Temel alınan şablon iskeleti HTML Codex tarafından yayımlanan **Hotelier** şablonuna dayanmaktadır ve **Creative Commons Attribution 4.0 (CC BY 4.0)** lisansı koşullarına tabidir (`LICENSE.txt`).

1. HTML Codex, *Hotelier – Free Hotel HTML Template* (CC BY 4.0): https://htmlcodex.com/hotel-html-template
2. Bootstrap 5 Dokümantasyonu (Grid, Navbar, Modal ve Form Bileşenleri): https://getbootstrap.com/docs/5.0/getting-started/introduction/
3. jQuery Dokümantasyonu: https://api.jquery.com/
4. Chart.js Dokümantasyonu: https://www.chartjs.org/docs/latest/
5. Owl Carousel 2 Dokümantasyonu: https://owlcarousel2.github.io/OwlCarousel2/
6. Font Awesome İkon Kütüphanesi: https://fontawesome.com/
7. Google Fonts (Heebo ve Montserrat Yazı Tipleri): https://fonts.google.com/
8. Google Maps Platform Dokümantasyonu: https://developers.google.com/maps/documentation
