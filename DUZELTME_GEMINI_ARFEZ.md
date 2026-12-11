### YÖNETİCİ ÖZETİ

ARFEZ AI v7.0 ana şartnamesi (`ARFEZ_AI_v7.0.md`), Point-in-Time (PIT) veri disiplini, deterministik hesaplama/LLM ayrımı, stop monotonluğu ($\text{Stop}_t \ge \text{Stop}_{t-1}$), 5-durumlu Kill Switch makinesi ve tarihsel VaR/ES portföy kapıları açısından güçlü bir mikro-risk altyapısına sahiptir. Ancak sistemin mevcut yapısında makro-sistemik kırılmaları **gerçekleşmeden önce** algılayıp portföy seviyesinde proaktif risk azaltma kararlarına dönüştüren bütünleşik bir **Global Market Early Warning & Systemic Risk Engine** katmanı eksiktir.

Mevcut mimaride makroekonomik ve piyasa genişliği (breadth) verileri yalnızca hisse bazlı `ARFEZ_Score` (%13 makro + %8 cross-asset) veya SAT motoru içindeki `S_Regime` (%10 ağırlık) bileşenlerine pasif girdi olarak dağılmıştır. Üstelik KISIM VI'da tespit edildiği üzere (BULGU-007), `ARFEZ_Score`'un %43'ünü oluşturan makro, cross-asset ve sektör faktörlerinin deterministik formülleri eksik bırakılmış; rejim geçişleri ise ağırlıklı olarak gerçekleşmiş VIX (>25 / >40) ve fiyat/drawdown eşiklerine bağlanmıştır.

Bu araştırma raporu; ARFEZ v7.0'ın mevcut çalışan bileşenlerini bozmadan ve ana şartnameyi yeniden yazmadan, kredi spreadleri, fonlama/likidite stresi ve piyasa iç yapı bozulmalarını (breadth divergence) birleştiren **4 katmanlı proaktif erken uyarı mimarisini** (`Global Market Radar` → `Financial Stress Monitor` → `Market Structure Radar` → `Systemic Risk Engine & Portfolio Risk Overlay`) ve bu katmanın mevcut `Kill Switch`, `S_Regime`, `Exit_Risk_Score` ve `Risk Budget` modülleriyle görev ayrımını tanımlamaktadır.

---

### MEVCUT ARFEZ MİMARİSİNİN EKSİKLİKLERİ

ARFEZ AI v7.0 kaynaklarının incelenmesi sonucunda, sistemik risk algılama ve portföy koruması özelinde 8 temel mimari boşluk tespit edilmiştir:

1. **Bütünleşik Erken Uyarı Motoru Eksikliği (Global Market Early Warning):** Bölüm 11'de (KISIM I — tarihsel iz) *"Regime Early Warning"* başlığı altında VIX, DXY, US10Y ve credit spread genişlemesinden söz edilse de, KISIM VI (Bölüm 74–87) yürürlükteki normatif hükümlerde bu sinyalleri toplayıp bağımsız bir erken uyarı kararı üreten deterministik bir motor yoktur.


2. **Kredi ve Finansal Stres Göstergelerinin Karar Mekanizmasına Bağlanmaması:** Bölüm 70.1'de kredi spreadleri ve likiditenin aktarım kanalları kavramsal olarak açıklanmış; ancak High Yield (HY), CCC spreadleri, Investment Grade (IG), CDS endeksleri, banka stresi (KBW Bank Index / SOFR-OIS) ve repo piyasası verilerinin hangi eşiklerde portföy riskini kısacağı tanımlanmamıştır.


3. **Piyasa İç Yapısı (Market Structure) Bozulmasının İzole Kalması:** `S_Regime` (Bölüm 78A.6) yalnızca `S&P 500 < 50-SMA` (+5 puan) ve `NH-NL negatif` (+5 puan) gibi ikili (binary) ve düşük ağırlıklı modifikatörler kullanmaktadır. Endeksler yükselirken piyasa liderliğinin daralması (cap-weighted vs. equal-weighted ayrışması), `% > 200-SMA` erimesi ve sektörler arası korelasyon sıkılaşması sistematik olarak ölçülmemektedir.


4. **Çok Boyutlu Sistemik Risk Sentez Katmanı Eksikliği:** KISIM VI `EK-F` (`config/thresholds.yaml`) içinde `CRISIS_STRESS_TRIGGERS: 2`, `HIGH_VOLATILITY_VIX: 25` ve `CRISIS_VIX: 40` sabitleri yer almakta; ancak sinyal sürekliliği (persistence), bağımsız alan doğrulaması (cross-domain confirmation) ve veri güvenilirliği ağırlıklandırması bulunmamaktadır.


5. **Portföy Seviyesi Ortak Faktör ve Kriz Korelasyonu Eksikliği (Portfolio Risk Overlay):** Bölüm 61.7 ve 76.4'te tek hisse (%7), sektör (%25), tema/faktör (%30) ve ikili korelasyon (>0.75 / >0.90) limitleri mevcuttur. Ancak 10 Aralık 2026 raporunda da görüldüğü üzere, mevcut portföydeki GOOGL, DDOG, META ve SKHY gibi farklı coğrafya/alt-sektör hisselerinin tamamı tek bir **AI CapEx / Faiz Duyarlılığı** faktörüne (%100 yatırılan sermaye maruziyeti) yakınsamaktadır. Stres anında korelasyonların 1.0'a yakınsamasını (correlation breakdown) öngören dinamik bir *Portfolio Risk Overlay* yoktur.


6. **Early Warning ile Kill Switch Arasındaki Tepkisellik Farkı:** Mevcut Kill Switch (Bölüm 80 ve tarihsel L1/L2/L3 eşikleri: günlük -%2/-%4/-%6 veya drawdown -%8/-%12/-%15), **gerçekleşmiş sermaye kaybını** durdurmaya odaklı *reaktif* bir devre kesicidir. Kayıp gerçekleşmeden önce maruziyeti kademeli azaltan *proaktif* bir tampon katmanı bulunmamaktadır.


7. **Veri Kesim Zamanı (Cutoff) ve Seans Tutarsızlığı:** 10.12.2026 (18:08 TSİ / 10:08 EST ve 18:17 TSİ / 10:17 EST) raporlarında ABD seans içi anlık verileri (intraday) ile bir önceki günün kapanış (EOD) serileri ve kapalı BIST seansı verileri aynı analiz penceresinde işlenmiştir. Bölüm 36'daki tazelik puanı ve Bölüm 71.1'deki PIT kontrolleri, makro/kredi verilerinin (günlük gecikmeli FRED serileri vb.) hisse senedi intraday verileriyle zaman hizalamasını (as-of alignment) standartlaştırmamaktadır.


8. **Tarihsel Kriz Doğrulama ve Yeniden Giriş (Re-entry) Protokolü Eksikliği:** Bölüm 81A'daki 4'lü Walk-Forward Ablation testi hisse seçim ve SAT parametrelerini doğrulamaya odaklanmaktadır. Sistemik kriz öncesinde erken uyarı kurallarının kaç gün önce sinyal ürettiği, normal düzeltmelerde (false positive) ne kadar getiri kaybettirdiği ve kriz sonrası piyasaya kademeli dönüş koşulları tanımlanmamıştır.



