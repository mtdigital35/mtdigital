# MT Digital — Dijital Menü, QR IBAN Kartı, Özel Web Tasarım & NFC/QR Çözümleri

> **Dil / Language:** Türkçe | [English](README.en.md)

Bu depo, **MT Digital**'in resmi tanıtım, canlı portföy, etkileşimli demo ve WhatsApp teklif oluşturma web sitesini içerir. Tüm sistem, sıfır harici bağımlılıkla çalışan **tek bir `index.html` dosyası** olarak tasarlanmıştır.

---

## 1. Projenin Amacı ve Hedef Kitlesi

**MT Digital**, başta kafe, restoran, döner/pide salonu, pastane, kuaför/berber, spor salonu, oto yıkama, klinik/eczane ve perakende mağazaları olmak üzere **esnaf ve yerel işletmeleri** hızlı, düşük maliyetli ve temassız dijital altyapıyla buluşturmayı amaçlar.

### Temel Değer Önerisi
* **Sıfır Matbaa & Baskı Masrafı:** Fiyat veya ürün değiştiğinde menüyü yeniden bastırma masrafını ortadan kaldırır; QR kod değişmeden içerik güncellenir.
* **Ömür Boyu Ücretsiz Hosting Altyapısı:** Saf HTML yapısı sayesinde aylık/yıllık yüksek sunucu gideri olmadan (ör. GitHub Pages üzerinden) kesintisiz yayında kalır.
* **A Kalite, Işık Hızında Mobil Deneyim:** Ağır şablonlar yerine saf HTML/CSS/JS ile sıfırdan kodlanmış hızlı açılan sayfalar sunar.
* **Görünürlük & Etkileşim Artışı:** NFC/QR kartlarıyla Google Haritalar'da 5 yıldız yorumları ve Instagram takipçi/etkileşimini artırır.
* **Hatasız Ödeme & Kolay İletişim:** QR IBAN kartlarıyla tek tıkla IBAN & alıcı adı kopyalama, WhatsApp ve telefon ile zahmetsiz ulaşım sağlar.

---

## 2. Sunulan Hizmetler

1. **QR Kodlu HTML Dijital Menüler:** Uygulama indirmeden telefon kamerasıyla saniyeler içinde açılan, kategorize edilmiş masaya özel menüler.
2. **QR IBAN Kartları:** Okutulduğunda IBAN numarasının ve alıcı adının tek dokunuşla hatasız kopyalanabildiği özel HTML ödeme kartları.
3. **Özel Web Siteleri & HTML Sayfalar:** İşletmeye özel kurumsal kimlikli, %100 mobil uyumlu, konum/sipariş odaklı web siteleri.
4. **Google Yorum & Puan Kartları (NFC & QR):** Telefon yaklaştırıldığında veya QR okutulduğunda müşteriyi doğrudan Google Haritalar yorum ekranına yönlendiren kartlar.
5. **Instagram & WhatsApp NFC/QR Kartları:** Tek dokunuşla Instagram profiline yönlendiren veya numara kaydettirmeden WhatsApp sohbeti başlatan akıllı kartlar.
6. **QR Kodlu Dijital Afişler:** İşletme, ürün veya kampanyayı taranabilir QR bağlantısıyla birleştiren markaya özel afiş tasarımları.
7. **Tüm Hizmetler Tek Pakette:** Tüm çözümlerin işletmeye özel toplu paket avantajıyla anahtar teslim kurulumu.

---

## 3. Dosya ve Klasör Yapısı

```text
MT DIGITAL/
├── index.html      # Tüm site (HTML5 + CSS3 + Vanilla JS + TR/EN/DE Dil Motoru + SVG Logo/Favicon + QR Üretici)
├── robots.txt      # Arama motoru ve yapay zeka botları için tarama izni (Allow: /)
├── llms.txt        # Yapay zeka arama motorları (ChatGPT, Perplexity, Gemini vb.) için özet bilgi dosyası
├── README.md       # Türkçe kapsamlı proje dokümantasyonu (bu dosya)
└── README.en.md    # İngilizce kapsamlı proje dokümantasyonu
```

