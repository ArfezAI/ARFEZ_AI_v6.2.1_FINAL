# ARFEZ AI v7.0: GLOBAL MARKET EARLY WARNING VE SİSTEMİK RİSK ÇÖZÜM ARAŞTIRMASI

**Statü:** Bağımsız araştırma ve mimari tasarım. Kod yazılmadı, şartname değiştirilmedi.

**Çalışma sınırları (açıkça):**
- Bu oturumda canlı veri çekilmedi, web araması yapılmadı, backtest koşulmadı.
- Şartname bulguları `ARFEZ_AI_v7.0.md` metninin statik incelemesine dayanır. Etiket: **[ŞARTNAME]**.
- Tarihsel kriz rakamları ve veri sağlayıcı bilgileri hafızadandır, **doğrulanmamıştır**. Etiket: **[HAFIZA]**. Kullanmadan önce birincil kaynaktan teyit edilmelidir.
- Eşikler ve çarpanlar bilimsel sonuç değil, kalibrasyon bekleyen başlangıç hipotezidir. Etiket: **[HİPOTEZ]**.
- Tüm sistem çıktıları şartnamenin `LIVE_EXECUTION_ALLOWED: false` sınırı içinde kalır: öneri / `ACTION_REQUIRED`, emir değil.

---

## 1. YÖNETİCİ ÖZETİ

**Ana bulgu.** v7.0'da sistemik risk için üç ayrı parça var: piyasa rejimi etiketi, `S_Regime` alt skoru ve gerçekleşmiş kayba bağlı Kill Switch. Bunları birbirine bağlayan bir erken uyarı karar katmanı yok. Daha kritik olan, mevcut zincirin yapısal olarak sistemik riski pozisyon azaltmaya çeviremediğidir:

1. Rejim sınıflandırıcısının algoritması tanımsızdır (Bölüm 77 Adım 4 yalnızca "rejim belirlenir" der). `CRISIS_STRESS` kriterleri (Bölüm 38.3) neredeyse tamamen eş zamanlı veya gecikmeli göstergelerdir.
2. `S_Regime` ağırlığı 0.10'dur. Faz-1'de normalize sonrası 0.1613'tür. Rejim 100 puan (`CRISIS_STRESS`) olsa bile `Exit_Risk_Score`'a yalnızca ≈16.1 puan ekler. `CRISIS_STRESS` için TRIM tetik eşiği 55'tir. Yani rejim tek başına TRIM üretemez. Trend ve momentum alt skorları da bozulmadıkça sistemik risk pozisyona yansımaz. Zarardaki pozisyonlarda R-bazlı TRIM eşikleri de çalışmaz, çünkü `R_gain` kârdan beslenir.
3. `S_macro` (%13) ve cross-asset (%8) için Bölüm 78'de formül yoktur (yalnızca S_tech, S_fund, DCF ve forecast tanımlı). Ayrıca makro faktör tüm hisseler için aynı olduğundan hisseler arası ayrım üretmez, yalnızca tüm skorları kaydırır. Sistemik risk toplamsal bir skor terimi değil, bir **kapı (gate)** olmalıdır.
4. Kill Switch (−%2/−%4/−%6 günlük, −%8/−%12/−%15 drawdown) gerçekleşmiş kayıp tetikler. Doğru ve korunmalıdır, ama önleyici değildir.

**Önerilen çözüm (özet).**
- Üç radar (Global Market, Financial Stress, Market Structure), her biri 0–100 **alan skoru** üretir.
- **Systemic Risk Engine** durumu ağırlıklı toplamla değil, **bağımsız kanıt aileleri arasında onay + süreklilik + veri güvenilirliği** kurallarıyla belirler. Skor yalnızca gösterge panelidir.
- Dört durum: `NORMAL → EARLY_WARNING → RISK_ESCALATION → SYSTEMIC_CRISIS`. Yukarı çıkış hızlı, aşağı iniş yavaş ve kademeli olur (histerezis, asgari bekleme süresi).
- **Portfolio Risk Overlay**, portföyü faktör maruziyetleri ve stres korelasyonuyla değerlendirir. Hedef: senaryo stres kaybı ≤ şartnamede zaten tanımlı `PORTFOLIO_STRESS_CAP_PCT = 0.08`. Böylece yeni sayısal bütçe icat edilmez.
- Erken Uyarı Motoru yalnızca **sıkılaştırabilir**, gevşetemez ve Kill Switch'i geçersiz kılamaz. Kill Switch eşiklerine dokunulmaz.
- Yeniden giriş, **kredi/fonlama temizliği + genişlik onarımı + zaman şartı** içeren kademeli bir merdivendir. Yalnızca fiyata bakılmaz.
- Doğrulama, önceden kaydedilmiş kriz/düzeltme listesi, lider zaman ve yanlış alarm metrikleri, basit bir 200-günlük-ortalama + HY-spread kuralına karşı kıyas ve "bu kadar az örnekte parametre fit etme" disiplini ile yapılır.

**Dürüst sınır:** ABD'de tarihsel olarak ≈6–8 anlamlı kriz epizodu var. Sistem bu örneklemle istatistiksel olarak "kanıtlanamaz", yalnızca **tutarsızlık ve gecikme açısından sınanabilir**. Bu yüzden tasarım parametre sayısını bilinçli olarak az tutar.

---

## 2. MEVCUT ARFEZ MİMARİSİNİN EKSİKLİKLERİ

