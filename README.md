# 🚀 NovaMart — Yapay Zeka Destekli Akıllı İade ve Şikayet Otomasyonu (Vaka Çalışması & BRD/FRS)

**Rol:** İş Analisti (Business Analyst) Adayı | **Hazırlayan:** Beyza Pamuk  
**Metodoloji:** IIBA BABOK®, Agile Scrum, BPMN 2.0, Gherkin (BDD)  
**Odak Alanları:** Süreç Modelleme (As-Is / To-Be), Gereksinim Mühendisliği (BRD/FRS), Yapay Zeka Karar Motoru Tasarımı, Uç Durum (Edge Case) Analizi, Ekipler Arası API Veri Sözleşmesi  

---

## 📌 1. Proje Özeti (Executive Summary)
NovaMart, son 1 yılda sipariş hacmi %60 büyüyen orta-büyük ölçekli bir e-ticaret platformudur. Büyümeye rağmen **kusurlu ve yanlış ürün iade süreçlerinin** çağrı merkezi, e-posta ve departmanlar arası Excel tabloları üzerinden manuel yürütülmesi ciddi bir operasyonel darboğaz yaratmıştır.

Bu portfolyo projesinde; manuel iade operasyonlarını Görüntü İşleme (Computer Vision) ve Doğal Dil İşleme (NLP) destekli akıllı bir karar destek sistemine dönüştürmek için uçtan uca İş Analizi (Business Analysis) çalışması yürütülmüştür.

> **Kapsam Notu:** Bu vaka çalışması özellikle **"Kusurlu / Hasarlı / Yanlış Ürün İadesi"** akışını kapsamaktadır. Yasal 14 günlük koşulsuz cayma hakkı (beğenmeme/vazgeçme) iadeleri ve fiziksel mağaza nakit iadeleri kapsam dışındadır.

---

## 🎯 2. Problem ve Hedeflenen İş Değeri (SMART KPI'lar)