### Mimari İlkeler (Çok Önemli)
* **Tek Dosya İlkesi (Çekirdek Uygulama):** Sitenin tüm görünümü ve etkileşimi `index.html` (5241 satır, ~239 KB) içindedir. Harici CSS framework'ü (Tailwind/Bootstrap), JS kütüphanesi veya build aracı (Webpack/Vite/Node) **kullanılmaz**. `robots.txt` ve `llms.txt` yalnızca arama motoru/AI keşfi için kök dizinde yer alan yardımcı metin dosyalarıdır.
* **Taşınabilirlik:** Teknik bilgisi olmayan bir kullanıcı bile dosyaları GitHub Pages veya herhangi bir statik sunucuya yükleyerek (yalnızca `index.html` yüklense bile site eksiksiz çalışır) sıfır ayar ile yayına alabilir.
* **Bölüm Arka Plan Ritmi:** Sayfadaki bölümler görsel ayrım için sırayla `class="section"` ve `class="section section-alt"` şeklinde dönüşümlü ilerler.
* **Varsayılan Dil & Üç Dilli Seçici:** Site ilk açılışta ana hedef kitle olan Türkiye için daima **Türkçe (`tr`)** açılır. Sağ üstteki **`TR | EN | DE`** seçicisi (`#langSwitcher`) ile tüm arayüz, kartlar, SSS, NFC/Stüdyo demoları ve WhatsApp teklif mesajı eksiksiz İngilizceye çevrilebilir (her ziyaret yeni sayfada Türkçe başlar).

---

## 4. Sayfa Bölümleri Akışı

| Sıra | Bölüm ID / Sınıfı | Sınıf | Açıklama |
| :--- | :--- | :--- | :--- |
| Üst | `header.navbar` | Sticky Header | SVG logo, masaüstü menü (`7` link), `Teklif Al` CTA ve `#mobileDrawer` mobil çekmece |
| 1 | `section.hero` | `hero` | Ana başlık, 3 ana CTA butonu ve 4 istatistik kutusu (`%100`, `Tek Tık`, `5 Yıldız`, `7/24`) |
| 2 | `#hizmetlerimiz` | `section` | 7 hizmet kartı (6 bireysel + `Tüm Hizmetler Tek Pakette — Özel Fiyat Al`), sektöre özel hızlı önizleme şeridi (`.sector-strip`) ve 6 canlı müşteri çipi |
| 3 | `#portfolyo` | `section section-alt` | 3 adet canlı gömülü QR Menü `iframe` vitrini, yükleniyor göstergesi, tam ekran modal & yeni sekme butonları |
| 3A | `#qr-afisler` | `section` | QR kodlu dijital afiş örnekleri; Can Pide Buca afiş görseli HTML içine optimize biçimde gömülüdür |
| 4 | `#iban-kartlari` | `section` | 11 adet canlı gömülü QR IBAN Kartı `iframe` vitrini, yükleniyor göstergesi, tam ekran modal & yeni sekme butonları |
| 5 | `#nfc-demo` | `section section-alt` | Google Yorum, Instagram ve WhatsApp kartları için etkileşimli telefon ekranı simülatörü |
| 6 | `#kendin-dene` | `section` | Kullanıcının kendi işletme adını yazıp QR IBAN, Google Yorum veya QR Menü kartını gerçek QR koduyla anında gördüğü canlı stüdyo |
| 7 | `#nasil-calisir` | `section section-alt` | 4 adımlı anahtar teslim kurulum süreci |
| 8 | `#paketler` | `section` | *Başlangıç Paketi*, *Esnaf Büyüme Paketi* ve *Tam Dijital Paket* kartları (tıklanınca teklif formunu otomatik doldurur) |
| 9 | `#sss` | `section section-alt` | 5 soruluk açılır-kapanır Sıkça Sorulan Sorular akordeonu |
| 10 | `#neden-biz` | `section` | 8 kazanç/tasarruf kartı ve *Klasik Yöntem vs. MT Digital* karşılaştırma bandı |
| 11 | `#iletisim` | `section section-alt` | MT Digital tek telefon kartı (Ara, WhatsApp, Kopyala, `.vcf` Rehbere Kaydet), sabit WhatsApp QR kodu ve çoklu seçimli WhatsApp Teklif Oluşturucu |
| Alt | `footer.footer` + Modal + Dock | Sabit/Katman | Telif hakkı alt bilgisi, tam ekran önizleme modalı (`#previewModal`), yüzen hızlı aksiyonlar (`.floating-dock`) ve bildirim (`#toastNotice`) |