| # | Bulgu | Dayanak [ŞARTNAME] | Önem |
|---|---|---|---|
| E1 | Rejim sınıflandırıcı algoritması yok. Bölüm 11 yalnızca erken uyarı *listesi* verir ("skorlar yeniden değerlendirilir", formül yok) | Bölüm 11, 77 Adım 4, 38.3 | Kritik |
| E2 | `CRISIS_STRESS` kriterlerinde kredi spreadi "tek günde >%25 genişleme" ve "VaR99 aşımı" gibi eş zamanlı/gecikmeli koşullar var. HY OAS'ın tek günde %25 açılması fiilen yalnızca çöküş sonrası görülür. Öncü işlevi zayıf | 38.3 | Yüksek |
| E3 | Sistemik risk → pozisyon azaltma zinciri yok. `S_Regime` etkisi ≈16 puanla sınırlı. SAT yalnızca *hisse düzeyi* bozulmayı görür | 78A.1, 76.11.1 | Kritik |
| E4 | `S_macro`, `S_sector`, `S_sent` formülleri 78'de yok. %21 yön skoru ağırlığı tanımsız | 77 Adım 5, 78.1–78.5 | Yüksek |
| E5 | Piyasa genişliği yalnızca `S_Regime` modifikatörü (NH−NL negatif → +5). Yüzdesel genişlik, A/D–endeks ıraksaması, liderlik daralması yok | 78A.6 | Yüksek |
| E6 | Portföy düzeyinde ortak faktör hesabı yok. Korelasyon kuralı (0.75/0.90) giriş anında ikili, normal dönem içindir. Stres korelasyonu v4.1 Bölüm 63.6'da var ama KISIM V tarihsel izdir, KISIM VI'ya taşınmamış | 76.4, 63.6 (tarihsel) | Yüksek |
| E7 | `PORTFOLIO_STRESS_CAP_PCT = 0.08` tanımlı. Karar akışı Adım 12'de bu parametrenin uygulandığı bir kapı bulamadım (VaR, sektör, faktör, korelasyon sayılıyor). Taradığım kadarıyla kullanılmıyor | 76.4, 77 Adım 12 | Orta |
| E8 | Kill Switch yalnızca gerçekleşmiş kayıp. Bu bilinçli ve doğru bir tasarım, ama önleyici katman yok | 76.5, 80 | Yüksek |
| E9 | Zaman standardizasyonu kısmi: `asof_date`, `available_at`, `quality_status`, veri modu var. `market_data_cutoff`, `session_state`, kaynak bazlı yayın gecikmesi, "karışık kesim" bayrağı yok. Bayatlık eşiği 24 saat (`STALE_DATA_THRESHOLD_HOURS`), gün içi risk kararı için kaba | 76.9, EK-F `data_sanity_guard` | Yüksek |
| E10 | Erken uyarı için tarihsel test protokolü yok. Backtest şartı hisse stratejisine yöneliktir | 81, 81A | Yüksek |
| E11 | Yeniden giriş mekanizması yalnızca *Kill Switch* için var (`RECOVERING`, 5 iş günü). Risk-azaltma sonrası piyasaya dönüş kuralı yok. T-BILL park mantığı (86) rotasyon içindir | 80, 86 | Orta |

**Kırmızı takım notu (ilgili ajana yönlendirilecek).** Bölüm 76.11.1'de `RISK_OFF` M=3.5 ve `CRISIS_STRESS` M=4.0'dır, yani kriz rejiminde Chandelier çarpanı büyür. Monotonluk (`Stop_t ≥ Stop_{t-1}`) sayesinde mevcut stop gevşemez, ama kriz rejimi *yeni* chandelier mesafesini genişletir. Kâr koruma α düşer (0.50). Bu "whipsaw önleme" gerekçesiyle tutarlıdır, ancak kriz anında koruyucu davranışın TRIM eşiklerine bağımlı olduğu anlamına gelir (E3). Bu, sistemik katmanın neden ayrı bir azaltma kanalı gerektirdiğinin ek gerekçesidir.

---

## 3. HER EKSİKLİK İÇİN ÖNERİLEN ÇÖZÜM

### 3.1 Global Market Early Warning (E1, E2)
**Çözüm:** Rejim sınıflandırıcıyı yeniden yazmak yerine, rejimin *üstüne* ayrı bir `systemic_state` eklemek. Mevcut 6 etiketli rejim korunur ve aşağıdaki **taban eşlemesi** ile sıkılaşır (şartnamenin G.4 "daha koruyucu limit uygulanır" ilkesiyle uyumlu):

| `systemic_state` | SAT/S_Regime için etkin rejim tabanı |
|---|---|
| NORMAL | taban yok |
| EARLY_WARNING | en az `NEUTRAL`→`TRANSITION` |
| RISK_ESCALATION | en az `RISK_OFF` |
| SYSTEMIC_CRISIS | `CRISIS_STRESS` |

`CRISIS_STRESS` için Bölüm 38.3'teki mevcut kriterler **silinmez**; SYSTEMIC_CRISIS'e giden hızlı yol (fast-path) olarak kalır.

### 3.2 Credit / Financial Stress (E2)
Kredi göstergeleri **tetikleyici ailede** yer alır (aşağıda "plumbing" ailesi). Her biri hem seviye hem hız (20 günlük değişim) olarak ölçülür. Kredi tek başına kriz ilan etmez; en az bir başka bağımsız aileyle onay gerekir.

### 3.3 Market Structure (E5)
Endeks yüksekteyken iç zayıflığı ölçen **"gizli zayıflık" göstergesi**: endeks 52 haftalık zirvenin %3'ü içindeyken `%>200DMA` düşük veya A/D çizgisi ıraksıyor. Ayrıca ağırlıklı/eşit ağırlıklı oran ve sektör katılımı. Ayrıntı 5. bölümde.

### 3.4 Systemic Risk Engine (E3)
Skor toplamı yerine **aile-bazlı onay kuralı + süreklilik + veri kalitesi kapısı**. Sistemik risk, hisse skoruna eklenen bir terim değil, pozisyon büyüklüğü/üst sınırına uygulanan bir **kapıdır**.

### 3.5 Portfolio Risk Overlay (E6, E7)
Faktör beta + stres korelasyonu + senaryo kaybı + marjinal stres katkısı. `PORTFOLIO_STRESS_CAP_PCT` fiilen kullanıma alınır.

### 3.6 Early Warning ↔ Kill Switch (E8)
Görev ayrımı ve tek bir arbitraj kuralı: **etkin kısıt = ikisinden en kısıtlayıcı**. EWE yalnızca kısıtlayabilir (7. bölüm).

### 3.7 Veri zamanlaması (E9)
Alanlar ve politika 8. bölümde.

### 3.8 Tarihsel test (E10)
Önceden kayıtlı olay listesi, lider zaman, yanlış alarm, kıyas kuralı ve sızıntı denetimi. Bölüm 9.

---

## 4. ÖNERİLEN GLOBAL MARKET EARLY WARNING MİMARİSİ

Önerilen başlangıç çerçevesini (Radar → Engine → Overlay → Decision) **büyük ölçüde koruyorum**, iki değişiklikle:

1. **"Vulnerability" (kırılganlık, yavaş) ile "Trigger" (tetik, hızlı) ayrımı** eklenir. Akademik gerekçe: Adrian–Boyarchenko–Giannone "Vulnerable Growth" (AER 2019) ve Gilchrist–Zakrajšek (AER 2012) kredi koşullarının *riskin dağılımını* etkilediğini, ama zamanlamayı vermediğini savunur [HAFIZA]. Makro/jeopolitik alan kırılganlığı yükseltir, **tek başına tetikleyemez**.
2. Financial Stress Monitor ve Global Market Radar'ın bir kısmı (kredi, fonlama) tek bir **"plumbing" (finansal altyapı) ailesinde** toplanır. Aksi halde aynı olay (kredi stresi) üç kez sayılır. Şartname B.3 çift sayım ilkesiyle uyumlu.