| Performans Göstergesi (KPI) | Mevcut Durum (As-Is) | Hedeflenen Durum (To-Be) | İş Etkisi / Zaman Sınırı |
| :--- | :--- | :--- | :--- |
| **Ortalama Çözüm Süresi** | 4 – 5 İş Günü | **< 1 Dakika** *(Karmaşıkta Maks. 24 Saat)* | İlk 3 Ay İçinde |
| **Müşteri Memnuniyeti (CSAT)** | %64 *(%82'den geriledi)* | **%85 ve Üzeri** | İlk 6 Ay İçinde |
| **Sahte İade (Fraud) Zararı** | Aylık ~450.000 TL Kayıp | **En Az %70 Azalma** *(~315.000 TL/Ay Tasarruf)* | İlk 6 Ay İçinde |
| **Zero-Touch Otomasyon Oranı** | %0 *(Tamamen Manuel)* | **%65+ Otomatik Sonuçlanma** | Canlıya Geçiş Sonrası |

---

## 📂 3. Depo (Repository) İçeriği ve Teslimatlar
* 📄 `NovaMart_Is_Analizi_Vaka_Calismasi_ve_BRD.pdf` — Paydaş analizi, kapsam, BPMN süreç şeması, fonksiyonel/fonksiyonel olmayan gereksinimler, kullanıcı hikayeleri ve API veri sözleşmesini içeren kurumsal PDF dokümanı.
* 📝 `NovaMart_Is_Analizi_Vaka_Calismasi_ve_BRD.docx` — Dokümanın Microsoft Word formatındaki düzenlenebilir versiyonu.
* 💻 `NovaMart_BPMN_ve_Jira_Simulasyonu.html` — Tek dosyada çalışan etkileşimli As-Is / To-Be BPMN Süreç Haritası, Jira Scrum Panosu ve Canlı AI İade Karar Simülatörü web uygulaması.

---

## 👥 4. Paydaş Analizi ve RACI Matrisi

### Paydaş Haritası (Power-Interest Grid)
| Paydaş Rolü | Etki / İlgi | Strateji | Temel Beklenti ve Başarı Kriteri |
| :--- | :--- | :--- | :--- |
| **Müşteri** | Yüksek / Yüksek | Yakından Yönet | İade süreçlerindeki bekleme süresinin azalması, kolay talep ve hızlı ücret iadesi. |
| **Müşteri Temsilcisi** | Yüksek / Yüksek | Yakından Yönet | Manuel kontrol karmaşıklığının bitmesi; sadece riskli vakaların ekrana düşmesi. |
| **Finans ve Üst Yönetim** | Yüksek / Yüksek | Yakından Yönet | CSAT artışı, operasyonel maliyet ve aylık 450.000 TL sahte iade zararının düşmesi. |
| **Depo ve Lojistik Ekibi** | Orta / Yüksek | Bilgilendir | Onaylanan iadelerin ve kargo kodlarının Excel yerine WMS üzerinden takibi. |
| **Yazılım ve AI Ekibi** | Yüksek / Orta | Memnun Tut | AI eşik değerlerinin, uç durumların ve API veri sözleşmesinin net kurallarla tanımlanması. |

### Görev ve Sorumluluk Matrisi (RACI)
*(**R:** Sorumlu, **A:** Onaylayan/Hesap Veren, **C:** Danışılan, **I:** Bilgilendirilen)*

| Aktivite / Teslimat | İş Analisti | Ürün Yöneticisi (PM) | Yazılım & AI Lideri | Müşteri Hizmetleri & Depo |
| :--- | :---: | :---: | :---: | :---: |
| **Gereksinim Analizi & BRD/FRS Yazımı** | **R** | **A** | **C** | **C** |
| **AI Eşik Değerleri ve İş Kuralları Onayı** | **R** | **A** | **C** | **C** |
| **API Veri Sözleşmesi & Sistem Mimarisi** | **C** | **I** | **R / A** | **I** |
| **Kullanıcı Kabul Testleri (UAT)** | **R** | **A** | **C** | **C** |
| **Beta & Tam Canlıya Geçiş (Rollout)** | **C** | **R / A** | **C** | **I** |

---

## 🔄 5. Mevcut (As-Is) ve Gelecek (To-Be) Süreç Mimarisi

### Mevcut Süreç (As-Is)
`Müşteri çağrı merkezini arar / e-posta gönderir` ➔ `Temsilci talepleri tek tek açar` ➔ `Depo ve kargoya Excel üzerinden sorulur` ➔ `Depo 2–3 iş gününde döner` ➔ `4–5. iş gününde manuel onay/ret verilir.`

### Gelecek Süreç (To-Be — Yapay Zeka Destekli Akış)
1. **Ön Kural & Kalite Kontrolü:** Sistem önce 14 günlük yasal iade süresini (`FR-02`) ve fotoğraf bulanıklığını (`FR-03`) denetler.
2. **AI Görüntü İşleme & Tersine Görsel Arama:** Yüklenen fotoğraf internette taranarak sahte/stok görsel olup olmadığı belirlenir (`FR-04`) ve hasar skoru hesaplanır.
3. **3 Hatlı Otomatik Karar Noktası (XOR Gateway):**

| Karar Yolu | Koşul ve Eşik Değer Kriteri | Sistem Aksiyonu ve Entegrasyon |
| :--- | :--- | :--- |
| 🟢 **Yeşil Hat** *(Otomatik Ön Onay)* | Hasar **≥ %85**, fotoğraf net, sahtecilik riski düşük ve sipariş tutarı **< 5.000 TL** | Sistem anında ön onay verir, Kargo API ile ücretsiz kod üretir ve WMS depo kaydı açar (`< 1 dk`). *Not: Ücret iadesi depo fiziksel kabul onayı sonrası tetiklenir (`BR-01`).* |
| 🟡 **Sarı Hat** *(Temsilciye Aktarım — Human-in-the-Loop)* | Hasar skoru **%50–%84** arası **VEYA** Hasar skoru **< %50** *(kusur net değil)* **VEYA** Tutar **≥ 5.000 TL** *(aldatıcı fotoğraf dahil)* **VEYA** Kayıp kargo **VEYA** AI servisi 5 sn içinde yanıt veremezse (`Timeout`) | Talep, AI analiz özetiyle birlikte Müşteri Hizmetleri onay ekranına aktarılır (`Maks. 24 saat`). |
| 🔴 **Kırmızı Hat** *(Otomatik Ret)* | İade süresi (**> 14 gün**) geçmiş **VEYA** (**< 5.000 TL** siparişte) internetten indirilmiş sahte fotoğraf tespit edilmiş | Sistem talebi gerekçesiyle otomatik reddeder ve canlı destek itiraz bağlantısı sunar (`< 1 dk`). |

---

## 📋 6. İş Kuralları, Fonksiyonel ve Fonksiyonel Olmayan Gereksinimler

### Temel İş Kuralları (Business Rules)
* **BR-01 (Finansal Güvenlik / Depo Onayı Kuralı):** Yeşil Hat üzerinden verilen otomatik onay yalnızca ücretsiz iade kargo kodu üretir. Finansal ücret iadesi (refund), ürün depoya ulaşıp WMS üzerinden barkod ve fiziksel kontrol onayı verildikten sonra tetiklenir.
* **BR-02 (Dinamik Tutar Eşiği):** Yüksek riskli sipariş eşiği (varsayılan `5.000 TL`), kod değişikliği gerektirmeden yönetim panelinden dinamik olarak güncellenebilmelidir.

### Fonksiyonel Gereksinimler (FR)
* **FR-01 (Self-Servis İade Kaydı):** Müşterinin siparişinden ürün seçerek iade nedeni belirtmesi ve JPEG/PNG formatında fotoğraf yüklemesi.
* **FR-02 (14 Günlük Süre Kuralı):** Yasal süresi dolan siparişlerin AI modeli çalıştırılmadan reddedilmesi *(sunucu maliyeti optimizasyonu)*.
* **FR-03 (Bulanıklık Kontrolü):** Bulanık fotoğraf yüklendiğinde müşteriden anlık bildirimle yeniden net yükleme istenmesi.
* **FR-04 (Web Sahtecilik Taraması):** Ürün fotoğrafının internet indekslerinde araştırılarak (tersine görsel arama) stok/sahte görsel olup olmadığının tespiti.
* **FR-05 (Kargo ve WMS Entegrasyonu):** Onaylanan iadeler için Kargo Kodu API ve WMS depo kabul kaydının otomatik tetiklenmesi.
* **FR-06 (Temsilci Karar Destek Ekranı):** Sarı Hatta düşen taleplerin AI skorları ve görsel bulgularıyla temsilci ekranına düşmesi; temsilcinin Kırmızı Hat kararlarını gerekçe girerek ezebilmesi (override).

### Fonksiyonel Olmayan Gereksinimler (NFR)
* **NFR-01 (Yükleme ve Boyut Sınırı):** Sistem optimizasyonu için talep başına maksimum 3 fotoğraf ve fotoğraf başına maksimum 5 MB sınırı.
* **NFR-02 (Performans ve Graceful Degradation):** Yapay zeka analizinin en geç **5 saniye** içinde sonuç döndürmesi. Dış servis gecikmesi nedeniyle 5 saniye aşılırsa hata ekranı yerine talep otomatik olarak **Sarı Hatta** aktarılmalıdır.
* **NFR-03 (Güvenlik ve Erişilebilirlik):** Tüm müşteri görselleri KVKK uyumlu olarak **AES-256** ile şifrelenmeli ve sistem **%99,5 uptime** ile çalışmalıdır.

---

## 🧩 7. Yapay Zeka Uç Durumları (Edge Cases) ve Kabul Kriterleri (Gherkin)

* **EC-01 — Kadrajda Yabancı Ürün Görünmesi:** Müşteri ürün fotoğrafını gönderirken kamerada iade edilecek ürünün yanında yabancı başka bir ürün daha görünürse ve nesne güven skoru `%85`'in altına düşerse, sistem müşteriden ürünü düz bir zeminde tek başına tekrar çekmesini ister.
* **EC-02 — Ürünün Müşteriye Hiç Ulaşmaması (Kayıp Kargo):** Müşteri ürünün kendisine ulaşmadığını belirttiğinde fotoğraf yükleme zorunluluğu kaldırılır; sistem doğrudan Kargo Takip API verisini çekerek talebi müşteri hizmetlerine aktarır.

```gherkin
Senaryo (AC-01): 5.000 TL Üzeri Siparişlerde Aldatıcı Fotoğraf Kuralı
  Diyelim ki (Given) iade tutarı 5.000 TL ve üzeri olan bir sipariş seçildi,
  Olduğunda (When) müşteri sisteme aldatıcı veya şüpheli bir fotoğraf yüklediğinde,
  Olmalıdır (Then) yapay zeka talebi doğrudan reddetmemeli ve analiz verileriyle (hasar_yuzdesi, sahtecilik_yuzdesi, bulaniklik_durumu) birlikte müşteri hizmetlerine (Sarı Hat) aktarmalıdır.

Senaryo (AC-02): Kadrajda Yabancı Ürün Tespiti
  Diyelim ki (Given) müşteri kusurlu ürün iadesi için fotoğraf yükleme adımındadır,
  Olduğunda (When) fotoğrafta birden fazla nesne algılanıp hedef ürün güven skoru %85'in altına düştüğünde,
  Olmalıdır (Then) sistem yüklemeyi durdurmalı ve kullanıcıya "Lütfen ürünü düz bir zeminde tek başına fotoğraflayın" uyarısı göstermelidir.

Senaryo (AC-03): Teslim Edilmeyen Kargo (Kayıp Kargo)
  Diyelim ki (Given) müşteri iade nedeni olarak "Ürün Elime Ulaşmadı" seçeneğini işaretledi,
  Olduğunda (When) talep oluştur butonuna bastığında,
  Olmalıdır (Then) fotoğraf yükleme zorunluluğu devre dışı bırakılmalı ve talep Kargo Takip API verisiyle doğrudan Sarı Hatta iletilmelidir.