---

## 5. Canlı Yayındaki Müşteri Projeleri (`iframe` Kaynakları)

### QR Menüler (`#portfolyo`)
1. **Bizim Dönerci Musa Usta:** `https://murotos.github.io/bizimdonercimusaustamenu/bizim-donerci-musa-usta-menu.html`
2. **Enko'nun Yeri:** `https://murotos.github.io/enkomenu/enko-menu.html`
3. **Can Pide Buca:** `https://murotos.github.io/canpidemenu/`

### QR Kodlu Dijital Afişler (`#qr-afisler`)
1. **Can Pide Buca — QR Menü Afişi:** Optimize görsel doğrudan HTML içine gömülüdür.

### QR IBAN Kartları (`#iban-kartlari`)
1. **Tolga Doğan — QR IBAN Kartı:** `https://mtdigital35.github.io/tolgadoganiban/`
2. **Perde Evi — QR IBAN Kartı:** `https://mtdigital35.github.io/perdeeviban/`
3. **Hero Gym — QR IBAN Kartı:** `https://mtdigital35.github.io/herogymiban/`
4. **Ata Midye — QR IBAN Kartı:** `https://mtdigital35.github.io/atamidyeiban/`
5. **Sineklik Cam Balkon Dünyası — QR IBAN Kartı:** `https://mtdigital35.github.io/sineklikcambalkondunyasiiban/`
6. **Emir Aktar Baharat — QR IBAN Kartı:** `https://mtdigital35.github.io/emiraktarbaharatiban/`
7. **Studio Neo — QR IBAN Kartı:** `https://mtdigital35.github.io/studioneoiban/`
8. **BATIEGE Dayanıklı Tüketim — QR IBAN Kartı:** `https://mtdigital35.github.io/batiegedayaniklituketimiban/`
9. **Mehmet Koçero Hair Club — QR IBAN Kartı:** `https://mtdigital35.github.io/mehmetkocerohairclubiban/`
10. **Didem Nails — QR IBAN Kartı:** `https://mtdigital35.github.io/didemnailsiban/`
11. **Özmen Bazaar — QR IBAN Kartı:** `https://mtdigital35.github.io/ozmenbazaariban/`

---

## 6. İletişim Hatları

* **MT Digital:** `0533 694 02 51` (`+905336940251` / `https://wa.me/905336940251`) · E-posta: `mtdigital35@hotmail.com`

---

## 7. Teknik Detaylar ve JavaScript Mimarisi

### Tasarım Sistemi (CSS `:root`)
* **Arka Planlar:** `--bg-dark: #070913`, `--bg-darker: #050710`, `--bg-card: rgba(13, 17, 36, 0.82)`, `--bg-input: #0d1124`
* **Vurgu Renkleri:** `--cyan: #00f0ff`, `--purple: #9d4edd`, `--magenta: #b5179e`, `--emerald: #10b981`, `--amber: #f59e0b`
* **Erişilebilirlik & Performans:**
  * `@media (prefers-reduced-motion: reduce)` ile hareket hassasiyeti desteği.
  * `IntersectionObserver` ile kaydırma animasyonları (`.reveal-item` → `.revealed`).
  * `iframe` yüklenme süresince `.iframe-loader` spinner katmanı (`load` olayı veya 6 sn güvenlik zaman aşımı ile kapanır).
  * `#previewModal` üzerinde `role="dialog"`, `aria-modal="true"`, `Escape` kapatma ve odak geri yükleme (`lastFocusedElement`).