```
VERİ KATMANI (PIT, cutoff politikası, kalite etiketi)
   │
   ├─ GLOBAL MARKET RADAR  ──► G  (VULNERABILITY, yavaş; tek başına tetikleyemez)
   ├─ FINANCIAL STRESS MON.──► C (kredi), F (fonlama/likidite), B (bankacılık)  [PLUMBING ailesi]
   └─ MARKET STRUCTURE R.  ──► V (vol/çapraz-varlık)  [MARKET-IMPLIED ailesi]
                               S (iç yapı/genişlik)   [EQUITY-INTERNAL ailesi]
                                    │
                         SYSTEMIC RISK ENGINE
              (aile onayı + süreklilik + veri güveni + histerezis)
                                    │  systemic_state, SRI (gösterge), confidence
                         PORTFOLIO RISK OVERLAY
              (faktör beta, stres korelasyonu, senaryo kaybı ≤ %8 cap)
                                    │  exposure_cap, overlay_reduce_request
                         ARFEZ DECISION LAYER
        (mevcut AL/SAT akışına: kapı, boyut çarpanı, rejim tabanı)
              ▲                                    ▲
              │                                    │
        KILL SWITCH (gerçekleşmiş kayıp, değişmez) ─ arbitraj: en kısıtlayıcı kazanır
```

**Mevcut bileşenlere göre sınıflandırma** (tasarım önerisi, hepsi mevcut yapıya ek):

| Bileşen | Sınıf | Gerekçe |
|---|---|---|
| Plumbing ailesi (C, F, B) | **ZORUNLU** | En güçlü öncü grup (aşağıda) |
| Equity-internal (S) | **ZORUNLU** | "Endeks güçlü, iç yapı zayıf" tespiti |
| Market-implied (V) | **ZORUNLU** | Ucuz, gerçek zamanlı, onay kanalı |
| Vulnerability (G) | **ÖNEMLİ** | Eşik düşürücü ön bilgi |
| Portfolio Overlay | **ZORUNLU** | Aksi halde sistem hisse bazlı kalır |
| Re-entry merdiveni | **ZORUNLU** | Aksi halde nakitte takılma riski |
| Dağılım/korelasyon uzantıları (absorption ratio vb.) | **ÖNEMLİ** | |
| CDS, çapraz kur bazisi, SRISK/CoVaR | **OPSİYONEL / GEREKSİZ** (maliyet, bölüm 8) | |

---

## 5. SYSTEMIC RISK ENGINE KARAR MANTIĞI

### 5.1 Gösterge normalizasyonu
Her gösterge *i* için iki bileşen:
- `P_level` = göstergenin kendi geçmişindeki **yüzdelik sırası** (genişleyen/kayan pencere, en az 5 yıl PIT geçmiş; yoksa `INSUFFICIENT_HISTORY` ve alan skoru dışı).
- `P_vel` = 20 günlük değişimin kendi geçmişindeki yüzdelik sırası.

`s_i = 100 × (0.5·P_level + 0.5·P_vel)` **[HİPOTEZ]**. Yüzdelik tercih edilir çünkü dağılım varsayımı gerektirmez; şartname normal-dağılım tabanlı yöntemleri zaten yasaklar. Yön işareti göstergeye göre çevrilir (örn. `%>200DMA` düşükse stres yüksek).

### 5.2 Alan skorları ve veri güveni
`D_k = ağırlıklı ortalama(s_i)`, **mevcut göstergeler üzerinden yeniden normalize**. Kural: alan kapsaması < %60 ise alan `DEGRADED`.

**Eksik veri asimetrisi (kritik):**
- Yükseltme için eksik veri **nötr** sayılır (veri uydurulmaz, eksiklik kriz kanıtı sayılmaz). Bir API kesintisi sistemik kriz üretemez.
- İndirme/yeniden giriş için eksik veri **engelleyicidir**. Veri yoksa risk "bitti" denemez.

Haftalık/aylık seriler (NFCI, STLFSI, SLOOS, EBP) yalnızca **yavaş onaylayıcı** olarak kullanılır, tetikleyici olamaz.

### 5.3 Aileler ve bağımsızlık

| Aile | Alanlar | Kanıt türü |
|---|---|---|
| **P (plumbing)** | C kredi, F fonlama/likidite, B bankacılık | Finansman koşulları |
| **M (market-implied)** | V vol, term yapısı, çapraz-varlık stres | Opsiyon/vadeli fiyatlama |
| **E (equity-internal)** | S genişlik, liderlik, korelasyon | Hisse iç yapısı |

Bu üç ailenin birbirinden *göreli bağımsız* olması, "çoklu doğrulama" şartının (D kriteri) pratik karşılığıdır. Tam bağımsızlık iddia edilmez: krizde hepsi birlikte hareket eder, ama erken evrede farklı hızlarda bozulurlar.

### 5.4 Durum kuralları [HİPOTEZ — kalibre edilmemiş]
Tanımlar: `θ_A = 60` (alarm), `θ_S = 80` (güçlü), `θ_clear = 50` (histerezis). Aile "alarmda" sayılır: ailenin en yüksek alan skoru ≥ θ_A ve **son 3 seansın en az 2'sinde** koşul sağlanmış (süreklilik). Hızlı yol: hız bileşeni aşırıysa (örn. `P_vel ≥ 95`) tek seans yeterli.

| Durum | Giriş koşulu | Çıkış |
|---|---|---|
| **NORMAL** | Aşağıdakiler değil | – |
| **EARLY_WARNING** | (≥1 aile alarmda, süreklilik sağlanmış) **VEYA** (G yüksek ve herhangi bir alan ≥ θ_A) | Tüm alanlar < θ_clear, ≥10 seans |
| **RISK_ESCALATION** | ≥2 **farklı** aile alarmda ve bunlardan biri P veya E **VEYA** bir aile güçlü (≥θ_S) + başka ailede alarm | P ve E alarmsız, ≥5 seans |
| **SYSTEMIC_CRISIS** | 3 aile alarmda **VEYA** (P güçlü + M alarmda) **VEYA** mevcut `CRISIS_STRESS` kriterleri (38.3, fast-path) | RISK_ESCALATION koşullarına dönüş, ≥5 seans asgari bekleme |

**Çıkış kuralları (histerezis):** aşağı geçiş **bir seviye** olur, atlanmaz. Yukarı geçiş atlayabilir. Plumbing ailesi temizlenmeden RISK_ESCALATION'dan çıkılamaz (kredi/fonlama öncü olduğu için son temizlenen olmalı). Çıkışta asgari bekleme süreleri whipsaw'u keser.