---

### HER EKSİKLİK İÇİN ÖNERİLEN ÇÖZÜM

| Eksiklik Alanı | Mevcut ARFEZ v7.0 Karşılığı | Neden Yetersiz? | Önerilen Teknik Çözüm | Sınıf |
| --- | --- | --- | --- | --- |
| **1. Global Market Early Warning** | Bölüm 11 (Eski İz) & Bölüm 78.1 `S_macro` (%13) | Formülsüz (BULGU-007); sadece hisse puanını etkiler, portföy aksiyonu üretmez.

 | Bağımsız **Systemic Risk Engine (SRE)** kurularak 3 ayrı radardan gelen normalize alt skorların birleştirilmesi. | **ZORUNLU** |
| **2. Credit & Financial Stress** | Bölüm 70.1 (Kavramsal aktarım kanalları) | Kredi spreadleri ve fonlama stresi sayısal eşiklere ve karar kurallarına bağlı değildir.

 | **Financial Stress Monitor (FSM)** ile HY/IG OAS, CCC-BB farkı, SOFR-EFFR/OIS spread ve banka ETF göreceli gücünün Z-skorlanması. | **ZORUNLU** |
| **3. Market Structure Risk** | Bölüm 78A.6 `S_Regime` (`SP500 < 50-SMA`, `NH-NL`) | İkili bayraklar piyasa içindeki sığlaşmayı ve liderlik daralmasını gecikmeli yakalar.

 | **Market Structure Radar (MSR)** ile RSP/SPY (Eşit/Ağırlıklı endeks) oranı, `% > 50/200-SMA` genişliği, VIX term yapısı ($VIX / VIX3M$) ve sektör korelasyonu takibi. | **ZORUNLU** |
| **4. Systemic Risk Synthesis** | `EK-F` `CRISIS_STRESS_TRIGGERS: 2` | Tekil gürültü sinyalleri ile kalıcı sistemik bozulmayı ayıran süreklilik (persistence) filtresi yok.

 | **2-of-3 Bağımsız Alan Doğrulaması** + 3 günlük EMA/süreklilik filtresi + hız (rate-of-change) sıçrama kuralı. | **ZORUNLU** |
| **5. Portfolio Risk Overlay** | Bölüm 61.7 & 76.4 (Statik limitler + Tarihsel VaR) | Normal dönem korelasyonları stres anında çöker; gizli ortak makro/AI faktörü gizlenir.

 | **Stres Koşullu Kovaryans & Faktör Duyarlılık Matrisi** ile portföyün efektif kredi/faiz/tema beta maruziyetinin hesaplanması. | **ZORUNLU** |
| **6. Early Warning – Kill Switch Ayrımı** | Bölüm 80 Kill Switch (`RESTRICTED`, `TRIGGERED`, `LATCHED`) | Reaktiftir; portföy %8-%15 drawdown yaşadıktan sonra devreye girer.

 | Proaktif **Risk Budget Çarpanı** ($\lambda_{EW} \in [0.25, 1.00]$) ve kademeli brüt maruziyet tavanı uygulanması. | **ZORUNLU** |
| **7. Veri Zamanlaması ve Standartizasyon** | Bölüm 36 & Bölüm 71.1 PIT kontrolleri | EOD makro/kredi verileri ile intraday hisse fiyatları arasında *look-ahead* veya *stale* karşılaştırma riski var.

 | Zorunlu **Temporal Alignment Envelope** (`analysis_timestamp`, `market_data_cutoff`, `session_state`, `stale_data_flag`) şeması. | **ÖNEMLİ** |