### SEO, Yerel/Global Trafik & Yapısal Veri
* **Yerel (İzmir & Türkiye) + Global SEO:**
  * `geo.region` (`TR-35`), `geo.placename` (`İzmir, Türkiye`) ve çift dilli yüksek niyetli `keywords` meta etiketleri.
  * `robots` (`index, follow, max-image-preview:large, max-snippet:-1`) yönergesi ve kök dizindeki `robots.txt`.
  * Yapay zeka arama motorları için çift dilli `llms.txt` özet dosyası.
* **Open Graph & Favicon:** `og:locale` (`tr_TR`), `og:locale:alternate` (`en_US`), Twitter Card etiketleri ve harici dosya gerektirmeyen inline `data:image/svg+xml` Favicon.
* **Genişletilmiş JSON-LD (`@graph`):** `ProfessionalService` (İzmir, Türkiye ve Worldwide hizmet alanı + `OfferCatalog` hizmet listesi + `Turkish`/`English` ve `German` dilleri) ve Google aramalarında zengin sonuçlar için 5 soruluk `FAQPage` şeması.

### Çok Dilli Çeviri Sistemi (`TR | EN | DE`) & Saf JS Fonksiyonları
* `captureTrSnapshot()` & `setLanguage(lang)`: Sayfa açılışında orijinal Türkçe metinleri/HTML'leri `trSnapshot` içine yedekler. `EN` seçildiğinde `i18nEn` sözlüğünden 229+ İngilizce ve Almanca metin/HTML/placeholder/aria alanını, `<title>` ve `<meta name="description">` etiketlerini, WhatsApp bağlantılarını ve dinamik bileşenleri İngilizceye çevirir; `TR` seçildiğinde orijinal Türkçeye birebir döner.
* **Varsayılan Açılış:** `currentLang` daima `'tr'` başlar; yalnızca URL'de `?lang=en` parametresi varsa İngilizce açılır.
* `createQrMatrix(text)` & `renderQrSvg(containerEl, text)`: Harici API olmadan ISO/IEC 18004 Byte modunda **Versiyon 1–5 (ECC Seviye L)** QR matrisi üretir (GF(256) Reed-Solomon hata düzeltme, maske puanlama, BCH(15,5) format bitleri) ve `<svg>` olarak çizer.
* `openFullPreview(url, name, kind)` / `closeFullPreview()`: Tam ekran proje önizleme modalını yönetir.
* `selectServiceAndScroll(serviceKey)`, `selectPackageAndScroll(serviceKeys)`, `selectAllServicesAndScroll()`: Hizmet kartları, paketler, NFC demo ve stüdyodan gelen seçimleri `data-service-key` (`menu`, `iban`, `web`, `google`, `instagram`, `poster`) üzerinden `#whatsappQuoteForm` onay kutularına senkronize eder ve `#iletisim` bölümüne kaydırır.
* `buildValidatedQuoteMessage()`: Seçili dile göre WhatsApp gönderimi ve "Mesajı Kopyala" butonunun paylaştığı doğrulama ve mesaj biçimlendirme yardımcısı.
* `renderNfcPreview(modeKey, animateTap)`: `#nfc-demo` ekranını aktif dile göre günceller.
* `renderStudioCard()` & `applySectorDemo(sectorKey, cardType)`: `#kendin-dene` canlı kartını ve gerçek `wa.me` QR kodunu aktif dile göre günceller.
* `downloadVCard()`: `Blob` kullanarak MT Digital için `.vcf` rehber dosyası oluşturup indirir.
* `renderContactWaQr()`: `#iletisim` bölümündeki MT Digital WhatsApp QR kodunu çizer.
* `copyText(text, successMsg)`, `copyPhone(lineNum)` & `showToast(text)`: Pano kopyalama (`navigator.clipboard` + fallback) ve alt bildirim balonu.