**`SRI` (0–100)**, ağırlıklı toplam, **yalnızca gösterge/izleme amaçlıdır, durumu belirlemez**. Başlangıç ağırlıkları [HİPOTEZ, veriye fit edilmedi]: kredi 0.25, fonlama 0.15, banka 0.10, vol 0.15, yapı 0.25, makro dışarıda. Tek bir ağırlıklı toplamın aynı anda hem eşik hem karar olması "tek gösterge çöküşü" riskini taşıdığı için bilinçli olarak durum belirlemede kullanılmıyor.

### 5.5 Gösterge seti

**Tetikleyici katman (günlük, ZORUNLU çekirdek ≈12):**

| Alan | Gösterge | Not |
|---|---|---|
| C | HY OAS (seviye + 20g değişim) | CCC–BB ayrışması (düşük kalite primi) ÖNEMLİ |
| C | IG OAS | ÖNEMLİ |
| C | HYG/IEF veya HYG/LQD fiyat oranı | Gerçek zamanlı vekil. ETF'ler stres anında NAV'dan sapabilir (örn. Mart 2020) [HAFIZA]. Spread serisinin *yerine değil, hız kanalı olarak* |
| F | SOFR − faiz koridoru, repo sıçramaları, SRF/iskonto penceresi kullanımı | Yeni-LIBOR dünyasında TED yerine; NY Fed + H.4.1 |
| F | MOVE (tahvil vol) | ÖNEMLİ |
| B | KRE (bölgesel banka ETF) ve BKX'in SPY'a göre göreli drawdown'u | 2023 tipi olay için |
| B | 2Y getiri 5 günlük değişimi (kaçış-kalite) | ÖNEMLİ |
| V | VIX seviyesi + VIX/VIX3M (backwardation) | VVIX ÖNEMLİ |
| S | S&P 500'de `%>200DMA`, `%>50DMA` | Kendi hesaplarsın, PIT üye listesi gerekir |
| S | A/D çizgisi vs endeks ıraksaması; NH−NL | |
| S | RSP/SPY (eşit/kapitalizasyon ağırlıklı) 60g | liderlik daralması |
| S | Sektör katılımı (50DMA üzerindeki sektör sayısı /11) | |
| S | Ortalama ikili korelasyon (60g/20g) | ÖNEMLİ |

**Kırılganlık katmanı (ÖNEMLİ, yavaş):** 10Y−3M eğri, işsizlik başvuruları, Sahm kuralı, jeopolitik risk endeksi (GPR), EPU, petrol şoku, Fed/merkez bankası takvimi.

**"Gizli zayıflık" tespiti (VIII-3):** `Index within 3% of 252g high` **VE** (`%>200DMA` < %50 veya A/D çizgisi kendi zirvesinden belirgin düşük) → E ailesi alarmı. Eşikler [HİPOTEZ].

### 5.6 Normal düzeltme vs sistemik kriz
Ayırt edici: düzeltmede **P ailesi sakin kalır** (kredi/fonlama temiz), düşüş tek faktörlüdür, VIX geri döner. Sistemik krizde P ailesi M/E ile birlikte bozulur. **Plumbing doğrulaması olmadan SYSTEMIC_CRISIS (yalnızca fast-path hariç) ilan edilmez.** 2022 ve Nisan 2025 gibi epizotlar bu ayrımın test örnekleridir.

---

## 6. PORTFOLIO RISK OVERLAY TASARIMI

### 6.1 Faktör maruziyeti
Her pozisyon için 252 günlük regresyon (en az 120 gözlem, büzme/ridge, eşlenik faktörleri sıralı ortogonalize):

`r_i = α + β_MKT·MKT + β_RATE·ΔY10 + β_CREDIT·(HYG−IEF) + β_USD·USD + β_AI·(SMH−SPY) + β_VOL·ΔVIX + ε`

Ek: **stres betası**, yalnızca SPY ≤ −%1.5 günlerde tahmin edilen aşağı-yön betası. Normal beta stres dönemini hafife alır.

Portföy: `B_P = Σ w_i β_i`. Veri yetersizse beta "bilinmiyor" işaretlenir, sıfır varsayılmaz (şartname 61.7 ile tutarlı).

### 6.2 Stres korelasyonu ve etkin bahis sayısı
- `ρ_stress`: SPY alt-desil veya VIX üst-desil günlerinden hesaplanır (5+ yıl).
- `N_eff` = (Σλ)² / Σλ² (korelasyon matrisi özdeğerleri, participation ratio) → hem normal hem stres için.
- Risk katkısı HHI'sı (Euler katkıları), ağırlık HHI'sından değil.
- Mevcut >0.75/0.90 kuralı giriş filtresi olarak **korunur**.

### 6.3 Senaryo stres kaybı
`L_s = −Σ_f B_P,f · ΔF_{s,f} − idio_haircut`. Senaryo kütüphanesi:
- Tarihsel tekrar: 2008 H2, 2020 Şubat–Mart, 2022 H1, Mart 2023, Nisan 2025 [HAFIZA, faktör şokları veriden hesaplanmalı].
- Sentetik: kredi şoku (HY OAS +300bp), faiz şoku (10Y +100bp/ay), "AI unwind" (SMH −%30).

`PVS = L_s / Equity`. Eşik: **`PORTFOLIO_STRESS_CAP_PCT = 0.08`** (mevcut parametre). Durumla senaryo eşlemesi:

| Durum | Geçerli senaryo |
|---|---|
| NORMAL | Bilgilendirme + yeni giriş kapısı |
| EARLY_WARNING | Ortalama tarihsel şiddet |
| RISK_ESCALATION | Üst-çeyrek şiddet |
| SYSTEMIC_CRISIS | En kötü tarihsel senaryo |

### 6.4 Maruziyet üst sınırı ve azaltma
`Cap_exposure = min(durum_üst_sınırı, k·1)`, `k = 0.08 / PVS`. Durum üst sınırları **[HİPOTEZ]**: NORMAL %100, EARLY_WARNING %90 (yeni nakit dağıtımı sınırı), RISK_ESCALATION %70, SYSTEMIC_CRISIS %40. Uzun-yön, kaldıraçsız sistem; fazlası T-BILL_4W'ye (mevcut `CASH_DEFAULT`).

**Hangi pozisyonlar azaltılır:** azalan sırayla **marjinal stres katkısı / USD** (∂L/∂w_i). Aynı durumda zayıf `Exit_Risk_Score` ve düşük kalite önceliklidir. Açgözlü (greedy) seçim PVS ≤ cap olana kadar sürer. *Core pozisyonların muafiyeti proje sahibi kararıdır* (şartname earnings'te Core'u muaf tutuyor, sistemik krizde ayrı tartışılmalı).