| **8. Tarihsel Test ve Re-Entry** | Bölüm 81A (4'lü Walk-Forward Ablation) | Kriz öncesi liderlik süresi (lead time) ve kriz sonrası yeniden alım kuralı yok.

 | **Kriz Olay Penceresi Backtest Protokolü** (2008, 2020, 2022, 2023) ve **Histerezisli Kademeli Re-Entry Merdiveni**. | **ÖNEMLİ** |

---

### ÖNERİLEN GLOBAL MARKET EARLY WARNING MİMARİSİ

Mevcut ARFEZ v7.0 ana döngüsünde (Bölüm 47.1 ve 71.1) yer alan **Adım 5 (Veri Tazeliği)** ile **Adım 6 (Makro Rejim, Sektör ve Cross-Asset Bağlamı)** arasına konumlandırılacak, mevcut `ARFEZ_Score` ağırlık tablosunu (W-2026-11-B) bozmayan yatay bir **Sistemik Erken Uyarı Mimarisi** önerilmektedir:

```text
[VERİ KATMANI + TEMPORAL ALIGNMENT ENVELOPE]
       │
       ├──► 1. GLOBAL MARKET RADAR (GMR)         ──► Makro, Faiz Eğrisi (2s10s), Reel Faiz, DXY, Enerji/Emtia Şokları
       ├──► 2. FINANCIAL STRESS MONITOR (FSM)    ──► HY/IG Kredi Spreadleri, CCC Stresi, Banka Gücü, Fonlama/Likidite
       └──► 3. MARKET STRUCTURE RADAR (MSR)      ──► Breadth (% > 50/200 SMA, NH-NL, RSP/SPY), VIX Term Structure, Korelasyon
                                │
                                ▼
               [4. SYSTEMIC RISK ENGINE (SRE)]
          (Normalizasyon + Bağımsız Alan Doğrulaması + Süreklilik)
                                │
                                ▼
               [5. PORTFOLIO RISK OVERLAY (PRO)]
          (Portföy Ortak Faktör Betası + Stres Korelasyonu + Nakit Tamponu)
                                │
                                ▼
               [6. ARFEZ DECISION LAYER (ADL)]
          (NORMAL | EARLY_WARNING | RISK_ESCALATION | SYSTEMIC_CRISIS)
                                │
         ┌──────────────────────┼──────────────────────┐
         ▼                      ▼                      ▼
  [AL Motoru / WAIT]    [SAT Motoru S_Regime]   [Kill Switch Koordinasyonu]

```

#### 1. Global Market Radar (GMR) — Makro ve Aktarım Kanalı İzleyicisi

* **Amaç:** Enflasyon, para politikası sıkılaşması, döviz likiditesi ve emtia arz şoklarının finansal sisteme aktarım hızını ölçmek.
* **Temel Göstergeler:**
* **ABD Getiri Eğrisi & Reel Faiz:** 10Y–2Y spread değişim hızı (bear steepening / keskin inversiyon), 10Y TIPS reel getiri sıçraması ($\Delta \text{TIPS}_{20d}$).
* **Dolar Likidite Baskısı:** DXY 20 günlük Z-skoru ve gelişen piyasa / küresel dolar fonlama baskısı.
* **Enflasyon ve Büyüme Sürprizleri:** Fed politika beklentisi kayması (2Y Treasury getirisi 20 günlük değişimi), ISM PMI yeni siparişler daralması (<48).
* **Jeopolitik / Enerji Şoku:** WTI/Brent petrol 15 günlük şok artışı (> +20% arz şoku eşiği) ve altın/bakır oranı (`Gold / Copper` 20G değişimi — deflasyonist/stagflasyonist kaçış sinyali).



#### 2. Financial Stress Monitor (FSM) — Öncü Kredi ve Likidite Dedektörü

* **Amaç:** Hisse senedi endeksleri henüz zirveye yakınken borç ve bankacılık piyasasında başlayan kırılmayı yakalamak.
* **Temel Göstergeler:**
* **Kredi Spreadleri (OAS):** ICE BofA US High Yield Index OAS (`BAMLH0A0HYM2`), CCC & Lower OAS (`BAMLH0A3HYC`) ve Investment Grade OAS (`BAMLC0A0CM`). Özellikle **CCC–BB kalite makasının** açılması yatırımcıların en riskli bilançolardan kaçtığını gösterir.
* **Kredi Türevleri / ETF Vekilleri:** CDX North America High Yield / Investment Grade spreadleri (ücretsiz/düşük maliyetli günlük vekil: `HYG / IEF` ve `JNK / LQD` fiyat oranları ve opsiyon ima edilen volatiliteleri).
* **Bankacılık Sektörü Stresi:** KBW Nasdaq Bank Index (`BKX`) veya `KRE / SPY` (Bölgesel Bankalar / S&P 500) göreceli güç kırılımı (2023 SVB krizinin birincil öncü sinyali).
* **Fonlama ve Likidite Daralması:** St. Louis Fed Financial Stress Index (`STLFSI4`), Chicago Fed National Financial Conditions Index (`NFCI`), SOFR – Effective Fed Funds Rate (EFFR) farkı, Fed Reverse Repo (`RRPONTSYD`) ve banka rezerv değişimleri.
* **Tahvil Piyasası Bozulması:** ICE BofA MOVE Index (tahvil volatilitesi — Hazine piyasası likidite derinliği bozulması).



#### 3. Market Structure Radar (MSR) — Piyasa İç Yapısı ve Kırılganlık İzleyicisi

* **Amaç:** Endekslerin birkaç mega-cap hisseyle ayakta tutulduğu "içi boşalmış ralli" dönemlerini tespit etmek.
* **Temel Göstergeler:**
* **Volatilite Yapısı:** VIX seviyesi tek başına gecikmelidir; bunun yerine **VIX Vadeli İşlemler Eğrisi ($VIX / VIX3M$ oranı)** izlenir. Oranın $> 1.00$ (backwardation) olması yakın vadeli kurumsal hedge paniğinin başladığını gösterir. Ayrıca VVIX (volatilitenin volatilitesi) $> 110$ seviyesi erken uyarıdır.
* **Piyasa Genişliği (Market Breadth):**
* S&P 500 hisselerinin 50 günlük (`% > 50-SMA`) ve 200 günlük (`% > 200-SMA`) ortalamaların üzerinde olma oranları.
* **Liderlik Daralması:** S&P 500 Eşit Ağırlıklı Endeks (`RSP`) / Piyasa Değeri Ağırlıklı Endeks (`SPY`) 50 günlük göreceli güç eğimi. S&P 500 zirve yaparken `RSP/SPY` 50G dibine iniyorsa (Hindenburg / dar liderlik) yapısal kırılganlık yüksektir.
* NYSE/NASDAQ Net New Highs – New Lows (`NH - NL`) 10 günlük hareketli ortalaması ve Advance/Decline Line negatif uyumsuzluğu.


* **Sektörler Arası Yayılım ve Korelasyon:** 11 GICS sektör ETF'sinin (`XLK, XLF, XLE, XLV, XLI, XLY, XLP, XLU, XLB, XLRE, XLC`) 20 günlük ortalama ikili korelasyonu ($\bar{\rho}_{sector, 20d}$). Normalde 0.35–0.50 bandında olan sektör korelasyonunun **> 0.70** üzerine sıçraması, piyasanın mikro hikayeleri bırakıp tek bir makro risk fiyatlamasına geçtiğini gösterir.



#### Veri Zamanlaması ve Standartizasyon Zarfı (Temporal Alignment Envelope)

10.12.2026 raporlarında gözlemlenen farklı veri kesim saatleri sorununu çözmek için, her sistemik risk değerlendirmesi şu zorunlu meta-veri zarfı ile mühürlenir:

* `analysis_timestamp`: Hesaplamanın yapıldığı UTC zaman damgası (ISO-8601).
* `market_data_cutoff`: Kullanılan en son piyasa gözleminin kapanış/kesim saati (ör. `2026-12-10T21:00:00Z` NYSE EOD).
* `session_state`: `PRE_MARKET` | `REGULAR_OPEN` | `AFTER_HOURS` | `CLOSED`.
* `data_source`: Birincil kaynak kodu (ör. `FRED:BAMLH0A0HYM2`, `CBOE:VIX3M`).
* `data_freshness`: Veri türüne göre izin verilen maksimum gecikme toleransı (Intraday fiyatlar için $\le 15\text{ dk}$, FRED EOD kredi/faiz serileri için $T-1$ ABD iş günü kapanışı, haftalık `NFCI`/`STLFSI4` için $T-5$ iş günü).
* `stale_data_flag`: Tolerans aşıldığında `true` işaretlenir.
* `data_quality_status`: `VALID` | `PARTIAL_DEGRADED` | `STALE_FALLBACK` | `UNAVAILABLE`.
* **Kural:** Kredi spreadleri ve breadth göstergeleri **yalnızca günlük ABD kapanış (EOD) verileriyle** güncellenir; gün içi seans hareketleriyle (intraday noise) EOD kredi verileri karıştırılarak yanlış rejim sıçraması üretilmez. Gün içi acil müdahale yalnızca `VIX / VIX3M` veya `Kill Switch` katmanında tetiklenir.

---

### SYSTEMIC RISK ENGINE KARAR MANTIĞI

Sistemik Risk Motoru (SRE), tek bir göstergenin aşırı değer üretmesiyle yanlış kriz ilan etmesini önlemek için **Robust Normalizasyon + Çoklu Alan Doğrulaması + Süreklilik (Persistence)** mimarisini kullanır.

#### Adım 1: Robust Normalizasyon (0–100 Alt Radar Skorları)

Finansal kriz serileri kalın kuyruklu (fat-tailed) olduğundan standart aritmetik ortalama yerine ARFEZ Bölüm 78A.5'teki medyan ve MAD tabanlı sağlam Z-skoru kullanılır:


$$Z_{i,t} = \frac{X_{i,t} - \text{median}(X_{i, t-252:t-1})}{\max(1.4826 \times \text{MAD}_{252}, \epsilon)}$$

* Her gösterge için **seviye** ($Z_{level}$) ve **20 günlük değişim hızı** ($Z_{roc, 20d}$) hesaplanır; kriz riski skoru $S_{i,t} = \text{clip}\left(50 + 20 \cdot \max(Z_{level}, 0.75 \cdot Z_{roc, 20d}), 0, 100\right)$ formülüyle $[0, 100]$ aralığına eşlenir (yalnızca stres yönündeki sapmalar risk puanı üretir).
* **Radar Skorları:**
* $R_{GMR} \in [0, 100]$: Global Market Radar skoru (Faiz/Eğri %35, DXY/Likidite %25, Enflasyon/Büyüme %25, Enerji/Jeopolitik %15).
* $R_{FSM} \in [0, 100]$: Financial Stress Monitor skoru (HY & CCC OAS %40, Bankacılık/KRE-BKX %25, Fonlama/SOFR-NFCI %20, MOVE/Tahvil Volatilitesi %15).
* $R_{MSR} \in [0, 100]$: Market Structure Radar skoru (Breadth `% > 50/200 SMA` & `RSP/SPY` %40, VIX Term Structure $VIX/VIX3M$ %35, Sektör Korelasyonu %25).



#### Adım 2: Bağımsız Alan Doğrulaması ve Bileşik Sistemik Risk Skoru ($SRS_t$)

* **Ağırlıklı Temel Skor:** Kredi ve likidite stresi en güvenilir öncü gösterge olduğu için en yüksek ağırlığı alır:

$$SRS_{\text{raw}, t} = 0.25 \cdot R_{GMR, t} + 0.45 \cdot R_{FSM, t} + 0.30 \cdot R_{MSR, t}$$


* **Çoklu Doğrulama Çarpanı ($M_{\text{confirm}}$):**
* Bir radarın "aktif uyarı" sayılma eşiği: $R_k \ge 65$.
* Aktif radar sayısı $N_{\text{active}} = \sum_{k \in \{GMR, FSM, MSR\}} \mathbb{I}(R_k \ge 65)$:
* $N_{\text{active}} = 0$ veya $1$ ise: $M_{\text{confirm}} = 0.85$ (Tek alan gürültüsü bastırılır; örneğin sadece VIX yükselmiş ama kredi spreadleri ve breadth sağlamsa kriz ilan edilmez).
* $N_{\text{active}} = 2$ ise: $M_{\text{confirm}} = 1.00$ (İki bağımsız alan birbirini doğruluyor).
* $N_{\text{active}} = 3$ ise: $M_{\text{confirm}} = 1.15$ (Senkronize sistemik bozulma).




* **Süreklilik Filtresi (Persistence):**

$$SRS_t = \text{clip}\left(\text{EMA}_3(SRS_{\text{raw}, t} \cdot M_{\text{confirm}}), 0, 100\right)$$


* **Hızlı Şok İstisnası (Fast-Track Override):** Eğer $R_{FSM, t} \ge 85$ (ör. HY OAS 5 günde $> +75\text{ bp}$ açılmış veya banka endeksi çökmüş) **VE** $VIX / VIX3M > 1.05$ ise $\text{EMA}_3$ gecikmesi beklenmeden anlık skor ($SRS_{\text{raw}, t} \cdot M_{\text{confirm}}$) doğrudan geçerli sayılır.



#### Adım 3: ARFEZ Decision Layer Durum Geçişleri ve Histerezis

Yanlış alarmları ve sürekli durum gidip gelmelerini (whipsaw) önlemek için **yükseltme (escalation)** ve **düşürme (de-escalation)** eşikleri asimetrik (histerezis bantlı) tasarlanmıştır:

| Sistemik Risk Durumu | Yükseltme (Giriş) Koşulu | Düşürme (Çıkış) Koşulu | Portföy Risk Bütçesi Çarpanı ($\lambda_{EW}$) | Maksimum Brüt Hisse Maruziyeti | Karar Mekanizması Etkisi |
| --- | --- | --- | --- | --- | --- |
| **`NORMAL`** | Varsayılan durum ($SRS_t < 50$) | $SRS_t < 42$ (en az 5 iş günü) | **1.00** | %100 (Politika tavanı) | Standart ARFEZ v7.0 kuralları geçerlidir. |
| **`EARLY_WARNING`** | $50 \le SRS_t < 68$ **VEYA** ($R_{FSM} \ge 65$ ve $R_{MSR} \ge 60$) | $SRS_t < 42$ (5 iş günü kalıcılık) | **0.75** | **%75** (Min %25 nakit/T-Bill) | Yeni yüksek beta/yüksek değerleme (Val_Z > 1.5) alımları `WAIT`; portföydeki en zayıf/aşırı yoğunlaşmış pozisyonlarda ilk kademe (%15–%25) kâr realizasyonu değerlendirilir. |
| **`RISK_ESCALATION`** | $68 \le SRS_t < 82$ (en az 2 bağımsız radar $\ge 65$) | $SRS_t < 58$ (5 iş günü kalıcılık) | **0.45** | **%50** (Min %50 nakit/T-Bill) | Tüm yeni AL sinyalleri kilitlenir (`WAIT — SYSTEMIC_ESCALATION`). SAT motorunda `trim_score` 5 puan sıkılaştırılır. Korelasyonu yüksek ortak faktör pozisyonları %25–%50 azaltılır. |
| **`SYSTEMIC_CRISIS`** | $SRS_t \ge 82$ **VEYA** Fast-Track Şok ($R_{FSM} \ge 85 \land VIX/VIX3M > 1.05$) | $SRS_t < 70$ (en az 7 iş günü kalıcılık + kredi spread daralması) | **0.20** | **%20–%25** (Min %75–%80 nakit) | Sistemsel sermaye koruma modu. `S_Regime` otomatik `CRISIS_STRESS` (100) seviyesine çekilir. Sadece savunmacı/nakit akışı güçlü Core varlıklar korunur, diğerleri kademeli kapatılır. |

---

### PORTFOLIO RISK OVERLAY TASARIMI

Mevcut ARFEZ v7.0 portföy kuralları (Bölüm 61.7 ve 76.4) tek hisse (%7), sektör (%25) ve tema (%30) sınırlarını kontrol etmektedir. Ancak 10 Aralık 2026 portföy denetiminde açıkça görüldüğü üzere, GOOGL (%15.30), DDOG (%14.03), META (%10.95) ve SKHY (%10.88) pozisyonları yüzeyde "yazılım, reklam, yarı iletken" gibi görünse de, yatırılan sermayenin **%100'ü** tek bir **AI CapEx & Uzun Süreli (Long-Duration) Faiz Hassasiyeti** faktörüne maruzdur.

**Portfolio Risk Overlay (PRO)** katmanı, SRE'den gelen sistemik risk sinyalini mevcut portföyün gerçek kırılganlığı ile çarparak **Portföye Özgü Sistemik Etki Skorunu ($P_{impact}$)** hesaplar:

1. **Stres Koşullu Korelasyon Matrisi ($\Sigma_{\text{stress}}$):**
* Normal dönem 60 günlük korelasyon matrisi ($\Sigma_{\text{normal}}$) yerine, tarihsel stres günlerinin (VIX $> 25$ veya HY OAS günlük değişimi $> +10\text{ bp}$ olan günler) koşullu korelasyon matrisi hesaplanır.
* **Etkin Bağımsız Bahis Sayısı ($N_{\text{eff}}$):** Portföy ağırlık vektörü $w$ ve stres korelasyon matrisi kullanılarak:

$$N_{\text{eff, stress}} = \frac{1}{w^T \Sigma_{\text{stress}} w}$$



Eğer $N_{\text{eff, stress}} < 2.5$ ise portföy çeşitlendirmesi illüzyondur (tüm hisseler aynı anda düşecektir).


2. **Ortak Makro & Kredi Faktör Duyarlılığı (Portfolio Factor Betas):**
* Portföydeki her hissenin son 252 iş günündeki getirisi; (a) **Kredi Spread Değişimi ($\Delta \text{HY\_OAS}$)**, (b) **Reel Faiz Değişimi ($\Delta \text{US10Y\_Real}$)** ve (c) **Likidite/Volatilite Faktörü ($\Delta \text{VIX}$)** üzerine çoklu regresyona tabi tutularak portföy ağırlıklı sistemik beta ($\beta_{\text{port, sys}}$) hesaplanır.


3. **Kişiselleştirilmiş Risk Azaltma Önceliklendirmesi:**
* `EARLY_WARNING` veya `RISK_ESCALATION` tetiklendiğinde tüm hisseler körlemesine eşit oranda satılmaz. Satış/azaltım önceliği **Marjinal Stres Risk Katkısı ($MCTR_i$)** en yüksek olan hisseden başlar:

$$MCTR_i = w_i \cdot \frac{(\Sigma_{\text{stress}} w)_i}{\sqrt{w^T \Sigma_{\text{stress}} w}} \times \left(1 + \max(0, \text{Val\_Z}_i) + \text{Debt\_Fragility}_i\right)$$


* **Pratik Sonuç:** Örneğin 10.12.2026 portföyünde DDOG (F/K ~244x, yüksek beta ve yüksek $MCTR$) ilk sırada azaltılırken, halihazırda %48.83 nakit tamponu bulunduğundan sistem gereksiz komisyon maliyeti (Midas sabit komisyon etkisi) yaratacak panik satışlarından kaçınır.





---

### EARLY WARNING – KILL SWITCH GÖREV AYRIMI

ARFEZ v7.0'ın en kritik mimari kurallarından biri (Bölüm 61.7 ve EK-G), **piyasa rejimi ile portföyün kendi zararının birbirine karıştırılmamasıdır**. Early Warning Engine ve Kill Switch iki ayrı savunma hattı olarak görev yapar:

| Boyut | Global Market Early Warning Engine (SRE + PRO) | ARFEZ Kill Switch (Bölüm 80 / EK-G) |
| --- | --- | --- |
| **Temel Amaç** | **Proaktif Sermaye Koruma:** Piyasa çöküşü gerçekleşmeden önce makro, kredi ve piyasa iç yapısı bozulmalarını yakalayarak portföy maruziyetini kademeli daraltmak. | **Reaktif Sigorta / Devre Kesici:** Portföyde gerçekleşen ani kayıpları, sistem/veri arızalarını veya siyah kuğu şoklarını anında durdurmak. |
| **Girdi Verileri** | Dış piyasa öncü göstergeleri (HY/CCC OAS, VIX/VIX3M, Breadth, Banka endeksi, makro likidite). Portföy K/Z'si girdi **olamaz**. | İç portföy kayıpları (günlük zarar -%2/-%4/-%6, drawdown -%8/-%12/-%15), veri bozulması (`DATA_CORRUPT`), yürütme anomalisi.

 |
| **Zamanlama** | Olay öncesi / erken bozulma fazı (günler–haftalar öncesinden kademeli uyarı). | Olay anı / eşik ihlali anı (milisaniye / seans içi anında kilitleme). |
| **Ürettiği Aksiyon** | Portföy brüt maruziyet tavanını düşürme (%100 → %75 → %50 → %20), risk bütçesi çarpanını ($\lambda_{EW}$) kısma, yüksek betalı pozisyonlarda kademeli `TRIM` önerisi. | Yeni alım sinyallerini tamamen kilitleme (`RESTRICTED` / `TRIGGERED` / `LATCHED`), soğuma süresi (`COOLDOWN`) başlatma, insan onayı zorunluluğu.

 |
| **Öncelik Kuralı (Veto)** | Kill Switch limitlerini asla gevşetemez. Normal modda (`NORMAL`) olsa bile Kill Switch `TRIGGERED` ise sistem kilitli kalır. | **Mutlak Üstünlük (Hard Veto):** Kill Switch her zaman Early Warning'in üzerindedir. |
| **Stop-Loss Etkileşimi** | ARFEZ v7.0 felsefesini (Bölüm 76.11.1: krizde stop gevşek tutulur ki whipsaw olmasın, ancak pozisyon boyutu küçültülür) korur.

 | `TRIGGERED` durumunda rejimi `CRISIS_STRESS` ($M=4.0, \alpha=0.50$) olarak zorlar.

 |

---

### VERİ KAYNAKLARI VE MALİYET ANALİZİ

ARFEZ v7.0'ın mevcut düşük maliyetli/açık veri felsefesini korumak amacıyla önerilen veri setleri için birincil kurumsal kaynaklar ve düşük maliyetli/ücretsiz alternatifler karşılaştırılmıştır:

| Veri Grubu | Gösterge / Seri | Birincil Sağlayıcı | Maliyet | Güncelleme & Gecikme | Tarihsel Erişim | Kalite & Entegrasyon Zorluğu |
| --- | --- | --- | --- | --- | --- | --- |
| **Kredi Spreadleri** | HY OAS (`BAMLH0A0HYM2`), CCC OAS (`BAMLH0A3HYC`), IG OAS (`BAMLC0A0CM`) | **FRED (St. Louis Fed)** / ICE Data Indices | **Ücretsiz** (FRED API) | Günlük EOD ($T+1$ sabahı güncellenir) | 1996'dan günümüze tam PIT serisi | Yüksek kalite; Python `fredapi` / CSV ile çok kolay entegrasyon. |
| **Kredi Vekili (Gün İçi)** | `HYG`, `JNK`, `LQD`, `IEF` fiyat ve opsiyon IV oranları | Yahoo Finance / Polygon.io / CBOE | **Ücretsiz / Düşük** ($0–$29/ay) | Seans içi (15 dk gecikmeli veya anlık) | 2007'den günümüze | Orta-Yüksek; CDS verisi pahalı olduğu için **en iyi ücretsiz alternatif**. |
| **Kurumsal CDS Endeksleri** | CDX NA IG / CDX NA HY | S&P Global Market Intelligence / Bloomberg | **Çok Pahalı** ($15.000+/yıl) | Gün içi / EOD | Tam tarihsel | **GEREKSİZ:** Bireysel portföy ölçeği için maliyet-etkin değil; FRED OAS + `HYG/IEF` ikilisi %92+ korelasyonla ikame eder. |
| **Fonlama & Sistemik Stres** | `STLFSI4`, `NFCI`, `SOFR`, `EFFR`, `RRPONTSYD`, `T10Y2Y`, `DFII10` | **FRED (St. Louis Fed)** | **Ücretsiz** | Günlük / Haftalık | 1990'lardan günümüze | Yüksek kalite; resmi merkez bankası verisi, sıfır lisans maliyeti. |
| **Volatilite Term Yapısı** | `VIX`, `VIX3M` (3-Month VIX), `VVIX` | **CBOE** / Yahoo Finance (`^VIX`, `^VIX3M`) | **Ücretsiz** | Günlük / 15 dk gecikmeli | 2007'den günümüze | Yüksek kalite; $VIX / VIX3M$ oranı kriz erken uyarısı için kritik. |
| **Tahvil Volatilitesi** | ICE BofA MOVE Index (`^MOVE`) | ICE / Yahoo Finance | **Ücretsiz** | Günlük EOD | 2002'den günümüze | Yüksek kalite; Hazine piyasası likidite şoklarını yakalar. |
| **Market Breadth & Liderlik** | `RSP / SPY` oranı, 11 GICS Sektör ETF'leri (`XLK`..`XLC`) | Polygon.io / Tiingo / Yahoo Finance | **Ücretsiz / Düşük** ($0–$30/ay) | Günlük EOD / Intraday | 2003'ten günümüze | Çok kolay; mevcut ARFEZ evrenindeki OHLCV boru hattından hesaplanır. |
| **Endeks İçi Breadth** | S&P 500 `% > 50-SMA`, `% > 200-SMA`, NYSE `NH - NL` | Barchart / Finviz / ARFEZ 50-60 Hisse Evreni | **Ücretsiz / Düşük** | Günlük EOD | Barchart'ta sınırlı; ARFEZ evreninden hesaplanabilir | ARFEZ'in kendi 40–60 likit ABD hissesi evreninden (Bölüm 76.7) deterministik olarak üretilebilir.

 |

---

### TARİHSEL KRİZ TESTLERİ VE DOĞRULAMA YÖNTEMİ

*Epistemolojik Not: Bu tasarım aşamasında önerilen Systemic Risk Engine üzerinde henüz kodlanmış bir Python backtest koşulmamıştır. Aşağıdaki tarihsel analiz, literatürdeki kamuya açık piyasa verilerinin (FRED kredi spreadleri, CBOE VIX term yapısı, S&P 500 genişlik verileri) kronolojik davranışına dayanan yapısal olay analizidir.*

1. **2008 Küresel Finansal Krizi (Lehman Çöküşü — Eylül 2008):**
* **Görülebilecek Sinyaller:** S&P 500 Ekim 2007'de zirve yaptıktan sonra Mayıs 2008'de tepki yükselişi yaşarken, HY OAS 2007 yazında 250 bp'den 600+ bp'ye yükselmiş, bankacılık endeksi (`BKX`) 2007 ortasından itibaren S&P 500'den keskin biçimde ayrışmıştı. Ağustos 2008 sonunda HY OAS 800 bp'yi aşmış ve `KRE/BKX` çökmüştü (Lehman iflasından 2–3 hafta önce).
* **Sistem Davranışı:** `FSM` (kredi + banka stresi) ve `MSR` (breadth bozulması) senkronize biçimde 2008 ortasında `RISK_ESCALATION`, Eylül 2008 başında `SYSTEMIC_CRISIS` üreterek portföy maruziyetini %20 tabanına çekerdi.
* **Gecikmeli Kalan Sinyal:** VIX 15 Eylül 2008'e kadar 25–30 bandında kalarak asıl patlamayı (80+) gecikmeli verdi.


2. **2020 COVID-19 Piyasa Çöküşü (Şubat – Mart 2020):**
* **Görülebilecek Sinyaller:** S&P 500 19 Şubat 2020'de tüm zamanların zirvesini görürken, Ocak sonundan itibaren Bakır/Altın oranı düşmüş, `RSP/SPY` zayıflamış ve HY OAS 19–24 Şubat arasında 356 bp'den 430+ bp'ye sıçramıştı. 24–25 Şubat'ta $VIX / VIX3M > 1.05$ (backwardation) ve sektör korelasyonu $> 0.80$ eşiği aşılmıştı (S&P 500 henüz zirveden sadece ~%4-%6 aşağıdayken).
* **Sistem Davranışı:** Standart $\text{EMA}_3$ filtresi tek başına 2–3 gün gecikme yaratabilirdi; ancak tasarlanan **Fast-Track Override** ($R_{FSM} \ge 85 \land VIX/VIX3M > 1.05$) 25–27 Şubat 2020'de devreye girerek -%34'lük ana çöküş dalgasının büyük kısmından koruma sağlardı.


3. **2022 Faiz Artışları ve Tahvil Piyasası Baskısı (Ocak – Ekim 2022):**
* **Görülebilecek Sinyaller:** Kasım 2021 – Ocak 2022 döneminde endeks zirvedeyken NASDAQ yeni dipleri (`NH - NL`) rekor seviyede negatife dönmüş, `GMR` (10Y TIPS reel getiri sıçraması ve 2Y getiri şoku) ile `MSR` (breadth çöküşü) Ocak 2022 ortasında eşzamanlı bozulmuştu.
* **Sistem Davranışı:** Ani bir tek günlük çöküşten ziyade yavaş bir ayı piyasası olduğu için sistem Şubat 2022'de `EARLY_WARNING` → `RISK_ESCALATION` moduna geçerek brüt maruziyeti %50'de tutar ve yüksek değerlemeli teknoloji hisselerini (Portfolio Risk Overlay) erken budardı.


4. **2023 ABD Bölgesel Bankacılık Stresi (SVB / Signature Bank — Mart 2023):**
* **Görülebilecek Sinyaller:** S&P 500 ve Mega-Cap Tech (`XLK`) yükselirken, Şubat 2023 sonunda `KRE / SPY` oranı sert kırılmış, `MOVE` endeksi 140 üzerine fırlamış ve 2Y Hazine getirisi tarihsel rekor hızda düşmüştü.
* **Sistem Davranışı:** `FSM` tek başına çok yüksek puan üretmesine rağmen, `MSR` (mega-cap teknoloji rallisi nedeniyle breadth karışık) ve `GMR` tam onay vermediği için sistem **yanlış tam kriz ilan etmek yerine** `EARLY_WARNING` (maruziyet %75, finans/banka sektörüne yasak) seviyesinde kalarak 2023 baharındaki teknoloji rallisini tamamen kaçırmazdı.



#### Zorunlu Tarihsel Doğrulama Protokolü (Bölüm 81A Uyumlu)

Sistem canlıya alınmadan önce 2007–2026 arası Point-in-Time (PIT) FRED + CBOE + NYSE verileri üzerinde şu 4 metrikle test edilmelidir:

1. **Crisis Recall & Lead Time:** 2008, 2011 (ABD Not İndirimi), 2015–2016 (Enerji/Çin Kredi Stresi), 2018 Q4 (Volmageddon / Fed Sıkılaşması), 2020 COVID ve 2022 Ayı Piyasası dönemlerinde endeks dip noktasına ulaşmadan en az %10–%15 önce uyarı üretme oranı ($\text{Hedef} \ge \%80$).
2. **False Positive Drag (Yanlış Alarm Maliyeti):** S&P 500'ün %10'dan az düzeltme yapıp zirveyi geçtiği dönemlerde (ör. 2019, 2021, 2024 yaz düzeltmeleri) `RISK_ESCALATION` veya `SYSTEMIC_CRISIS` üretme sıklığı ($\text{Hedef} \le 1.5\text{ kez/yıl}$) ve getiri kaybı ($\le \%2.5/\text{yıl}$).
3. **Max Drawdown İyileştirmesi:** Standart ARFEZ portföyüne kıyasla maksimum düşüşte en az %30–%40 göreceli iyileşme.
4. **Re-Entry Gecikme Maliyeti:** Kriz dibinden sonraki ilk 60 günlük toparlanmada sistemin nakitte kalarak kaçırdığı getiri oranı.

---

### YANLIŞ ALARM VE GECİKMELİ UYARI RİSKLERİ

Erken uyarı sistemlerindeki temel mühendislik gerilimi **Hassasiyet (Sensitivity / Erken Uyarı)** ile **Özgüllük (Specificity / Yanlış Alarm Önleme)** arasındadır. Bu gerilimi dengelemek için şu mekanizmalar tasarlanmıştır:

1. **Çoklu Alan Doğrulama Kilidi (Anti-False Positive):** Tek bir göstergenin (ör. VIX'in tek günlük %20 sıçraması veya tek bir jeopolitik haber) sistemi `RISK_ESCALATION` moduna sokması yasaktır. En az **iki bağımsız risk alanının** (örneğin hem kredi spreadleri hem piyasa genişliği) eşik üstünde olması gerekir.
2. **Histerezis ve Asimetrik Zaman Pencereleri:**
* **Risk Yükseltme:** `EARLY_WARNING` için 2 gün, `RISK_ESCALATION` için 2–3 gün, Fast-Track kredi/volatilite şoku için **0 gün (anlık)** gecikme uygulanır.
* **Risk Düşürme (Re-Entry Merdiveni):** Kriz sonrası "ayı tuzağı" (dead-cat bounce) rallilerine aldanmamak için risk düşürme daha yavaş ve kanıta dayalıdır:
* `SYSTEMIC_CRISIS` $\rightarrow$ `RISK_ESCALATION`: $SRS_t < 70$ koşulunun **7 işlem günü** korunması VE HY OAS'ın 20G zirvesinden en az %10 daralmış olması.
* `RISK_ESCALATION` $\rightarrow$ `EARLY_WARNING`: $SRS_t < 58$ koşulunun **5 işlem günü** korunması VE S&P 500'ün 20-EMA üzerine yerleşmesi.
* `EARLY_WARNING` $\rightarrow$ `NORMAL`: $SRS_t < 42$ koşulunun **5 işlem günü** korunması VE `% > 50-SMA` genişliğinin %50 üzerine çıkması.




3. **Zayıf Yönler ve Başarısız Olabileceği Koşullar:**
* **Dışsal Ani Şoklar (Exogenous Black Swans):** Öncesinde hiçbir kredi veya genişlik bozulması olmayan ani bir siber saldırı, savaş ilanı veya borsa altyapı çöküşünde SRE önceden uyarı veremez. Bu senaryoda koruma görevi **Kill Switch** ve **Stop-Loss** katmanlarına aittir.
* **Merkez Bankası Likidite Müdahalesi (Fed Put):** 23 Mart 2020'de Fed'in sınırsız QE ve kurumsal tahvil alımı açıklaması gibi ani politika dönüşlerinde, kredi spreadleri (FRED EOD) 1–2 gün gecikmeli daraldığı için sistem piyasaya dönüşte (re-entry) ilk %5–%8'lik dip sıçramasını kaçırabilir.
* **Küçük Portföylerde İşlem Maliyeti Sürtünmesi:** 10.12.2026 raporunda görülen ~$1.875 portföy büyüklüğü ve sabit $1.50/işlem komisyon yapısında, sık durum geçişleri (ör. `NORMAL` $\leftrightarrow$ `EARLY_WARNING`) yüksek komisyon erozyonu yaratır. Bu nedenle portföy özsermayesi $< \$10.000$ iken `EARLY_WARNING` aşamasında yeni alımlar durdurulmalı (`WAIT`), ancak mevcut pozisyonlarda kısmi satış (`TRIM`) yalnızca `RISK_ESCALATION` seviyesinde uygulanmalıdır.





---

### ARFEZ v7.0 İLE ENTEGRASYON PLANI

Yeni mimari, ARFEZ AI v7.0'ın mevcut çalışan bileşenlerinin yerine geçmez; onlara deterministik üst-katman bağlamı (context) ve risk çarpanı sağlar:

1. **Korunan ve Değiştirilmeyen Bileşenler:**
* **Bölüm 78.1 (`ARFEZ_Score` W-2026-11-B):** Mevcut 11 faktörlü ağırlık tablosu ve 0–100 skorlama mantığı aynen korunur. Hatta BULGU-007'de eksik olduğu tespit edilen `S_macro` (%13) ve `S_cross_asset` (%8) alt skorları, doğrudan `GMR`, `FSM` ve `MSR`'nin deterministik çıktılarından beslenerek formül boşluğu kapatılır.


* **Bölüm 79 & 79A (Stop-Loss, Chandelier Exit, Profit Floor):** Stop monotonluğu ($\text{Stop}_t \ge \text{Stop}_{t-1}$) ve rejim bazlı $M$ çarpanları korunur.


* **Bölüm 80 (Kill Switch) & v7.0 Güvenlik Kilitleri (`LIVE_EXECUTION_ALLOWED: false` vb.):** Hiçbir eşik gevşetilmez.




2. **Yeni Sistemden Veri Alacak Bileşenler:**
* **`S_Regime` (Bölüm 78A.6):** Mevcut manuel/basit rejim haritası, `ARFEZ Decision Layer` çıktısıyla deterministik olarak eşlenir:


* `NORMAL` $\rightarrow$ Mevcut teknik/makro rejim (`RISK_ON` / `NEUTRAL`)
* `EARLY_WARNING` $\rightarrow$ `TRANSITION` ($M=3.0, \alpha=0.60, \text{trim\_score}=65$)


* `RISK_ESCALATION` $\rightarrow$ `RISK_OFF` ($M=3.5, \alpha=0.55, \text{trim\_score}=60$)


* `SYSTEMIC_CRISIS` $\rightarrow$ `CRISIS_STRESS` ($M=4.0, \alpha=0.50, \text{trim\_score}=55$)




* **Pozisyon Boyutlandırma ve Risk Bütçesi (Bölüm 79.2):** Tek işlem risk yüzdesi ($\text{risk\_pct}$) ve portföy brüt maruziyet tavanı, `Portfolio Risk Overlay` tarafından üretilen $\lambda_{EW}$ çarpanı ile ölçeklenir:

$$\text{Effective\_Risk\_Pct} = \text{Base\_Risk\_Pct} \times \lambda_{EW}$$


* **WAIT Karar Matrisi (Bölüm D.5 / 77 Adım 13):** Mevcut `WAIT — REGIME_LOCK` kodunun yanına `WAIT — EARLY_WARNING_CAP` ve `WAIT — FACTOR_CROWDING_OVERLAY` neden kodları eklenir.


* **Excel / Rapor Çıktısı (Bölüm 24 / EK-N):** Mevcut 17 kanonik sekmeden `MACRO_REGIME` ve `RISK_METRICS` sekmelerine `SRS_Score`, `GMR/FSM/MSR` alt skorları, `Systemic_State`, `N_eff_stress` ve `market_data_cutoff` sütunları eklenir.





---

### ÖNCELİK SIRASINA GÖRE ÇÖZÜM LİSTESİ

1. **[ZORUNLU — P0] Temporal Alignment Envelope (Veri Zamanlaması Standartizasyonu):** `analysis_timestamp`, `market_data_cutoff`, `session_state`, `data_freshness`, `stale_data_flag` ve `data_quality_status` alanlarının zorunlu hale getirilmesi; EOD kredi/makro verileri ile intraday hisse fiyatlarının aynı zaman dilimindeymiş gibi karşılaştırılmasının engellenmesi.
2. **[ZORUNLU — P0] Financial Stress Monitor (FSM) ve Global Market Radar (GMR) Kurulumu:** Ücretsiz FRED (`BAMLH0A0HYM2`, `BAMLH0A3HYC`, `BAMLC0A0CM`, `STLFSI4`, `NFCI`, `T10Y2Y`, `DFII10`) ve CBOE (`VIX`, `VIX3M`, `MOVE`) verileriyle kredi/likidite stresinin deterministik Z-skorlanması.
3. **[ZORUNLU — P0] Market Structure Radar (MSR) Kurulumu:** `RSP/SPY` liderlik oranı, sektörler arası 20G ortalama korelasyon ($\bar{\rho}_{sector}$) ve ARFEZ evreni içi `% > 50/200-SMA` genişlik metriklerinin eklenmesi.
4. **[ZORUNLU — P0] Systemic Risk Engine (SRE) & ARFEZ Decision Layer Entegrasyonu:** 2-of-3 bağımsız alan doğrulaması, $\text{EMA}_3$ süreklilik filtresi, Fast-Track Şok kuralı ve 4 durumlu (`NORMAL`, `EARLY_WARNING`, `RISK_ESCALATION`, `SYSTEMIC_CRISIS`) histerezis karar matrisinin `S_Regime` ve `Risk Budget` üzerine bağlanması.
5. **[ZORUNLU — P1] Portfolio Risk Overlay (PRO) Tasarımı:** Stres koşullu korelasyon matrisi ($\Sigma_{\text{stress}}$), etkin çeşitlendirme sayısı ($N_{\text{eff, stress}}$) ve Marjinal Stres Risk Katkısı ($MCTR_i$) tabanlı kademeli pozisyon azaltım sıralaması.
6. **[ÖNEMLİ — P1] Tarihsel Kriz Backtesti ve Kalibrasyon (2008, 2020, 2022, 2023):** Önerilen eşiklerin (65, 50/68/82) walk-forward ve kriz olay penceresi üzerinde test edilerek yanlış alarm oranının doğrulanması.
7. **[ÖNEMLİ — P2] Küçük Portföy Komisyon Filtresi:** Özsermaye $< \$10.000$ iken sabit işlem komisyonu erozyonunu önlemek için `EARLY_WARNING` aşamasında yalnızca yeni alımları durdurma, kısmi satışı `RISK_ESCALATION` eşiğine öteleme kuralı.
8. **[OPSİYONEL — P3] Gün İçi Opsiyon Akışı ve Gamma Exposure (GEX) Derinleştirmesi:** Endeks seviyesinde net dealer gamma profilinin (`SPX GEX`) negatif bölgeye geçişinin `MSR` içine eklenmesi.
9. **[GEREKSİZ] Kurumsal Bloomberg / S&P CDX Canlı Lisansları ve Level-2/3 Emir Defteri Akışları:** Mevcut portföy ölçeği ve ARFEZ'in düşük maliyetli deterministik mimarisi için maliyet-etkin değildir; FRED + CBOE + ETF vekilleri yeterli doğruluk sağlamaktadır.

---

### AÇIKTA KALAN SORUNLAR VE VERİ İHTİYAÇLARI

1. **Parametre Optimizasyonu ve OOS Doğrulama Eksikliği (`OWNER_DECISION_REQUIRED`):** Raporda sunulan radar ağırlıkları (`0.25 GMR / 0.45 FSM / 0.30 MSR`) ve durum geçiş eşikleri (`50 / 68 / 82`) kurumsal finans literatürüne dayalı başlangıç mimari değerleridir; ARFEZ Bölüm 35 ve 81A uyarınca tarihsel walk-forward testinden geçmeden kanonik sabit olarak kilitlenmemelidir.


2. **Gün İçi Kredi Vekili Kalibrasyonu:** FRED kredi spreadleri (`BAMLH0A0HYM2`) EOD ($T+1$) yayınlandığı için, seans içi ani kredi şoklarında `HYG / IEF` oranı ve `HYG` opsiyon ima edilen volatilitesinin FRED spreadleriyle anlık eşleme katsayısının kalibre edilmesi gerekmektedir.
3. **ARFEZ Evreni Dışı Varlıkların Portföy Overlay Etkisi:** 10.12.2026 portföyünde görülen BIST hissesi (ASELS) gibi kapsam dışı varlıkların, ABD portföyüyle kur/gelişen piyasa likiditesi üzerinden taşıdığı dolaylı korelasyonun raporlama katmanında nasıl gösterileceği netleştirilmelidir.


4. **Kapasite ve Hız Limitleri (API Rate Limits):** Ücretsiz FRED ve Yahoo/CBOE veri çekimlerinin günlük sabah analizi (Bölüm 23) öncesinde tek bir önbellek (cache) katmanında toplanarak API kesintilerine karşı `STALE_FALLBACK` prosedürünün tanımlanması gerekir.



---

### NİHAİ TEKNİK ÖNERİ

ARFEZ AI v7.0'ın mevcut hisse seçim ve mikro-risk mimarisi (PIT disiplini, stop monotonluğu, Kill Switch, tarihsel VaR/ES) sağlam bir temel sunmaktadır; ancak tekil hisse sinyallerine odaklanan yapının büyük piyasa çöküşlerinde sermayeyi koruyabilmesi için **kredi stresi ve piyasa iç yapısı odaklı proaktif bir üst katman** zorunludur.

Nihai entegrasyon aşamasında ana şartnameye eklenecek çözüm; mevcut `ARFEZ_Score` ağırlık tablosunu ve `Kill Switch` eşiklerini değiştirmeden, `Global Market Radar`, `Financial Stress Monitor` ve `Market Structure Radar` verilerini **2-of-3 bağımsız alan doğrulaması** ve **histerezisli durum makinesi** ile işleyen **Systemic Risk Engine + Portfolio Risk Overlay** modülü olarak konumlandırılmalıdır. Bu yapı, sistemin normal piyasa düzeltmelerinde gereksiz komisyon ve fırsat maliyeti yaratmasını engellerken, gerçek sistemik kırılmalarda portföy riskini kayıplar derinleşmeden kademeli olarak nakde çekmesini ve kriz sonrasında kurallı biçimde yeniden piyasaya dönmesini sağlayacaktır.