---

## 8. Geliştiriciler ve Yapay Zeka Asistanları İçin Çalışma Kuralları

> **ZORUNLU DOKÜMANTASYON KURALI (TÜM GELİŞTİRİCİLER & YAPAY ZEKALAR İÇİN):**
> Bu projede yapılan **her değişiklikte, yeni özellik eklemesinde, düzenlemede veya teknik güncellemede**, yazılması gereken tüm notlar, yeni ID/fonksiyon/dosya adları ve önemli kararlar **hem `README.md` hem de `README.en.md` dosyalarına eksiksiz olarak yazılmalıdır.** Böylece projeyi sonradan açan başka bir insan veya yapay zeka asistanı sitenin güncel yapısını, amaçlarını ve kurallarını tek seferde eksiksiz anlayabilir.

Bu projede değişiklik yapacak bir geliştirici veya yapay zeka asistanı ayrıca şu kurallara uymalıdır:

1. **Tek Dosya Yapısını Koru:** Kullanıcı aksini istemedikçe ayrı `.css`, `.js` veya build yapılandırma dosyaları oluşturmayın; tüm uygulama kodunu `index.html` içinde modüler yorum blokları altında tutun (`robots.txt` ve `llms.txt` hariç).
2. **Mevcut İçeriği Bozma / Eksiltme:** Mevcut hizmetleri, müşteri projelerini, telefon numaralarını veya çalışan etkileşimleri silmeden genişletme yapın.
3. **Üç Dil (`TR | EN | DE`) & Anahtar Sözleşmesini Koru:** Eklenen her yeni görünür metne `data-i18n` (veya `data-i18n-html` / `data-i18n-placeholder`) ekleyin ve karşılıklarını `i18nEn` ve `i18nDe` içine mutlaka yazın. Onay kutusu eşleştirmelerinde metin yerine `data-service-key` (`menu`, `iban`, `web`, `google`, `instagram`, `poster`) kullanın. Site ilk açılışta daima `tr` başlamalıdır.
4. **QR Kapasite Sınırına Dikkat Et:** `createQrMatrix` Versiyon 1–5 ECC-L destekler (tek blok, en fazla **106 UTF-8 byte**). Dinamik QR URL'leri 102–106 byte sınırını aşmamalıdır.
5. **Bölüm Arka Planlarını Koru:** Yeni `<section>` eklenirken komşu bölümlerle `section` / `section section-alt` sırasının bozulmamasına dikkat edin.
6. **Gerçekçi Veri & ID Tekilliği:** Sahte müşteri yorumları veya çalışmayan örnek linkler eklemeyin; tüm `id` özniteliklerinin benzersiz olduğundan emin olun.
7. **Doğrulama & README Güncellemesi:** Düzenleme sonrasında JS sözdizimini, `i18nEn` anahtar eksiksizliğini, `JSON-LD` geçerliliğini, `id` tekilliğini ve HTML etiket dengesini doğrulayın; ardından `README.md` + `README.en.md` dosyalarını güncelleyin.

---

## 9. Yayınlama (Deployment)

Herhangi bir kurulum veya derleme adımı yoktur:
* **Lokal Test:** `index.html` dosyasına çift tıklayarak doğrudan tarayıcıda açabilirsiniz.
* **Canlı Yayın (Önerilen):** `index.html` dosyasını **GitHub Pages**, **Cloudflare Pages** veya **Netlify** üzerine yüklemeniz yeterlidir; site ömür boyu ücretsiz statik hosting ile anında yayına girer.