**Hız (VIII-8):**
- RISK_ESCALATION: gerekli azaltmanın ~üçte biri/seans (3 seansa yayılır), hız aşırıysa tek seansa sıkışır.
- SYSTEMIC_CRISIS: en fazla 1–2 seans. Likidite sınırları (`MAX_ADV_PARTICIPATION`) geçerli kalır.
- Her adım `OVERLAY_REDUCE_REQUEST` olarak üretilir, emir olarak değil; `MANUAL_PORTFOLIO` modunda kullanıcı onayı gerekir (79A.5).

### 6.5 Yeni giriş kapısı
AL adayı, eklendiğinde PVS'yi cap üzerine çıkaracaksa → `WAIT("SYSTEMIC_OVERLAY_LOCK")`. Bu mevcut Adım 12 mantığının doğal uzantısıdır, ayrı bir motor değildir.

### 6.6 Sayısal örnek (**kurgusal, gerçek veri değil**)
Dört pozisyon (örn. beta_MKT ≈1.2–1.4, AI betası yüksek), toplam equity 100.000 USD. Kredi şoku senaryosunda portföy kaybı 11.200 USD (%11.2) hesaplanır. `k = 0.08/0.112 = 0.714` → toplam maruziyet ≈%71'e inmelidir. Marjinal katkısı en yüksek iki yarı iletken/AI pozisyonu öncelikle küçültülür. *Bu bir tasarım örneğidir. Gerçek betalar hesaplanmadı.*

---

## 7. EARLY WARNING – KILL SWITCH GÖREV AYRIMI

| | **Early Warning Engine** | **Kill Switch (mevcut, değişmez)** |
|---|---|---|
| Tetik | Öncü/eş zamanlı piyasa verisi | **Gerçekleşmiş** günlük kayıp, drawdown |
| Amaç | Kayıp oluşmadan **maruziyeti** yönetmek | Kayıp gerçekleştikten sonra **sistemi** kilitlemek |
| Hız | Olasılıksal, kademeli | Mekanik, kesin |
| Hata türü | Yanlış alarm (maliyet: fırsat) | Gecikme (maliyet: gerçekleşmiş zarar) |
| Çıkış | Histerezis + temizlik + bekleme | `RECOVERING`, 8 koşul, onay |
| Yetki | Yalnızca **sıkılaştırır** | Kilitler, tam durdurur |

**Bağlayıcı arbitraj kuralları (öneri):**
1. `etkin_kısıt = en kısıtlayıcı(EWE durumu, KS durumu)`. KS `LATCHED` her şeyi geçersiz kılar.
2. EWE, KS eşiklerini değiştirmez, KS durumunu tek başına ilerletmez veya sıfırlamaz.
3. EWE SYSTEMIC_CRISIS yalnızca *bilgi* olarak KS `RESTRICTED`/`TRIGGERED` rejim override'ına eklenemez. Bu iki mekanizmayı iç içe geçirir. Ayrı kalmaları denetlenebilirliği korur.
4. Yeniden giriş merdiveni, KS ≠ `NORMAL` iken ilerlemez.
5. İkisi aynı yönde azaltma isterse **daha agresif olan** uygulanır, çarpılmaz (mevcut 80.4 ilkesi).
6. Önleyici azaltma, Kill Switch tetiklenmesini *engelleyebilir*. Bu istenen sonuçtur, bir çelişki değil. İzleme metriği: "KS yine de tetiklendi mi?"

**Mevcut bileşenlere etki özeti:**

| Bileşen | Öneri |
|---|---|
| Kill Switch eşikleri/durum makinesi | **Korunur, dokunulmaz** |
| `S_Regime` | Sınıflandırıcı mevcut kalır. EWE sadece *taban* (floor) uygular |
| `Exit_Risk_Score` | Korunur. Hisse bazlı bozulmayı ölçmeye devam eder |
| TRIM/EXIT/Profit Floor | Korunur. Overlay ayrı bir azaltma talebi kanalı ekler |
| Risk Budget (`SINGLE_TRADE_RISK_PCT`) | Dokunulmaz. EWE yalnızca *boyut çarpanı* ve üst sınır ekler (çift cezalandırma yasağı, Bölüm 79B.3, geçerli) |
| Macro Analysis (`S_macro`) | Yön skorunda kalır. Sistemik risk skora **eklenmez**, kapı olarak ayrı çalışır |
| Günlük portföy kararı | `systemic_state` + `exposure_cap` + `confidence` yeni girdiler |

---

## 8. VERİ KAYNAKLARI VE MALİYET ANALİZİ

> **Tümü [HAFIZA]. Fiyat, güncelleme ve lisans koşulları doğrulanmadan kullanılmamalıdır.** Bilgim 2026 Haziran'a kadardır, bugün 11.12.2026.

| Veri | Sağlayıcı (olası) | Ücret | Sıklık | Tarihsel erişim / not | Zorluk |
|---|---|---|---|---|---|
| HY/CCC/IG OAS (ICE BofA) | FRED (ICE kaynaklı) | Ücretsiz, **ancak lisans nedeniyle FRED'de geçmiş kısıtlanmış olabilir**: *doğrulayın* | Günlük, ~1 gün gecikme | Uzun geçmiş gerekiyorsa ICE lisansı (pahalı) | Orta |
| Moody's Baa−10Y (BAA10Y) | FRED | Ücretsiz | Günlük | Uzun geçmiş, kaba vekil | Düşük |
| Gilchrist–Zakrajšek EBP | Federal Reserve (FEDS notları) | Ücretsiz | Aylık | Yavaş onaylayıcı | Düşük |
| NFCI | Chicago Fed | Ücretsiz | Haftalık | Revize edilir → ALFRED vintage | Düşük |
| STLFSI | St. Louis Fed (FRED) | Ücretsiz | Haftalık | Revize edilir | Düşük |
| OFR FSI | Office of Financial Research | Ücretsiz | Günlük | Çok girdili, bileşen ayrımı | Düşük–Orta |
| SOFR/repo | NY Fed | Ücretsiz | Günlük | Kısa geçmiş (2018+) | Düşük |
| H.4.1, H.8, SRF/iskonto | Federal Reserve | Ücretsiz | Haftalık | Gecikmeli | Orta |
| VIX, VIX3M, VVIX, SKEW | Cboe | Ücretsiz (gecikmeli) / ücretli feed | Gün içi/EOD | Resmi EOD tarihsel | Düşük |
| MOVE | ICE | Ücretsiz sınırlı görünürlük / ücretli veri | Günlük | Resmi veri lisanslı olabilir | Orta |
| Fiyat/ETF (SPY, HYG, KRE, SMH…) | Yahoo (gayriresmi), Tiingo, Polygon, Alpha Vantage vb. | Ücretsiz–düşük | Günlük | Kalite/lisans farkları; Yahoo üretim için zayıf | Düşük |
| S&P 500 PIT üyelik + bileşen fiyatları (genişlik hesabı için) | Norgate, Sharadar, CRSP, S&P | **Ücretli** | Günlük | Survivorship için şart | Yüksek |
| NYSE A/D, NH−NL | Borsa/StockCharts/Barchart | Ücretsiz–ücretli | Günlük | Tarihsel erişim sağlayıcıya bağlı | Orta |
| Çapraz-varlık: DXY, UST eğrisi | Fed H.15 / Treasury | Ücretsiz | Günlük | | Düşük |
| GPR, EPU | Akademik siteler (Caldara–Iacoviello; Baker–Bloom–Davis) | Ücretsiz | Günlük/aylık | | Düşük |
| CDX/iTraxx, banka CDS | S&P/ICE/Markit | **Pahalı** | Günlük | **GEREKSİZ**: HYG/spread + KRE ile %80 işlev | Yüksek |
| Çapraz kur bazisi | Bloomberg/Refinitiv | **Pahalı** | Günlük | **OPSİYONEL/GEREKSİZ** | Yüksek |
| Terminal (Bloomberg/Refinitiv) | – | **Pahalı** | – | Tek başına sorun çözmez, genelde gereksiz | – |

