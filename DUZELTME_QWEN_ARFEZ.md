# ARFEZ AI v7.0 — GLOBAL MARKET EARLY WARNING & SYSTEMIC RISK ÇÖZÜM ARAŞTIRMASI

**Hazırlayan:** Kıdemli Finansal Risk Mimarı & Sistematik Yatırım Uzmanı (CFA/IB Geçmişli Analist)
**Tarih:** 11 Aralık 2026
**Referans Şartname:** ARFEZ AI v7.0 (KISIM VI, Bölüm 74–87)
**Çalışma Kapsamı:** Mimari Araştırma, Yöntem Karşılaştırması ve Teknik Tasarım (Kod veya Şartname Değişikliği İçermez)

---

## I. YÖNETİCİ ÖZETİ

ARFEZ AI v7.0, hisse bazlı alım/satım (AL/SAT) kararlarında, teknik ve temel analiz sentezinde ve reaktif risk yönetiminde (Kill Switch) son derece güçlü, deterministik ve PIT (Point-in-Time) uyumlu bir mimariye sahiptir. Ancak sistem, **büyük piyasa çöküşlerini ve sistemik finansal riskleri gerçekleşmeden önce algılayacak proaktif, çoklu-varlık sınıfı (multi-asset) ve makro-finansal bir "Erken Uyarı" (Early Warning) katmanından** yoksundur. 

Mevcut `S_Regime` (Bölüm 78A.6) motoru, piyasa rejimini büyük ölçüde VIX seviyesi ve endekslerin hareketli ortalamalara göre konumu üzerinden retrospektif olarak sınıflandırmaktadır. Oysa finansal krizler ve büyük düzeltmeler, hisse senedi piyasasına yansımadan haftalar veya aylar önce **kredi piyasalarında (spreadlerin açılması), para piyasalarında (likidite daralması) ve piyasa genişliğinde (breadth bozulması)** kendilerini belli ederler.

Bu araştırma dokümanı, ARFEZ v7.0'ın mevcut karar motorlarına (AL/SAT, Kill Switch, Portfolio Risk) müdahale etmeden, bunları besleyecek ve sistemik risk oluştuğunda portföyün maruz kalacağı "beklenmeyen" kayıpları minimize edecek bir **Global Market Early Warning & Systemic Risk Engine** mimarisi tasarlamaktadır. Temel felsefe şudur: *"Kredi piyasaları hisseleri, piyasa genişliği endeksleri, likidite ise fiyatı önceler."*

---

## II. MEVCUT ARFEZ MİMARİSİNİN EKSİKLİKLERİ

ARFEZ v7.0 şartnamesi incelenerek tespit edilen temel mimari boşluklar şunlardır:

1. **Global Market Early Warning Eksikliği:** Sistem, küresel likidite döngüleri, merkez bankası bilançoları ve çapraz-varlık (cross-asset) anomalilerini tek bir "sistemik risk skoru" altında toplamaz. Makro analiz (Bölüm 78) daha çok şirket bazlı iskonto oranı ve büyüme varsayımlarına odaklanır.
2. **Credit Risk ve Financial Stress Eksikliği:** High Yield (HY), CCC ve Investment Grade (IG) kredi spreadleri, CDS endeksleri (CDX) ve repo piyasası stres göstergeleri şartnamede hiçbir risk motorunun girdisi olarak tanımlanmamıştır.
3. **Market Structure Risk Eksikliği:** VIX vadeli işlem eğrisi (term structure), piyasa genişliği (Market Breadth, % > 200DMA, Advance/Decline) ve sektörler arası korelasyon rejim değişiklikleri mevcut `S_Regime` motorunda yeterli ağırlığa sahip değildir.
4. **Systemic Risk Engine Eksikliği:** Farklı risk alanlarından (makro, kredi, yapısal) gelen sinyalleri birleştirip "sistemik kriz" olasılığını hesaplayan bir karar katmanı (Bayesian Network veya Fuzzy Logic) yoktur.
5. **Portfolio Risk Overlay Eksikliği:** Portföy riski (Bölüm 76.4) Tarihsel VaR ve korelasyon matrisleri ile ölçülür. Ancak kriz anında korelasyonların 1'e yaklaştığı (correlation breakdown) ve görünürde çeşitli hisselerin (örn. NVDA, AMD, AVGO, TSM) arkasındaki "gizli faktör" (örn. Yarı İletken/AI Faktörü) yoğunlaşması ölçülemez.
6. **Early Warning ile Kill Switch Ayrımı:** Kill Switch (Bölüm 80) tamamen reaktiftir (gerçekleşmiş equity drawdown'a bakar). Erken uyarı sistemi ise proaktif olmalıdır. İkisinin görev ayrımı net değildir; EW sinyalleri doğrudan KS'yi tetiklememeli, bunun yerine risk parametrelerini (pozisyon boyutu, stop mesafesi) modüle etmelidir.
7. **Veri Zamanlaması (PIT) Sorunu:** 10.12.2026 ve 11.12.2026 raporlarında görülen saat farkları, küresel makro verilerin (Asya/Avrupa kapanışları ile ABD kapanışlarının) aynı "T" anında karşılaştırılması sorununu doğurur. Bu, look-ahead bias yaratabilir.
8. **Tarihsel Test ve Yanlış Alarm:** Erken uyarı sistemlerinin en büyük riski "false positive" (yanlış alarm) üretip sistemin sürekli nakitte kalmasına neden olmasıdır. Bunu ölçecek bir walk-forward validasyon protokolü mevcut değildir.

---

## III. HER EKSİKLİK İÇİN ÖNERİLEN ÇÖZÜM

### 1. Global Market Early Warning (GMEW)
**Çözüm:** Farklı varlık sınıflarından gelen öncü göstergeleri normalize edip 0-100 arası bir **Systemic Risk Score (SRS)** üreten bir motor tasarlanmalıdır. SRS, doğrudan hisse seçimi yapmaz; ancak ARFEZ'in `S_Regime` ve `Confidence` çarpanlarını modüle eder.

### 2. Credit Risk ve Financial Stress
**Çözüm:** Kredi spreadleri, hisse senedi piyasasındaki çöküşlerin en güvenilir öncüsüdür (Lead time: 1-6 ay). 
*   **Göstergeler:** HY OAS (High Yield Option-Adjusted Spread), CCC OAS, IG OAS, SOFR-Treasury Spread (Fonlama stresi).
*   **Karar Mantığı:** HY OAS, 52 haftalık ortalamasının 2 standart sapma üzerine çıktığında ve CCC spreadleri HY'den daha hızlı açıldığında (risk iştahı bozulması), SRS puanı artar.

### 3. Market Structure Risk
**Çözüm:** Endeks fiyatı yeni zirve yaparken, iç yapının çürüdüğü "divergence" durumlarını yakalamak.
*   **Göstergeler:** S&P 500 % > 200DMA oranı, Cumulative Advance/Decline Line, VIX Term Structure (VIX1 vs VIX3 - Backwardation kriz habercisidir).
*   **Karar Mantığı:** Endeks yükselirken % > 200DMA oranı düşüyorsa ve VIX vadeli eğrisi backwardation'a (kısa vadeli VIX > uzun vadeli VIX) geçiyorsa, yapısal bozulma puanı artar.

### 4. Systemic Risk Engine
**Çözüm:** Basit aritmetik ortalama yerine, **dinamik ağırlıklı çoklu-kapı (Multi-Gate) mantığı** kullanılmalıdır. Tek bir gösterge (örn. VIX > 30) kriz ilan etmez. Kredi + Yapı + Likidite alanlarından en az ikisinin eşzamanlı bozulması "EARLY_WARNING" rejimi üretir.

### 5. Portfolio Risk Overlay
**Çözüm:** Korelasyon matrisleri yerine **Faktör Bazlı Risk Modeli** (PCA - Principal Component Analysis veya Barra benzeri faktör maruziyeti). Portföydeki hisselerin getiri serileri üzerinde PCA uygulanarak "Faktör 1 (örn. Büyüme/Teknoloji)", "Faktör 2 (örn. Faiz Hassasiyeti)" çıkarılır. Portföyün tek bir faktöre maruziyeti %40'ı geçerse, hisse bazında çeşitlilik olsa bile sistemik risk alarmı üretilir.

### 6. Early Warning vs. Kill Switch
**Çözüm:** 
*   **Early Warning (Proaktif):** SRS puanı arttığında `S_Regime`'i `RISK_OFF` veya `CRISIS_STRESS`'e çeker. Bu, AL motorunda `Confidence` çarpanını düşürür, SAT motorunda `Chandelier Exit` (M çarpanı) stoplarını sıkılaştırır ve serbest nakdi T-BILL'e yönlendirir.
*   **Kill Switch (Reaktif):** Yalnızca gerçekleşmiş günlük zarar (Bölüm 80) veya drawdown ile tetiklenir. EW asla KS'yi doğrudan tetiklemez; sadece KS'nin devreye girme olasılığını azaltmak için önceden pozisyon küçültür.

### 7. Veri Zamanlaması (PIT) Standartlaştırması
**Çözüm:** "Global Snapshot Timestamp" kuralı. ARFEZ, küresel makro ve cross-asset verileri için tek bir referans saat dilimi belirlemelidir. Örn: **T-1 New York Kapanışı (16:00 ET)**. Asya ve Avrupa verileri, ABD piyasası açılmadan önceki son kapanışları olarak `available_at` damgasıyla PIT deposuna yazılır. Farklı seansların intraday verileri, günlük sistemik risk skoruna dahil edilmez; yalnızca kapanış (EOD) verileri kullanılır.

### 8. Tarihsel Test ve Doğrulama
**Çözüm:** Erken uyarı sinyalleri için **Walk-Forward Out-of-Sample (OOS) Backtest** protokolü. Sinyalin "Lead Time" (Öncülük Süresi) ve "False Positive Rate" (Yanlış Alarm Oranı) metrikleri ölçülür. Sinyal, krizden en az 20 iş günü önce yanmalı ve normal düzeltmelerde (örn. %5-%8 pullback'ler) yanlış alarm üretmemelidir.

---

## IV. ÖNERİLEN GLOBAL MARKET EARLY WARNING MİMARİSİ

Mevcut ARFEZ motorlarının (AL/SAT) üzerine bindirilecek, onları geçersiz kılmayan ancak parametrelerini modüle eden 4 katmanlı bir mimari önerilmektedir:

1. **KATMAN 1: MAKRO & LİKİDİTE (Lider Göstergeler - 3-6 Ay Öncül)**
   *   Global PMI (Yeni Siparişler - Stoklar farkı)
   *   ABD 10Y-2Y ve 10Y-3M Getiri Eğrisi (Yield Curve Inversion & Steepening)
   *   Merkez Bankası Bilançoları (Net Likidite)
2. **KATMAN 2: FİNANSAL STRES & KREDİ (Öncü Göstergeler - 1-3 Ay Öncül)**
   *   HY OAS & CCC OAS (BofA Merrill Lynch Endeksleri)
   *   Banka CDS Endeksleri (Finansal sistem sağlığı)
   *   SOFR - Treasury Spread (Repo piyasası fonlama stresi)
3. **KATMAN 3: PİYASA YAPISI & BREADTH (Eşzamanlı/Öncü - 1-4 Hafta Öncül)**
   *   VIX Term Structure (Contango/Backwardation)
   *   S&P 500 % > 200DMA ve % > 50DMA
   *   Cumulative Advance/Decline Line Divergence
4. **KATMAN 4: CROSS-ASSET & DOW THEORY (Teyit Mekanizması)**
   *   DXY (Güçlü dolar, küresel likidite daralması)
   *   Copper/Gold Ratio (Ekonomik aktivite beklentisi)
   *   Dow Theory (Transport & Utilities endeksleri teyidi)

**Çıktı:** Bu 4 katman, ağırlıkları tarihsel öncülük sürelerine göre belirlenmiş bir formülle işlenerek **Systemic Risk Score (SRS ∈ [0, 100])** üretir.

---

## V. SYSTEMIC RISK ENGINE KARAR MANTIĞI

SRS skorunun hesaplanmasında basit toplama yerine, **koşullu ağırlıklandırma ve histerezis** kullanılmalıdır.

**Karar Mantığı (Örnek Tasarım):**
*   **Kredi Stresi (Ağırlık: %40):** `CCC_OAS_ZScore > 1.5` ise +40 puan.
*   **Yapısal Bozulma (Ağırlık: %30):** `Breadth_Divergence == True` VE `VIX_Term_Structure < 0` (Backwardation) ise +30 puan.
*   **Makro Likidite (Ağırlık: %20):** `Yield_Curve_Inversion_Days > 30` ise +20 puan.
*   **Cross-Asset (Ağırlık: %10):** `DXY_20DMA_Slope > 0` (Güçlenen dolar) ise +10 puan.

**Rejim Geçişleri (Histerezis ile):**
*   `SRS < 30` ➔ **NORMAL** (Mevcut AL/SAT parametreleri geçerli)
*   `30 <= SRS < 60` ➔ **EARLY_WARNING** (AL motorunda `Confidence` çarpanı %25 düşürülür. SAT motorunda `M` çarpanı %10 sıkılaştırılır. Nakit hedefi %15'e çekilir.)
*   `60 <= SRS < 80` ➔ **RISK_ESCALATION** (Yeni AL durur. Sadece SAT motoru çalışır, stoplar çok sıkıdır. Nakit hedefi %40.)
*   `SRS >= 80` ➔ **SYSTEMIC_CRISIS** (Tüm AL durur. Portföy Risk Overlay devreye girer, korelasyonlar stres moduna geçer. Sadece defansif/nakit pozisyonlar.)
*   *Geri Dönüş Kuralı:* SRS bir alt rejime dönmek için 10 iş günü boyunca alt eşikte kalmalıdır (Flapping önleme).

---

## VI. PORTFOLIO RISK OVERLAY TASARIMI

Mevcut ARFEZ v7.0 (Bölüm 76.4) korelasyon matrisi kullanır. Ancak kriz anında tüm hisseler korelasyonu 1'e yaklaşır. Bunun yerine **Faktör Maruziyeti** tasarlanmalıdır.

1.  **Faktör Çıkarımı (PCA):** Portföydeki ve evrendeki hisselerin 60 günlük getiri serileri üzerinde PCA uygulanır. Genellikle Faktör 1 "Piyasa/Büyüme", Faktör 2 "Faiz/Momentum" çıkar.
2.  **Gizli Konsantrasyon Tespiti:** NVDA, MSFT, META, AVGO hisseleri farklı sektörlerde (Teknoloji, İletişim, Yarı İletken) görünse de, PCA'da "Faktör 1"e %80+ yük (loading) bindiriyorlarsa, sistem bunları **tek bir ekonomik pozisyon** olarak sayar.
3.  **Stres Testi:** "Eğer Faktör 1 (AI/Tech) %20 çökerse portföydeki maksimum kayıp (Conditional VaR) nedir?" sorusu günlük olarak cevaplanır. Eğer bu kayıp `PORTFOLIO_STRESS_CAP_PCT` (%8) sınırını aşıyorsa, sistem faktör bazlı `TRIM` önerir.

---

## VII. EARLY WARNING – KILL SWITCH GÖREV AYRIMI

Bu ayrım, sistemin hem sermayeyi koruması hem de gereksiz yere piyasadan çıkıp "fırsat maliyeti" (opportunity cost) yaratmaması için kritiktir.

| Özellik | Early Warning Engine (Proaktif) | Kill Switch (Reaktif) |
| :--- | :--- | :--- |
| **Girdi** | Kredi spreadleri, Breadth, VIX yapısı, Makro likidite | Gerçekleşmiş Equity Drawdown, Günlük PnL |
| **Zamanlama** | Geleceğe dönük (Forward-looking, 1-6 ay öncül) | Geçmişe dönük (Backward-looking, anlık) |
| **Aksiyon** | Parametre modülasyonu (Stop sıkılaştırma, boyut küçültme, nakit artırma) | Hard Stop, Pozisyon Dondurma, Likidasyon |
| **Hata Türü** | Yanlış Alarm (False Positive) | Gecikmiş Tepki (Lagging Reaction) |
| **ARFEZ Karşılığı** | `S_Regime`, `Confidence Multiplier`, `Rotation Engine` | `Bölüm 80` (5 Durumlu Makine) |

**Kritik Kural:** Early Warning motoru, Kill Switch'in L1/L2/L3 eşiklerini ASLA değiştiremez veya doğrudan tetiklemez. EW, AL motorunun `BUY_CANDIDATE` üretmesini zorlaştırarak (Confidence düşürerek) ve SAT motorunun daha erken `TRIM` vermesini sağlayarak portföyü *doğal yoldan* küçültür. Eğer EW "SYSTEMIC_CRISIS" der ama portföy henüz zarar etmemişse, KS tetiklenmez; sadece yeni alım tamamen kilitlenir.

---

## VIII. VERİ KAYNAKLARI VE MALİYET ANALİZİ

| Veri Grubu | Gösterge | Kaynak | Maliyet | Güncelleme | Tarihsel Derinlik |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Kredi Spread** | HY OAS, CCC OAS, IG OAS | FRED (BAML serisi) | **Ücretsiz** | Günlük (1 gün gecikmeli) | 2000'den günümüze |
| **Makro & Faiz** | 10Y-2Y, 10Y-3M, DXY | FRED | **Ücretsiz** | Günlük | 1950'den günümüze |
| **Volatilite Yapısı** | VIX1, VIX3 (Term Structure) | CBOE / Polygon.io | Ücretli (~$50-$100/ay) | Günlük / Intraday | Sınırlı (VIX vadeli 2004+) |
| **Piyasa Genişliği** | % > 200DMA, A/D Line | NYSE / TradingView | Ücretli (Borsa verisi) | Günlük | 1990'dan günümüze |
| **Banka Stresi** | KRE ETF, Bank CDS | Bloomberg / FRED | Ücretli (CDS çok pahalı) | Günlük | 2008'den günümüze |

**Maliyet Optimizasyonu:** ARFEZ için **ZORUNLU** olan kredi spreadleri ve makro veriler FRED üzerinden **ücretsiz** sağlanabilir. Pahalı olan CDS ve intraday repo verileri **GEREKSİZ** kategorisindedir; bunun yerine KRE (Bölgesel Bankacılık ETF) ve SOFR-Treasury spread gibi ücretsiz proxy'ler kullanılabilir.

---

## IX. TARİHSEL KRİZ TESTLERİ VE DOĞRULAMA YÖNTEMİ

Önerilen mimarinin geçerliliği, aşağıdaki tarihsel rejimlerde "Walk-Forward" mantığıyla test edilmelidir:

1. **2008 Küresel Finansal Krizi:**
   *   *Sinyal:* TED Spread ve HY OAS, 2007'nin ortalarından itibaren S&P 500 zirve yapmadan önce açılmaya başladı. Yield curve 2006'da inversion'a girdi.
   *   *Beklenti:* Sistem 2007 Q3'te `EARLY_WARNING`, 2008 Q1'de `SYSTEMIC_CRISIS` üretmeliydi.
2. **2020 COVID-19 Çöküşü:**
   *   *Sinyal:* Kredi spreadleri Şubat 2020'de aniden açıldı. VIX term yapısı overnight backwardation'a geçti.
   *   *Beklenti:* Bu bir "makro yavaşlama" krizi değil, "eksojen şok" krizidir. Erken uyarı sistemi burada **başarısız olur (geç kalır)**. Bu, sistemin bilinen bir zayıflığıdır; eksojen şoklar öncü gösterge ile yakalanamaz. Burada devreye sadece Kill Switch girer.
3. **2022 Faiz Artışları:**
   *   *Sinyal:* Yield curve 2022 ortasında inversion'a girdi. HY spreadleri 2022 Q4'te açıldı.
   *   *Beklenti:* Sistem 2022 boyunca `EARLY_WARNING` modunda kalmalı, büyüme (Growth) hisselerinin `Confidence` çarpanını düşürmeliydi.
4. **2023 Bölgesel Bankacılık Stresi:**
   *   *Sinyal:* KRE ETF ve banka CDS'leri Mart 2023'te spike yaptı.
   *   *Beklenti:* Finansal stres katmanı `RISK_ESCALATION` üretmeli, ancak teknoloji hisseleri (AI ralli) sağlam olduğu için `SYSTEMIC_CRISIS`'e geçmemeliydi.

**Doğrulama Metriği:** Bir erken uyarı sinyali ancak şu koşullarda başarılı sayılır:
*   **Lead Time:** Krizden (örn. %20 drawdown) en az 20 iş günü önce yanmış olmalı.
*   **Precision:** Üretilen `EARLY_WARNING` sinyallerinin en az %30'u gerçekten bir `RISK_ESCALATION` veya `CRISIS` ile sonuçlanmış olmalı (Gürültü oranı kabul edilebilir seviyede).

---

## X. YANLIŞ ALARM VE GECİKMELİ UYARI RİSKLERİ

**En Büyük Risk: "Bear Trap" ve Yanlış Alarm**
Örneğin, 2023 yılında Yield Curve inversion'a girmiş ve kredi spreadleri dalgalanmış olsa da, AI kaynaklı devasa bir likidite enjeksiyonu ile S&P 500 %24 yükselmiştir. Sadece makro ve kredi verilerine bakarak `SYSTEMIC_CRISIS` ilan etmek, sistemi aylarca nakitte tutar ve büyük getiri kaçırır.

**Çözüm: "Trend Filtresi" ve "Çapraz Teyit"**
1.  **Trend Filtresi:** S&P 500, 200 günlük ortalamasının üzerindeyken ve Breadth yeni zirve yapıyken, sadece Yield Curve inversion'a bakarak `CRISIS` ilan edilmez. Makro sinyal "yavaşlama" uyarısı verir, ancak piyasa yapısı (fiyat ve breadth) "güçlü" ise sistem `EARLY_WARNING` seviyesinde kalır, `CRISIS`'e geçmez.
2.  **Çapraz Teyit (Confirmation Window):** Bir sinyal tek günlük bir spike ile tetiklenmez. Kredi spreadinin 5 iş günü boyunca yüksek kalması (persistence) aranır.

---

## XI. ARFEZ v7.0 İLE ENTEGRASYON PLANI

Bu tasarım, v7.0'ın mevcut kodunu veya mantığını **değiştirmez**. Yalnızca mevcut modüllere yeni girdiler sağlar:

1.  **S_Regime (Bölüm 78A.6):** Mevcut VIX ve SMA mantığı korunur. Ancak `S_Regime` skoruna, yeni tasarlanacak `Systemic Risk Score (SRS)`'dan gelen bir "Makro Stres Çarpanı" eklenir.
2.  **AL Motoru (Bölüm 77):** Adım 4 (Piyasa Rejimi) ve Adım 11 (Pozisyon Boyutlandırma), SRS `EARLY_WARNING` veya üzeri olduğunda `Confidence Multiplier`'ı otomatik olarak %25-%50 düşürür.
3.  **SAT Motoru (Bölüm 77A):** SRS yükseldiğinde, Bölüm 76.11.1'deki `M` (ATR çarpanı) ve `α` (Kâr Koruma) parametreleri, mevcut rejim ne olursa olsun bir üst rejimin (örn. `RISK_OFF`) parametrelerini kullanmaya zorlanır.
4.  **Portfolio Risk (Bölüm 76.4):** Tarihsel VaR yanına, Faktör Bazlı Stres Testi (PCA) eklenir.
5.  **Kill Switch (Bölüm 80):** **HİÇ DEĞİŞMEZ.** Gerçekleşmiş kayıp eşikleri (L1/L2/L3) aynen korunur.

---

## XII. ÖNCELİK SIRASINA GÖRE ÇÖZÜM LİSTESİ

| Öncelik | Çözüm / Modül | Sınıflandırma | Gerekçe |
| :--- | :--- | :--- | :--- |
| **1** | **Kredi Spreadleri (HY/CCC) Entegrasyonu** | **ZORUNLU** | Ücretsiz (FRED), en yüksek öncülük gücüne sahip veri. |
| **2** | **Piyasa Genişliği (Breadth) Motoru** | **ZORUNLU** | Endeks fiyatının yalan söylediği yerlerde yapısal bozulmayı tek başına yakalar. |
| **3** | **VIX Term Structure (Contango/Backwardation)** | **ÖNEMLİ** | Anlık VIX yerine vadeli eğrisi, piyasanın "korku" değil "panik" fiyatlamasını gösterir. |
| **4** | **Faktör Bazlı Portföy Overlay (PCA)** | **ÖNEMLİ** | Gizli korelasyon risklerini (örn. tüm portföyün AI'ya bağlı olması) ortaya çıkarır. |
| **5** | **Global Snapshot Timestamp (PIT)** | **ZORUNLU** | Farklı saat dilimlerindeki verilerin look-ahead bias yaratmasını engeller. |
| **6** | **Banka Stresi Proxy'leri (KRE, SOFR)** | **ÖNEMLİ** | Finansal sistem kırılganlığını ücretsiz/ucuz yoldan izler. |
| **7** | **Merkez Bankası Bilanço Takibi** | **OPSİYONEL** | Çok uzun vadeli (3-6 ay) bir göstergedir, günlük kararlarda gürültü yaratabilir. |
| **8** | **Gerçek Zamanlı CDS ve Repo Verisi** | **GEREKSİZ** | Çok yüksek maliyetli, gecikmeli ücretsiz proxy'ler (KRE, SOFR) aynı işi görür. |

---

## XIII. AÇIKTA KALAN SORUNLAR VE VERİ İHTİYAÇLARI

1.  **Küresel Piyasa Saat Farkı:** Asya (Nikkei, Hang Seng) ve Avrupa (DAX, FTSE) kapanışları, ABD kapanışından saatler öncesidir. ARFEZ, "Global Kapanış" anını nasıl tanımlayacak? *Öneri: ABD kapanışı (16:00 ET) ana referans alınmalı, Asya/Avrupa verileri T-1 olarak PIT deposuna kilitlenmelidir.*
2.  **Breadth Verisinin Maliyeti:** NYSE Advance/Decline ve New High/Low verileri ücretsiz kaynaklarda (Yahoo Finance vb.) her zaman güvenilir değildir. Borsa lisanslı veri sağlayıcısı (Polygon, Tiingo vb.) gerekebilir.
3.  **Yapay Zekâ / LLM ile Makro Yorumu:** LLM'lerin haberlerden "sistemik risk" çıkarımı yapması (Bölüm 50) bu mimaride **kesinlikle yasaklanmalıdır**. Sistemik risk yalnızca deterministik, sayısal ve PIT uyumlu piyasa verileriyle (spreadler, breadth) hesaplanabilir. LLM'lerin üreteceği "kötümser haber" yorumları yanlış alarm oranını patlatır.

---

## XIV. NİHAİ TEKNİK ÖNERİ

ARFEZ AI v7.0'ı büyük piyasa çöküşlerine karşı dayanıklı hale getirmek için yapılması gereken **nihai teknik öneri**, yeni bir "sihirli gösterge" eklemek değil, **mevcut piyasa verilerinin (kredi, breadth, volatilite yapısı) öncülük (lead-lag) ilişkilerini kullanan deterministik bir "Sistemik Risk Overlay" katmanı** inşa etmektir.

Bu katman:
1.  **Sermayeyi Korur:** Kredi piyasaları bozulmaya başladığında, hisse senedi fiyatları henüz zirvedeyken portföyün maruziyetini (Confidence çarpanı ve nakit parkı ile) kademeli olarak düşürür.
2.  **Fırsat Maliyetini Yönetir:** Sadece makro veriye bakarak panik yapmaz; piyasa genişliği (breadth) ve trend filtresi ile "bear trap" senaryolarında sistemi tamamen nakitte kilitlemez.
3.  **Mevcut Mimariyle Uyumlu:** AL/SAT motorlarının ve Kill Switch'in mantığına dokunmaz; yalnızca `S_Regime` ve `Risk Budget` parametrelerini modüle ederek ARFEZ'in kendi dilinde (R-multiple, Chandelier Exit, TRIM) riski yönetmesini sağlar.

**Zayıf Yönler ve Başarısızlık Koşulları:**
Bu sistem, **2020 COVID-19 çöküşü gibi eksojen (dışsal) ve ani şoklarda başarısız olacaktır.** Kredi piyasaları ve breadth, piyasalar overnight çökerken erken uyarı veremez. Bu tür "Black Swan" olaylarına karşı tek koruma, ARFEZ'in mevcut **Kill Switch** ve **Gap Stress** (Bölüm 79.2) mekanizmalarıdır. Erken uyarı sistemi, yavaş yavaş oluşan (endogen) makro-finansal krizleri (2008, 2022) yakalamakta mükemmel, ani şoklarda ise etkisizdir. Bu ayrım, proje sahibi ve risk komitesi tarafından net bir şekilde kabul edilmelidir.

*Bu doküman bir araştırma ve mimari tasarım çıktısıdır. ARFEZ AI v7.0 ana şartnamesinde doğrudan bir değişiklik yapmaz; v8.0 veya bir sonraki REV-E konsolidasyonu için teknik girdi (input) niteliğindedir.*