**Maliyet stratejisi:** çekirdek ≈12 göstergenin tamamı ücretsiz/düşük maliyetli kaynaklarla sağlanabilir. **Tek pahalı, kritik kalem: PIT S&P 500 bileşen verisi** (kendi genişlik hesabı için). Alternatif: borsa A/D ve NH−NL serilerini ücretsiz/ucuz kaynaktan alıp `%>200DMA`'yı **opsiyonel** bırakmak (daha düşük doğruluk, kabul edilebilir MVP).

**Backtest için ek zorunluluk:** revize edilen seriler (NFCI, STLFSI) için ALFRED gibi **gerçek zamanlı vintage** kullanılmazsa test geçersizdir. Şartname PIT disiplini ile aynı ilke.

### 8.1 Zaman standardizasyonu (madde I-7)
Mevcut alanlar (`asof_date`, `available_at`, `quality_status`, veri modu) korunur. Eklenmesi önerilenler:

| Alan | Anlam |
|---|---|
| `analysis_timestamp` | UTC, motorun çalıştığı an |
| `market_data_cutoff` | Verinin ait olduğu an (UTC). Kullanıcı Türkiye saatinde, borsa ET'de, bu yüzden her yerde UTC + borsa takvimi |
| `session_state` | `PRE / REGULAR / POST / CLOSED / HOLIDAY / EARLY_CLOSE` |
| `asof_session_date` | Verinin temsil ettiği NYSE seans günü |
| `data_source` | Kaynak kimliği |
| `data_freshness_s` | Saniye cinsinden yaş, **seri başına beklenen gecikme tablosuyla** karşılaştırılır |
| `stale_data_flag` | Seri başına eşik (günlük seri için ≈1 seans, haftalık seri için ≈1 hafta). 24 saat tek eşik yetmez |
| `data_quality_status` | Mevcut: `VALID / DELAYED / STALE / MISSING / CONFLICT / INVALID` |
| `cutoff_policy_id` | Karşılaştırmanın hangi kesim kuralıyla yapıldığı |

**Politika kuralları (kanonik öneri):**
1. EWE durumu yalnızca **tamamlanmış seans** verisiyle hesaplanır. EOD kesim saati sabittir.
2. **Gün içi/ön piyasa okuması "geçici (provisional)" sayılır.** Geçici okuma yalnızca *yükseltebilir*, hiçbir zaman *indiremez veya yeniden girişi başlatamaz*.
3. Farklı `cutoff_policy_id` ile üretilen iki rapor birbiriyle "dünkü karşılaştırma" olarak kullanılamaz → `CUTOFF_MISMATCH` bayrağı, durum değişimi için sayılmaz. (10.12 vs 11.12 raporlarındaki sorunun karşılığı budur.)
4. Yayın gecikmesi olan seriler (OAS, NFCI) kendi `asof` tarihiyle kullanılır, "bugünmüş gibi" değil.
5. Kritik alan bayatsa → o alan `DEGRADED`, durum yükselmesi kapı dışı, **indirme engellenir**.

---

## 9. TARİHSEL KRİZ TESTLERİ VE DOĞRULAMA YÖNTEMİ

> **Aşağıdaki tarihsel okumaların tamamı hafızadandır ve hiçbiri bu oturumda hesaplanmamıştır. "Sistem şunu görürdü" ifadeleri tahmindir, kanıt değildir.** Tarihler ve düzeyler birincil kaynaktan doğrulanmalıdır.

| Olay | Muhtemel öncü işaretler [HAFIZA] | Tahmini uyarı penceresi (hipotez) | Gecikmeli kalan | Not |
|---|---|---|---|---|
| **2007–08 GFC** | 2007 ortasında kredi spreadlerinin açılması, Ağustos 2007 fonlama/repo gerilimi, eğri tersliği, genişlik zayıflaması; VIX hâlâ görece düşük | EW: 2007 Ağu civarı; RE: 2008 Mar (Bear Stearns); SC: Eyl 2008 | VIX ve gerçekleşmiş kayıp | İlk uyarı endeks zirvesinden (Eki 2007) **önce/yakın**. P ailesinin liderliği bu örneğin ana kanıtı. SC (Lehman) endeks ~%20 düşmüşken ilan edilirdi → gecikme riski |
| **2020 COVID** | Zirve öncesi kredi/kısa vadeli sinyal zayıf; şok dışsal. Genişlik/liderlik daralmış olabilir | EW: ≈Şubat son haftası; RE: Mart başı; SC: ≈9–16 Mart | Zirve öncesi tahmin **büyük olasılıkla imkânsız** | Sistem *öngörü* değil, **ikinci ayağı kısaltma** için işe yarar. Hız fast-path şart. KS −%6 zaten devrede olabilir |
| **2022** | Fed sıkılaşması, yarı spekülatif hisselerde 2021'den itibaren iç zayıflık, eğri terslemesi, hisse–tahvil pozitif korelasyonu | EW: 2021 sonu–2022 başı; RE: 2022 H1 | – | **SC üretmemesi gerekir.** Kredi krizi değil, faiz şoku. Nakit/T-bill koruması anlamlı, tahvil değil |
| **Mart 2023 SVB** | Eğri terslemesi, banka kayıpları; 3 gün içinde ani | EW/RE: 9–10 Mart; hızlı | Öncü işaret zayıf | Banka (B) alanı alarmda, geniş kredi ılımlı, **SC üretmemeli.** Overlay'in finansal maruziyeti ölçmesi kritik |
| **Aralık 2018** | Kredi spreadleri açıldı, genişlik bozuldu | EW/RE | – | Sert ama sistemik olmayan düzeltme: yanlış alarm testi |
| **Ağu 2024 (yen carry), Nis 2025 (tarife)** | Çok hızlı V-şekilli | Yüksek vol/korelasyon, kısa süre | – | **Yeniden giriş gecikmesi** testi |

**Önemli dürüstlük notu:** Bu tablodan çıkan genel sonuç, "plumbing ailesi bazı krizlerde liderlik eder (2007–08), dışsal şoklarda (2020) liderlik etmez, ikisinde de SC gecikmeli". Bu yüzden amaç *krizi tahmin etmek* değil, **rejim kaymasının erken evresinde maruziyeti kademeli düşürmek** olarak sunulmalıdır.

### 9.1 Doğrulama protokolü (önerilen)
1. **Olay listesi ön kayıtlı:** (a) kriz = S&P ≥ %20 düşüş **veya** ≤20 seansta ≥ %10; (b) düzeltme = %10–20 arası, kriz olmayan. Liste testten önce dondurulur.
2. **Metrikler:** her olay için ilk EW/RE/SC tarihi → tepe ve −%10 noktasına göre **lider zaman** (seans); yıllık yanlış alarm sayısı; durumda geçirilen zaman %; kaçırılan kriz sayısı.
3. **Portföy etkisi:** overlay'li ve overlay'siz portföy yolu, şartnamedeki slippage/komisyon ve gap-cezalı dolum varsayımlarıyla (81.3). Raporlanacaklar: MaxDD azalması, "sigorta maliyeti" (yıllık getiri kaybı), **whipsaw maliyeti** (azaltma sonrası yükselen piyasada kaybedilen getiri), yeniden giriş gecikmesi, Calmar/Ulcer.
4. **Kıyas (zorunlu):** basit kural, örn. "S&P < 200DMA **ve** HY OAS yüzdeliği yüksek → %50 nakit". Karmaşık sistem bunu net maliyet sonrası anlamlı biçimde geçmiyorsa **devreye alınmaz** (Bölüm 74 İlke 10 ile uyumlu).
5. **Aşırı uyum kontrolü:** parametreler olaylara fit edilmez. `leave-one-crisis-out`, rastgele durum takvimi (aynı zaman-oranlı plasebo), blok bootstrap güven aralıkları, şartnamedeki DSR/PBO araçları.
6. **Yanlış alarm ölçüsü:** düzeltmelerde EW/RE süresi ve bu sürede gerçekleşen "kaçırılmış getiri".
7. **Sızıntı denetimi:** ALFRED vintage, PIT S&P üyeliği, EOD kesim politikası. Gelecek verisiyle yapılan test geçersiz (İlke 6).

---

## 10. YANLIŞ ALARM VE GECİKMELİ UYARI RİSKLERİ

| Risk | Senaryo | Azaltma |
|---|---|---|
| Yanlış pozitif: tek faktörlü düzeltme | Tarife haberi, tek sektör şoku | Aile onayı; plumbing temiz kalırsa SC yok |
| Veri hatası → sahte kriz | API/format hatası | Eksik veri yükseltmez; `DATA_SANITY_GUARD` ruhu |
| ETF-NAV sapması → sahte kredi stresi | HYG gün içi indirimi | Spread serisiyle çapraz doğrulama; ETF yalnızca hız kanalı |
| Tek gösterge aşırı ağırlık | VIX aniden sıçrar | Hiçbir alan tek başına durum üretmez |
| Gecikme: çok doğrulama | 2020 benzeri hızlı şok | Hız (velocity) fast-path, 1-seans yükseltme |
| Whipsaw: azaltıp yeniden girme | V-şekilli toparlanma | Merdiven + minimum bekleme + kademeli geri alım; maliyet raporlanır |
| Rejim kilitlenmesi | Nakitte uzun süre kalma | "Anti-stagnation": EW'de bozulma yoksa N seans sonra merdiven zorunlu ilerler |
| Overfit | 6–8 olaya fit | Az parametre, hipotez eşik, kıyas kuralı |
| Kill Switch ile çift cezalandırma | EWE azalttı, KS ayrıca kısıtladı | En kısıtlayıcı kural; çarpma yok |
| Sistemik risk ≠ portföy riski | Piyasa kötü, portföy savunmacı | Overlay: karar portföy PVS'sine bağlı, yalnızca piyasa durumuna değil |
| Likidite | Krizde ADV düşer | `MAX_ADV_PARTICIPATION` kısıtı; hız↔slippage dengesi |
| Eşik rejim kayması | Spread seviyeleri yapısal değişir | Yüzdelik tabanlı normalizasyon + periyodik yeniden kalibrasyon |

---

## 11. ARFEZ v7.0 İLE ENTEGRASYON PLANI

**Gerçek bağlanma noktaları (şartnamede mevcut):**
1. **77 Adım 4 (rejim):** `systemic_state` rejim tabanı olarak okunur. Mevcut sınıflandırıcıya dokunulmaz.
2. **77 Adım 11/12:** `exposure_cap`, boyut çarpanı (min mantığıyla) ve PVS kapısı eklenir.
3. **77A Adım 5 / 80.4:** SAT, mevcut KS override gibi `max(rejim, systemic_floor)` kullanır.
4. **78A.6 `S_Regime`:** EWE durumu bu skoru *besleyebilir*, ama sistemik riskin azaltma gücü `S_Regime` ağırlığına bağlı kalmaz. Ayrı `OVERLAY_REDUCE_REQUEST` kanalı (E3 çözümü).
5. **EK-F:** yeni `systemic:` bloğu. Tüm sayısal eşikler **`null` / OWNER_DECISION_REQUIRED** başlar, şartnamenin `null == LOCKED` ilkesine uygun (v7.0 yönetişim kuralı).
6. **Audit (77 Adım 14, `SatAuditEvent`):** `systemic_state`, `domain_scores`, `confirming_families`, `data_quality`, `cutoff_policy_id`, `overlay_pvs`, `exposure_cap`, `reason_codes` kayıt altına alınır.
7. **Yeni WAIT/reason kodları (öneri):** `SYSTEMIC_OVERLAY_LOCK`, `CUTOFF_MISMATCH`, `SYSTEMIC_DATA_DEGRADED`.

**Çelişki önleme:** (i) KS eşikleri değişmez. (ii) EWE yalnız sıkılaştırır (G.4 en koruyucu limit). (iii) Stop monotonluğu etkilenmez. (iv) `LIVE_EXECUTION_ALLOWED`, `AUTO_EXECUTE_DEFAULT` kilitleri dokunulmaz. (v) EWE çıktısı öneridir, emir değildir.

**Faz yaklaşımı:** önce **SHADOW** (karar üretir, etkilemez), sonra Faz-2 backtest, sonra PAPER; şartnamenin mevcut faz kapıları aynen geçerli.

**Başka ajanlara yönlendirilecek bulgular (analiz yapmadım):**
- `S_macro`/`S_sector`/`S_sent` formül boşluğu (E4): model/skor sahibi.
- Rejim kriz kriterleri ve `RISK_OFF/CRISIS` M çarpanı mantığı: SAT/risk sahibi.
- `PORTFOLIO_STRESS_CAP_PCT` kullanım boşluğu (E7): risk motoru sahibi.
- KISIM V'te kalan stres-korelasyon kuralının KISIM VI'ya taşınmaması: şartname editörü.

---

## 12. ÖNCELİK SIRASINA GÖRE ÇÖZÜM LİSTESİ

| Sıra | Çözüm | Sınıf |
|---|---|---|
| 1 | Zaman/kesim politikası alanları + `CUTOFF_MISMATCH` | **ZORUNLU** |
| 2 | `systemic_state` makinesi (aile onayı, süreklilik, histerezis) | **ZORUNLU** |
| 3 | Çekirdek ≈12 gösterge (kredi, fonlama, banka, vol, genişlik) | **ZORUNLU** |
| 4 | Portfolio overlay (faktör beta, stres korelasyonu, PVS ≤ %8) | **ZORUNLU** |
| 5 | EWE ↔ KS arbitrajı (en kısıtlayıcı) | **ZORUNLU** |
| 6 | Yeniden giriş merdiveni | **ZORUNLU** |
| 7 | Tarihsel test protokolü + basit kıyas kuralı | **ZORUNLU** |
| 8 | Vulnerability (makro/jeopolitik) katmanı | ÖNEMLİ |
| 9 | CCC–BB ayrışması, VVIX, MOVE, ortalama korelasyon, absorption ratio | ÖNEMLİ |
| 10 | PIT S&P 500 bileşenleriyle kendi genişlik hesabı | ÖNEMLİ (maliyetli) |
| 11 | Implied correlation (Cboe), SKEW, dağılım göstergeleri | OPSİYONEL |
| 12 | CDS, çapraz kur bazisi, SRISK/CoVaR, terminal aboneliği | GEREKSİZ (maliyet/fayda) |
| 13 | Hindenburg Omen, tek göstergeli "çöküş" kuralları, duygu/arama trendi, derin öğrenmeyle kriz tahmini | GEREKSİZ (zayıf kanıt/overfit riski) |

---

## 13. AÇIKTA KALAN SORUNLAR VE VERİ İHTİYAÇLARI

1. **Hiçbir eşik/ağırlık kanıtlanmadı.** Tümü hipotez, kalibrasyon bekliyor. Önemli ölçüde belirsiz: tarihsel örneklem ≈6–8 epizot.
2. **ICE BofA OAS erişimi/lisansı** (FRED'de kısıtlama olduğunu duydum, **doğrulanmadı**). Uzun geçmiş testi etkiler. Yedek: BAA10Y, EBP, ETF vekilleri (zayıf).
3. **PIT S&P 500 bileşen verisi** (ücretli) olmadan genişlik backtesti survivorship içerir.
4. **Gerçek portföy ekstresi ve betalar** yok (şartname AK-06: `EXTERNAL_DATA_REQUIRED`). Küçük, yoğun bir portföyde (v7.0'da anılan 4 hisse) faktör tahminleri gürültülüdür ve overlay'in "diversification" iddiası zayıftır. Birkaç pozisyonda PVS çoğunlukla tekil risktir.
5. **Core pozisyon muafiyeti** (sistemik krizde): proje sahibi kararı.
6. **Durum başına maruziyet üst sınırları** (%90/70/40): risk komitesi kararı, `PORTFOLIO_STRESS_CAP` ile birlikte kalibre.
7. **Yeniden giriş minimum bekleme/adım sayıları**: simülasyonla seçilmeli.
8. **ETF vekil kalitesi**, stres anında sapma: ayrı doğrulama.
9. **Kıyas kuralını geçememe** olasılığı: bu durumda yalnızca basit kural + overlay yeterli olabilir (karmaşıklık eleştirisi).
10. **Bu oturumda hiçbir veri çekilmedi / hesap yapılmadı / test koşulmadı.** Tüm tarihsel ifadeler yeniden doğrulanmalıdır.

---

## 14. NİHAİ TEKNİK ÖNERİ

1. **Mimari:** Üç radar → **aile-onaylı** Systemic Risk Engine (4 durum) → Portfolio Risk Overlay → mevcut ARFEZ karar akışına **kapı + üst sınır + rejim tabanı** olarak bağlanır. Toplamsal skor terimi olarak değil.
2. **Kill Switch'e dokunulmaz.** EWE yalnızca kısıtlar, arbitraj "en kısıtlayıcı" kuralıdır. EWE önleyici, Kill Switch gerçekleşmiş kayıp içindir.
3. **Sistemik risk kararının güvenilirliği** üç koşula bağlıdır: ≥2 bağımsız aile onayı, süreklilik, veri kalite/kesim politikası. Eksik veri riski yükseltmez ama düşürmeyi de engeller.
4. **Mevcut `PORTFOLIO_STRESS_CAP_PCT = 0.08`** fiilen kullanılarak overlay'in sayısal hedefi olur. Yeni keyfi bütçe icat edilmez.
5. **Yeniden giriş kademeli ve plumbing-önceliklidir**, yalnızca fiyat teyidine dayanmaz. Anti-stagnation zaman şartı içerir.
6. **Devreye alma:** SHADOW → ablation/backtest (önceden kayıtlı olay listesi, basit kıyas) → PAPER. Basit kıyası net maliyet sonrası geçmeyen bileşen kullanılmaz.
7. **MVP:** ≈12 ücretsiz/ucuz gösterge + overlay + merdiven. Pahalı veriler (CDS, bazis, terminal) önerilmez.

**Bu önerinin başarısız olabileceği koşullar:** dışsal ve çok hızlı şoklar (2020), tek faktörlü ama sert olaylar (2023 banka), V-şekilli toparlanmalar (2024, 2025), yapısal spread rejim değişimi, küçük/yoğun portföyde anlamsız faktör tahmini, ve en önemlisi çok az sayıda kriz epizodu nedeniyle istatistiksel kanıtın sınırlılığı. Sistem "krizi tahmin eder" diye sunulmamalı, **"erken evrede, kontrollü ve ölçülebilir biçimde maruziyeti düşüren bir risk yönetim katmanı"** olarak sunulmalıdır.
