# ARFEZ AI v7.0 — GLOBAL MARKET EARLY WARNING & SYSTEMIC RISK ÇÖZÜM ARAŞTIRMASI VE MİMARİ TASARIM RAPORU

**Belge Türü:** Bağımsız Mimari Araştırma, Risk Tasarımı ve Karar Sentezi (Kod veya Şartname Yaması Değildir)  
**İncelenen Kanonik Kaynak:** `ARFEZ_AI_v7.0.md` (`arfezai57-design/ARFEZ_AI_v6.2.1_FINAL`, `main`, Commit `732b64603dfc0c9bc7be065348fb2de1353b39d0`)  
**Epistemik Statü:** Mimari ve kavramsal tasarım; **tarihsel backtest henüz çalıştırılmamıştır (`BACKTEST_NOT_EXECUTED`)**. Sayısal eşikler ve ağırlıklar `Bölüm 81 / 81A` Walk-Forward doğrulaması ile kalibre edilene kadar *başlangıç tasarım hipotezi* olarak ele alınmalıdır.  

---

## 1. YÖNETİCİ ÖZETİ

`ARFEZ_AI_v7.0.md` içinde tekil hisse stop-loss (`Bölüm 79`), portföy Tarihsel VaR/ES (`Bölüm 76.4`), `S_Regime` (`Bölüm 78A.6`), `CRISIS_STRESS` eşikleri (`Bölüm 38.3`, `61.16`, `EK-F`) ve 5 durumlu portföy Kill Switch (`Bölüm 80`) tanımlıdır. Ancak bu yapı **reaktif ve hisse/equity-ağırlıklıdır**: çöküşü çoğunlukla portföy zaten `-%2` ila `-%15` zarar yazdıktan veya VIX `> 25–40` bandına sıçradıktan sonra yakalar.

Bu çalışmada önerilen çözüm, mevcut motorları kopyalamadan veya `Bölüm 80` Kill Switch sert kesicilerini gevşetmeden, ARFEZ AI v7.0'ın önüne **proaktif, çok-alanlı (multi-domain) bir Sistemik Erken Uyarı Katmanı** yerleştirir:

1. **Tek Gösterge Tuzağını Kırma:** Piyasa genişliği (breadth) veya VIX tek başına `%50–%70` sahte alarm üretir (ör. 2023 yapay zekâ dar rallisi). Bu nedenle sistem **Bağımsız Alan Doğrulama Kapısı (Domain-Corroboration Gate)** ile çalışır: makro/faiz, kredi/fonlama stresi ve piyasa iç yapısı alanlarından **en az 2 bağımsız alan** belirli bir süreklilik (`K-of-M` gün) veya yüksek hız (`velocity`) ile bozulmadan üst kademe defansif aksiyon açılmaz.
2. **Düzey + Hız (Level + Velocity) İkili Mekanizması:** 2008 ve 2022 gibi yavaş biriken krizler kredi spread'i ve finansal koşullardaki kümülatif düzey (`Z-skoru`) ile; 2020 COVID-19 veya 2023 SVB gibi ani şoklar ise günlük/haftalık değişim hızıyla (`Δ-şok`) yakalanır.
3. **Kademeli ve Maliyet-Farkındalıklı Tepki:** Erken uyarı doğrudan panik satışı (full liquidation) üretmez; **4 durumlu erken uyarı katmanı** (`NORMAL` → `EARLY_WARNING` → `RISK_ESCALATION` → `SYSTEMIC_CRISIS`) ile yeni alım freni, nakit tamponu artırımı, korele/yüksek-beta pozisyon kırpımı ve gerekirse `STABILIZATION_WATCH` / `RE_ENTRY_PHASED` geri dönüş mekanizması üzerinden çalışır.
4. **Düşük Maliyetli Gerçekçi Veri Mimarisi:** Faz-1'de pahalı kurumsal lisanslar (`Markit CDX`, `ICE MOVE`) **GEREKSİZ** olarak elenir; ücretsiz `FRED + ALFRED (PIT)` + `NY Fed (SOFR/TGCR)` + `OFR (FSI/STFM)` + `Cboe VIX3M CSV` ve ETF kredi-spread/volatilite vekilleri (`HYG/LQD/IEI/TLT/KRE/XLF/RSP/SPY`) ile sıfır veya çok düşük maliyetli üretim yolu kurulur. **Kritik uyarı:** FRED üzerindeki `ICE BofA` spread serileri (`BAMLH0A0HYM2` vb.) yalnızca **son 3 yıllık kayan pencereyle** sınırlıdır ve `NFCI` geriye dönük revize edilir; uzun dönemli backtest için `ALFRED` (vintage PIT) ve kalibre ETF kredi vekilleri zorunludur.

---

## 2. ARFEZ AI v7.0 MEVCUT DURUM VE EKSİKLİK ANALİZİ

### 2.1. Mevcut Sistemde Zaten Bulunan Bileşenler (Yeniden İcat Edilmemelidir)

| Mevcut Bileşen | Kanonik Referans | Mevcut İşlevi | Sınırı / Boşluğu |
|---|---|---|---|
| **Piyasa Rejim Taksonomisi & Öncelik** | `Bölüm 61.16`, `EK-F` (`L1986`, `L6704–6708`) | `RISK_ON`, `NEUTRAL`, `HIGH_VOLATILITY`, `TRANSITION`, `RISK_OFF`, `CRISIS_STRESS`; öncelik sırası tanımlı; ek bayraklar (`liquidity_stress`, `event_risk`, `volatility_spike`) ayrı tutulur | Sınıflandırma kuralı ağırlıklı olarak equity VIX (`25`/`40`) ve `38.3` olay tetikleyicilerine dayanır; erken uyarı öncü puanı yoktur |
| **Siyah Kuğu (Black Swan) Tetikleyicileri** | `Bölüm 38.3` (`L1054–1068`) | 6 eşit ağırlıklı kriterden `≥ 2` gerçekleşirse `CRISIS_STRESS` (VIX `>+30%` veya `>40`, SPX fut `<-3%`, kredi spread tek gün `>+25%`, DXY `±1.5%`, tahvil likidite haberi, portföy `>VaR99`) | **Reaktiftir** (kriz günü patlar); kriter #3 hangi spread olduğunu tanımlamaz; kriter #5 yapısal değil haber metnine bağlıdır; **kriter #6 `61.16` ile çelişir** (`61.16` portföy zararını rejim girdisinden yasaklar!) |
| **SAT Motoru Rejim Baskısı (`S_Regime`)** | `Bölüm 78A.6` (`L4624–4646`) | Rejimi `[10..100]` skora çevirir + VIX>25 (`+10`), SPX<50-SMA (`+5`), NH-NL<0 (`+5`), DXY >+2σ (`+10`) | Yalnızca mevcut açık pozisyonların `Exit_Risk_Score`'unun `%10`'unu (`W-2026-12-A` bazında `%16.1` normalize) oluşturur; proaktif makro/kredi/fonlama öncü katmanı yoktur |
| **Portföy Risk & VaR Motoru** | `Bölüm 76.4`, `79` (`L3666–3702`) | `SINGLE_TRADE_RISK_PCT=0.01`, `PORTFOLIO_STRESS_CAP=0.08`, 252G Tarihsel Simülasyon `VaR_95 (0.025)` / `VaR_99 (0.040)` + `ES`, `CORR_REDUCE > 0.75`, `CORR_MERGE > 0.90`, `MAX_SECTOR=0.25`, `MAX_FACTOR=0.30` | 252G eşit ağırlıklı tarihsel pencere rejim değişiminde yavaş kalır; faktör/korelasyon çöküşü (PCA/EWMA) ve sistemik erken uyarı çarpanı yoktur |
| **5 Durumlu Kill Switch** | `Bölüm 76.5`, `80` (`L3706–3725`, `L5268–5396`) | `NORMAL → RESTRICTED (-%2/-%8) → TRIGGERED (-%4/-%12) → LATCHED (-%6/-%15) → RECOVERING` (`24s + iş günü + 5 sakin gün` histerezis) ve `80.4` SAT rejim override'ı | Tasarım gereği **sermaye kaybı sonrası** devreye girer (`ex-post`); kriz başlamadan önce maruziyeti proaktif daraltmaz |
| **Veri PIT Şeması** | `Bölüm 76.9` (`L3798–3822`) | `asof_date`, `available_at <= decision_time`, `revision_no`, `source`, `quality_status` (`VALID/DELAYED/STALE/MISSING/CONFLICT/INVALID`) | Karışık zaman dilimli/gecikmeli makro seriler için `market_data_cutoff`, `session_state`, `data_freshness` ve `stale_data_flag` ayrımı eksiktir |
| **Feature Flag ve Güvenlik Kilitleri** | `Bölüm 76.11.0`, `EK-F` (`L3846–3860`) | `PHASE_1_CORE_ONLY=true`, `LIVE_EXECUTION_ALLOWED=false`, `AUTO_EXECUTE_DEFAULT=false`, `ENABLE_PYRAMIDING=false` | Korunması zorunlu güvenlik anayasasıdır; yeni katman bu bayraklara tam uymalıdır |

### 2.2. Sekiz Problem Alanına Göre Gerçek Mimari Eksiklikler ve Çelişkiler

1. **Global Piyasa ve Makro Erken Uyarı Eksikliği:** `Bölüm 48.4` ve `78.1` içinde `S_macro` (`%13` + Cross-Asset `%8`) yer alır ancak tekil hisse yön skoruna gömülüdür. Fed politika şoku, `10Y-2Y` dikleşme/tersleşme dinamiği, reel faiz sıçraması (`DFII10`), likidite çekilmesi ve jeopolitik arz şoku (petrol/navlun/tarife şoku) için bağımsız bir portföy-üstü makro stres skoru yoktur.
2. **Finansal Stres & Kredi Piyasası Körlüğü:** `Bölüm 38.3` sadece belirsiz bir `"tek günde > %25 kredi spread genişlemesi"` ifadesine sahiptir. High Yield OAS (`BAMLH0A0HYM2`), CCC-BB stres makası (`BAMLH0A3HYC`), IG OAS, banka stresi (`KRE/XLF`), repo/fonlama makası (`SOFR - IORB`, `TGCR`), `OFR FSI` ve `NFCI` sisteme hiç bağlanmamıştır.
3. **Piyasa Yapısı ve Kırılganlık Eksikliği:** `78A.6` yalnız `NH-NL < 0` için `+5` puan verir. `% > 50-SMA`, `% > 200-SMA`, eşit ağırlık vs piyasa değeri ağırlıklı ayrışma (`RSP/SPY`), volatilite vade yapısı (`VIX/VIX3M` backwardation sürekliliği) ve örtük korelasyon sıçraması (Kritzman **Absorption Ratio**) tanımlı değildir.
4. **Hisse-Bazlı vs Sistemik Ayrım Eksikliği:** Tüm hisseler aynı makro/likidite krizinde eşzamanlı korele olur; ancak `ARFEZ_Score` ve `Exit_Risk_Score` bunu üst katmanda toplayan bir **Çapraz-Alan Sistemik Risk Sentezi** olmadan yalnız bireysel hisse sinyalleri üretir.
5. **Kill Switch’in Yalnız Reaktif Olması & `38.3`–`61.16` İç Çelişkisi:** Kill Switch portföy `-2%/-8%` kaybettikten sonra tetiklenir. Öte yandan `38.3` kriter #6, `VaR 99` portföy kaybını `CRISIS_STRESS` rejimine sokarak `61.16` ilkesini (`portföy zararı piyasa rejimi girdisi olamaz`) doğrudan ihlal etmektedir.
6. **Portföy Düzeyinde Stres ve Ortak Faktör Kümelemesi:** `MAX_FACTOR_WEIGHT = 0.30` yazılı olsa da, kriz anında farklı GICS sektörlerindeki hisselerin bile aynı makro faktöre (ör. uzun durasyon/büyüme veya yapay zekâ beta faktörü) `%90` korele olduğu durumları ölçen **EWMA Stresli Kovaryans + PCA PC1 Baskınlık Oranı** mevcut değildir.
7. **Zaman Damgası ve Seans Tutarlılığı (`10.12` vs `11.12` Sorunu):** `Bölüm 76.9` `asof_date` ve `available_at` alanlarını tanımlar, fakat intraday ABD seansı ile günlük kapanmış EOD verisi veya +1 iş günü gecikmeli FRED verisi aynı anda değerlendirildiğinde hangi piyasa kapanışının (`market_data_cutoff`) referans alındığı, seansın durumu (`session_state`) ve bayat veri bayrağı (`stale_data_flag`) standartlaştırılmamıştır.
8. **Sahte Alarm / Whipsaw / Geri Giriş Çerçevesi Yokluğu:** `Bölüm 81A` tekil hisse TP/SL ablation protokolünü içerir, ancak makro erken uyarının oluşturabileceği gereksiz nakde geçiş maliyeti (missed upside + whipsaw) ve kriz sonrası piyasaya kontrollü dönüş (`re-entry`) kuralları tanımlı değildir.

### 2.3. Bölüm II'deki 10 Temel Sorunun Özeti ve Mimari Cevapları

1. **Hangi gerçek öncü göstergeler erken uyarı sağlar?** Tekil hisse göstergeleri değil; kredi spread'leri (`HY/CCC/IG OAS`), fonlama/likidite (`SOFR-IORB`, `TGCR`, `OFR FSI`, `NFCI`), getiri eğrisi hızı (`10Y-2Y` + `2Y` şok), volatilite vade yapısı (`VIX/VIX3M`), banka göreceli stresi (`KRE/XLF`) ve piyasa içi kümeleme (`Absorption Ratio` + `RSP/SPY` + `%>200-SMA`).
2. **Gecikmeli (lagging) vs öncü (leading) ayrımı:** Piyasa fiyatı (`SPX < 200-SMA`), işsizlik ve Kill Switch (`-%8 DD`) **gecikmeli/eşzamanlıdır**. Buna karşılık `CCC/HY OAS` genişleme ivmesi, `SOFR-IORB` repo sıkışması, `NFCI/OFR FSI` trendi ve `Absorption Ratio` artışı tarihsel olarak daha erken uyarı üretir.
3. **2008 / 2020 / 2022 / 2023 farkları:** Tek bir eşik tüm krizleri çözemez. 2008 (kredi/bankacılık yavaş çöküşü), 2020 (dışsal ani likidite şoku), 2022 (enflasyon/faiz/durasyon ayı piyasası) ve 2023 (bölgesel banka likidite stresi) farklı mekanizmalarla patlamıştır (ayrıntılı vaka analizi Bölüm 9'dadır).
4. **Tek alan vs Çok-alanlı (Cross-domain) yaklaşım:** Tek alanlı tetikleyici yüksek sahte alarm üretir (`2023` genişlik bozulması). Minimum **2 bağımsız alan** teyidi (düzey rejiminde `≥ 2/3` alan; tek başına yalnız aşırı ekstrem fonlama/kredi şoku istisnası) zorunludur.
5. **Reaktif Kill Switch vs Proaktif Erken Uyarı:** Kill Switch **sermaye sigortasıdır** (`hard floor`), erken uyarı ise **pozisyon ve beta frenidir** (`proactive throttle`). Birbirinin yerini almazlar; erken uyarı `EXPOSURE_CAP` düşürürken Kill Switch tam kilit eşiklerini korur.
6. **Sahte alarm maliyeti nasıl önlenir?** (i) Çok-alanlı doğrulama, (ii) `K-of-M` gün süreklilik histerezisi, (iii) tam çıkış yerine kademeli risk azaltma (`EARLY_WARNING` aşamasında satış değil alım durdurma/nakit artırma), (iv) veri kalitesi cezası.
7. **Sadece uyarı mı, portföy aksiyonu mu?** Kademelidir: `EARLY_WARNING` → yarı-aksiyon (yeni agresif alımı frenle, risk bütçesini daralt); `RISK_ESCALATION` → aktif beta/korelasyon kırpımı; `SYSTEMIC_CRISIS` → tam defansif koruma + nakit/T-Bill (`CASH_DEFAULT = T-BILL_4W`).
8. **Bütüncül skor vs Ayrı alan alarmları:** Yalnız bütüncül skor şeffaflığı öldürür (ortalamada ani tek-alan şoku ezilebilir); yalnız ayrı alarm kaotiktir. Çözüm: **Hibrit Model** (`Alan Skorları` + `Bileşik S_sys` + `Bağımsız Alan Sayacı` + `Ekstrem Şok Bypass Kapısı`).
9. **Bölgesel / Makro-jeopolitik şoklar nasıl entegre edilir?** Haber metni puanlamasıyla değil, piyasa fiyatlama kanallarından (`Brent/WTI 20G Z-skoru`, `DXY 20G şoku`, `Altın/Bakır` ve `Breakeven 5Y5Y / MOVE proxy`) ölçülür; böylece ölçülebilir ve backtest edilebilir kalır.
10. **Veri maliyeti, gecikmesi ve güvenilirliği nasıl yönetilir?** Ücretsiz resmi API'ler (`FRED`, `ALFRED`, `OFR`, `NY Fed`, `Cboe CSV`) + likit ETF vekilleri (`HYG/LQD/IEI/TLT/KRE/XLF/RSP/SPY`) esas alınır; her veriye `data_freshness` ve `stale_data_flag` bağlanır.

---

## 3. HEDEF MİMARİ GENEL BAKIŞ

Önerilen **Global Market Early Warning & Systemic Risk Katmanı**, `ARFEZ AI v7.0`'ın mevcut analiz ve karar döngüsünün (`Bölüm 77 Adım 4` ve `Bölüm 77A Adım 5` öncesi) **ön-bağlam (upstream risk overlay)** olarak konumlanır. Mevcut `market_regime` ve `Kill Switch` bileşenlerini silmez; aksine eksik olan makro/kredi/fonlama/piyasa-yapısı verilerini işleyerek **`systemic_risk_state`** ve **`early_warning_tier`** üretir.

```text
[Dış Veri Kaynakları: FRED / ALFRED / OFR / NY Fed / Cboe / Likit ETF & Endeksler]
                                      │
          ┌───────────────────────────┴───────────────────────────┐
          ▼                                                       ▼
 [Zaman Damgası & PIT Kapısı (Bölüm 76.9 Genişlemesi)]     [Veri Tazelik / Seans Bayrakları]
          │                                                       │
          └──────────────┬────────────────────────┬───────────────┘
                         ▼                        ▼
      ┌──────────────────────────┐  ┌──────────────────────────┐  ┌──────────────────────────┐
      │ KATMAN 1:                │  │ KATMAN 2:                │  │ KATMAN 3:                │
      │ Global Market Radar      │  │ Financial Stress Monitor │  │ Market Structure Radar   │
      │ (Makro, Faiz, FX, Emtia) │  │ (Kredi, Repo, Banka, Vol)│  │ (Breadth, VIX Term, AR)  │
      └────────────┬─────────────┘  └────────────┬─────────────┘  └────────────┬─────────────┘
                   │                             │                             │
                   └─────────────────────────────┼─────────────────────────────┘
                                                 ▼
                            ┌────────────────────────────────────────┐
                            │ KATMAN 4: Systemic Risk Engine (S_sys) │
                            │ - Düzey (Z) + Hız (Δ) Bileşimi         │
                            │ - Bağımsız Alan Teyit Kapısı (≥2 Alan) │
                            │ - K-of-M Süreklilik & Histerezis       │
                            └────────────────────┬───────────────────┘
                                                 │
                                                 ▼
                            ┌────────────────────────────────────────┐
                            │ KATMAN 5: Portfolio Risk Overlay       │
                            │ - Stresli EWMA Kovaryans (λ=0.94)      │
                            │ - Ortak Faktör (PC1) & Effective_N     │
                            │ - Sektör / Beta Kümeleme Çarpanı       │
                            └────────────────────┬───────────────────┘
                                                 │
          ┌──────────────────────────────────────┴──────────────────────────────────────┐
          ▼                                                                             ▼
┌──────────────────────────────────────┐                                ┌──────────────────────────────────────┐
│ KATMAN 6: ARFEZ Decision Layer       │ ◄── (Paralel Sert Sigorta) ──► │ MEVCUT BÖLÜM 80 KILL SWITCH          │
│ NORMAL → EARLY_WARNING →             │     Hiçbir zaman çakışmaz /    │ NORMAL → RESTRICTED → TRIGGERED →    │
│ RISK_ESCALATION → SYSTEMIC_CRISIS    │     gevşetmez (Max-Restrict)   │ LATCHED → RECOVERING                 │
│ (+ STABILIZATION_WATCH / RE_ENTRY)   │                                └──────────────────────────────────────┘
└──────────────────┬───────────────────┘
                   │
                   ├──► Bölüm 77 (AL Motoru): Alım kapısı, nakit tabanı, boyut tavanı
                   └──► Bölüm 77A (SAT Motoru): `S_Regime` teyidi & agresif `TRIM` çarpanı
```

### 3.1. Zaman Damgası, Seans Durumu ve Veri Tazelik Standardizasyonu (`10.12` vs `11.12` Çözümü)

Karışık veri gecikmeleri (`FRED` 1 iş günü gecikme, `NFCI`/`STLFSI4` haftalık Perşembe/Çarşamba yayını, intraday ABD hisse/ETF barları) nedeniyle aynı analizde farklı günlerin kapanışı birbirine karışabilmektedir. Bunu çözmek için `Bölüm 76.9` şemasına ek olarak her erken uyarı çıktısında aşağıdaki **7 zorunlu meta alan** standartlaştırılır:

| Alan Adı | Tanım ve İzinli Değerler | Amaç |
|---|---|---|
| `analysis_timestamp` | Analizin çalıştırıldığı kesin UTC zaman damgası (`ISO-8601`) | Denetim izi ve backtest `decision_time` eşlemesi |
| `market_data_cutoff` | Kullanılan en güncel piyasa fiyat barının kapanış/kesim zamanı (`YYYY-MM-DD HH:MM TZ`) | `"10.12 kapanışı mı, 11.12 seans içi mi?"` belirsizliğini tamamen ortadan kaldırır |
| `session_state` | `PRE_MARKET`, `INTRADAY`, `POST_CLOSE`, `EOD_SETTLED`, `CROSS_TIMEZONE_MIXED` | Gün içi gürültü ile kesinleşmiş kapanışı ayırır; Faz-1 ABD kapsamı dışında ileride Faz-2 BIST eklendiğinde saat farkını yönetir |
| `data_source` | Birincil + varsa fallback kaynak kimliği (örn. `FRED:BAMLH0A0HYM2`, `PROXY:HYG_IEF`, `NYFED:SOFR`) | Denetlenebilirlik ve vekil kullanımının görünürlüğü |
| `data_freshness` | `REALTIME (<5m)`, `INTRADAY_DELAYED (15m)`, `EOD_T0`, `LAG_T1 (1 iş günü)`, `WEEKLY_T_MINUS_N`, `QUARTERLY` | Karar katmanının hız duyarlılığı |
| `stale_data_flag` | `false` / `true` (beklenen SLA penceresini aşan alan varsa `true`, ör. günlük seri > 2 iş günü, haftalık seri > 10 gün gecikmişse) | Bayat veriyle yanlış alarm veya körlük üretilmesini önler |
| `data_quality_status` | `VALID`, `PARTIAL_PROXY`, `DEGRADED`, `STALE`, `CONFLICT`, `MISSING` (`Bölüm 76.9` uyumlu) | Eksik/bozuk veride zarif bozulma (`graceful degradation`) ve güven cezası uygular |

> **Önemli Backtest Kuralı (PIT & Vintage):** Chicago Fed `NFCI` dinamik faktör modeli nedeniyle geçmiş değerlerini her hafta geriye dönük revize eder. Bu yüzden backtest aşamasında `FRED` güncel serisi yerine **`ALFRED` (Archival FRED) `available_at <= decision_time` vintage verisi** kullanılması zorunludur; aksi halde `Bölüm 76.9` PIT ihlali nedeniyle backtest geçersiz sayılır.

---

## 4. 6 KATMANLI ÇÖZÜM TASARIMI

Tüm alt katmanlar iki temel matematiksel dönüşümle birleştirilir ki farklı birimler (bps, %, oran, puan) ölçek tutarsızlığı yaratmasın:
- **Düzey Skoru (`Z_level`):** `252` iş günü (veya uzun yapısal serilerde `756` iş günü / 3 yıl; haftalıklarda `156` hafta) kayan pencere üzerinde **dayanıklı medyan/MAD Z-skoru** (`robust_z = (x - median) / (1.4826 * MAD)`), aşırı uçlarda `[-4, +4]` aralığına winsorize edilir ve `[0, 100]` stres puanına eşlenir.
- **Hız Skoru (`Z_vel`):** Kısa pencereli (`5G` ve `20G`) değişim hızının (`Δx`) kendi geçmiş değişim dağılımına göre robust Z-skoru. Bu sayede **düzey henüz düşükken hızla patlayan şoklar** (Şubat–Mart 2020) da yakalanır.
- **Alan Stres Puanı:** `S_domain = max(S_level, 0.7 * S_level + 0.3 * S_vel, 0.85 * S_vel_shock)` — yani ne yavaş birikim ne de ani patlama ortalamada kaybolur.

### Katman 1: Global Market Radar (Makroekonomik, Faiz, Likidite & Dış Şok Alanı — `D_Macro`)

- **Amaç:** Tekil hisse veya sektör haberlerinden önce varlık sınıflarını topluca vuran faiz, büyüme, dolar sıkılaşması ve arz/jeopolitik şok rejimlerini izlemek.
- **Göstergeler ve Mekanizma:**
  1. **Getiri Eğrisi & Faiz Şoku:** `T10Y2Y` (10Y-2Y makası) + `DGS10` / `DGS2` 20G bps değişim hızı + `DFII10` (10Y TIPS reel faiz). *Önemli incelik:* Tarihsel olarak derin inversiyon (`T10Y2Y < 0`) erken uyarı zemini kurar, **ancak asıl resesyon/çöküş tetiklenmesi çoğu zaman Fed acil indirimi veya büyüme korkusuyla eğrinin hızla yeniden dikleşmesi (bull/bear un-inversion)** anında gelir. Dolayısıyla yalnızca `T10Y2Y < 0` değil, `inversiyon sonrası hızlı dikleşme` durumu özel bayrak (`UNINVERSION_FLAG`) olarak izlenir.
  2. **Küresel Dolar & Likidite Sıkışması:** `DXY` (`UUP` ETF vekili) 20G getiri Z-skoru + Fed Bilanço/Net Likidite değişimi (`WALCL - WTREGEN - RRPONTSYD`, haftalık bağlam). `Bölüm 78A.6`'daki `DXY > +2σ` kuralını tekil SAT modifikatöründen çıkarıp üst makro radara bağlar.
  3. **Enflasyon & Stagflasyon / Emtia Arz Şoku (Jeopolitik Kanal):** `5Y Breakeven (T5YIE)` sıçraması + `WTI/Brent` 20G pozitif şok (`USO`/`BNO` vekili) + `Bakır/Altın (CPER/GLD)` oranı düşüşü. Jeopolitik krizler metin analizinden önce enerji + dolar + güvenli liman fiyatlamasından yakalanır.
  4. **Kredi/Bankacılık Büyüme Bağlamı (Yavaş Zemin):** `DRTSCILM` (SLOOS kredi standartları sıkılaşma oranı — çeyreklik). Günlük tetikleyici değildir; yalnızca makro zeminin kırılganlık çarpanı (`fragility multiplier`) olarak kullanılır.
- **Çıktı:** `S_macro_ews ∈ [0, 100]`, `macro_regime_flags[]` (`RATE_SHOCK`, `DOLLAR_SQUEEZE`, `SUPPLY_INFLATION_SHOCK`, `UNINVERSION_RECESSION_WATCH`).

### Katman 2: Financial Stress Monitor (Kredi, Fonlama & Bankacılık Alanı — `D_CreditFunding`)

- **Amaç:** Büyük piyasa çöküşlerinin gerçek mekanizması olan **borç çevirme maliyetindeki sıçramayı ve repo/bankacılık fonlama tıkanmasını** hisse senedi endekslerinden önce yakalamak.
- **Göstergeler ve Mekanizma:**
  1. **Yüksek Getirili & Çöp Tahvil Spread'i (`HY OAS` & `CCC-BB` Makası):** `BAMLH0A0HYM2` ve `BAMLH0A3HYC` (son 3 yıl FRED; tarih öncesi veya yedek için `HYG/IEF` ve `JNK/IEF` getiri/fiyat oranı tersi). `CCC` segmenti, `BB` veya `IG`'den önce bozulduğu için en erken kurumsal stres öncüsüdür.
  2. **Yatırım Yapılabilir Tahvil Makası (`IG OAS`):** `BAMLC0A0CM` (veya `LQD/IEF` vekili). IG makasının HY ile birlikte hızla açılması sistemik bulaşma işaretidir.
  3. **Kısa Vadeli Para Piyasası & Repo Fonlama Stresi:** `SOFR - IORB` (banka rezerv sıkışması makası), `TGCR` oynaklığı, `EFFR - IORB` ve `OFR Short-Term Funding Monitor` / `CP-OIS` vekili (`3M CP - 3M T-Bill`). Eylül 2019 repo krizi, Mart 2020 "dash-for-cash" ve Mart 2023 SVB stresi bu kanallarda anında görülür.
  4. **Bileşik Finansal Stres Endeksleri:** `OFR FSI` (günlük, çok bölgeli/çok varlıklı), `STLFSI4` (haftalık), `NFCI` (haftalık — ALFRED PIT).
  5. **Bankacılık & Tahvil Volatilitesi:** `KRE / XLF` ve `KRE / SPY` göreceli 20G düşüş hızı (2023 bölgesel banka krizi gibi spesifik bankacılık streslerini yakalar) + Tahvil oynaklığı (`TLT` 20G gerçekleşen volatilite / `MOVE` vekili).
- **Çıktı:** `S_credit_funding ∈ [0, 100]`, `funding_acute_shock_flag` (`SOFR-IORB` veya `HY OAS` 5G hız şoku).
- **Mevcut `38.3` Hatasının Çözümü:** `38.3`teki muğlak `"kredi spread'i tek günde > %25"` maddesinin yerini ölçeklenebilir bps düzey + hız modeli alır.

### Katman 3: Market Structure Radar (Piyasa İç Yapısı, Volatilite Vade Yapısı & Kümeleme — `D_Structure`)

- **Amaç:** Endeks fiyatı (`SPY/QQQ`) henüz zirve yakınındayken veya düzeltme başında piyasanın içinin boşalıp boşalmadığını, tüm hisselerin tek bir faktöre kilitlenip kilitlenmediğini (`tight coupling`) ve opsiyon piyasasının yakın vade paniğe geçip geçmediğini ölçmek.
- **Göstergeler ve Mekanizma:**
  1. **Volatilite Vade Yapısı (`VIX / VIX3M`):** `Ratio = VIX / VIX3M`. Normal contango (`< 0.90–0.95`) güvenli; `> 1.00` (backwardation) yakın vadeli korkunun 3 aylık beklentiyi aştığını gösterir. **Kritik filtre:** Tarihsel olarak `VIX > VIX3M` günlerin `~%7–%15`'inde görülür ve 1–3 günlük kısa sıçramalar çoğu zaman *dipte alım* fırsatıdır. Bu yüzden yalnız **çok-günlük kalıcılık** (`ör. son 5 günün en az 3'ünde > 1.02` veya `> 1.10` + kredi teyidi) alarm puanı üretir.
  2. **Kritzman Absorption Ratio (`AR` & `ΔAR`):** S&P 500 sektör ETF'lerinin (`XLK, XLF, XLE, XLV, XLI, XLY, XLP, XLU, XLB, XLRE, XLC` — 11 likit ETF) 252G (veya 126G EWMA) kovaryans matrisinde ilk `N=2` veya `3` özvektörün açıkladığı toplam varyans oranı. `AR` tek başına yavaş yükselir; **asıl tehlike `ΔAR` (15G ortalama AR ile 252G ortalama AR farkının Z-skoru > +1.5σ)** oluştuğunda piyasa çeşitlendirme özelliğini kaybetmiş demektir.
  3. **Piyasa Genişliği & Konsantrasyon (`RSP/SPY`, `%>50-SMA`, `%>200-SMA`, `NH-NL`):** Eşit ağırlık / piyasa ağırlık oranı (`RSP/SPY`) ve S&P 500 hisse katılım oranı. **Zorunlu Tasarım Kuralı:** Breadth bozulması tek başına **asla satış veya kriz tetikleyemez** (`2023` AI dar rallisi tuzağını önlemek için); yalnızca kredi/volatilite bozulduğunda çarpan (`multiplier`) olarak çalışır.
- **Çıktı:** `S_structure ∈ [0, 100]`, `structure_flags[]` (`VIX_TERM_INVERSION`, `ABSORPTION_SPIKE`, `BREADTH_CAP_DIVERGENCE`).

### Katman 4: Systemic Risk Engine (`S_sys` ve Bağımsız Alan Doğrulama Kapısı)

- **Amaç:** Katman 1, 2 ve 3 sinyallerini kör bir doğrusal ortalamaya kurban etmeden, sahte alarmları süzen deterministik bir sistemik risk motorunda sentezlemek.
- **Bileşik Sistemik Risk Skoru (`S_sys ∈ [0, 100]`):**
  - Başlangıç tasarım ağırlıkları (Phase-1 varsayımı — `81A` genişletilmiş walk-forward ile optimize edilecektir):
    `S_sys_raw = 0.40 * S_credit_funding + 0.35 * S_structure + 0.25 * S_macro_ews`
  - **Neden kredi/fonlama en ağır (`%40`)?** Çünkü tarih boyunca gerçek derin ayı piyasaları ve sistemik krizler (`2008, 2020, 2023`) kredi/fonlama stresi olmadan kalıcı olmamış; buna karşılık salt teknik/genişlik bozulmaları (`2015–16, 2023 dar ralli`) kredi teyidi olmadan geri dönmüştür.
- **Bağımsız Alan Doğrulama Kapısı (Domain-Corroboration Gate):**
  - Bir alan `S_domain >= 60` (veya `S_domain >= 75` yüksek stres) ise "aktif stresli alan" sayılır (`N_stressed_domains ∈ {0, 1, 2, 3}`).
  - **Kural 1 (Normal/Yavaş Birikim Yolu):** `N_stressed_domains >= 2` olmadan `RISK_ESCALATION` veya `SYSTEMIC_CRISIS` ilan edilemez. Tek alanlı bozulma en fazla `EARLY_WARNING` (veya `WATCH`) üretebilir.
  - **Kural 2 (Akut Şok Bypass İstisnası):** Şiddetli bir dışsal şokta (ör. Mart 2020 veya Eylül 2019 repo şoku) birden fazla alanın tam olgunlaşmasını beklemek 3–5 gün kaybettirebilir. Bu nedenle, `S_credit_funding` **veya** `S_structure` içinde tek bir günde `Z_vel >= 3.5` (ör. `VIX/VIX3M > 1.15` + `HYG/IEF` veya `SOFR-IORB` aşırı şoku) gözlenirse ve bu durum `stale_data_flag == false` ile doğrulanmışsa, **1 alan + ekstrem hız kapısı** geçici olarak `RISK_ESCALATION`'a izin verir; ancak 3 iş günü içinde ikinci alan teyit etmezse aşağı iner.
- **Veri Kalitesi Cezası (`Quality Gate`):**
  - `stale_data_flag == true` olan bir alt alanın ağırlığı artırılmaz; tam tersine o alan skoru sıfırdan sistemik kriz üretemez (`SINGLE_STALE_FEED_NO_CRISIS`), skor `DEGRADED_CONFIDENCE` ile işaretlenir.

### Katman 5: Portfolio Risk Overlay (Portföy Risk Katmanı)

- **Amaç:** Makro/sistemik risk yükseldiğinde kağıt üzerinde "çeşitlendirilmiş" görünen portföyün kriz anında tek bir dev pozisyona dönüşmesini engellemek.
- **Bileşenler:**
  1. **Stresli EWMA Kovaryans (`λ = 0.94`) & Korelasyon İnfılakı Kontrolü:** `Bölüm 76.4`teki 252G eşit ağırlıklı Tarihsel VaR **korunur** (yerine geçmez); buna paralel olarak portföy yöneticisine günlük **EWMA Stresli Volatilite & Korelasyon Oranı (`Avg_Corr_EWMA / Avg_Corr_252D`)** hesaplanır. Bu oran hızla yükselirse portföy çeşitlendirmesinin eridiği raporlanır.
  2. **Ortak Faktör Bağımlılığı (`PC1 Variance Share` & `Effective_N`):** Mevcut portföydeki hisselerin getiri matrisinden `Effective_N = 1 / Σ w_i^2` (ağırlık çeşitliliği) ve getirilerin 1. temel bileşenine (`PC1` — genelde piyasa/büyüme betası) olan ortalama duyarlılığı hesaplanır. Örneğin 10 farklı teknoloji/sanayi hissesinin portföy varyansının `> %75`'i tek bir faktörden geliyorsa `FACTOR_CROWDING_HIGH` bayrağı kalkar.
  3. **Dinamik Portföy Risk Bütçesi Çarpanı (`M_ews ∈ [0.25, 1.00]`):** `Bölüm 79B.3` **"Çift Cezalandırma Yasağı"**na tam saygı gösterilerek; `M_ews` tekil hissenin `Stop_buffer`'ını bozmaz, yalnızca **portföy düzeyindeki toplam yeni risk bütçesi ve maksimum brüt hisse tavanını (`MAX_GROSS_EQUITY_CAP`)** daraltır.

### Katman 6: ARFEZ Decision Layer (4 Durumlu Erken Uyarı & İyileşme Makinesi)

Katman 6, `NORMAL`, `EARLY_WARNING`, `RISK_ESCALATION`, `SYSTEMIC_CRISIS` seviyelerini yönetir ve panik-satış / geç-dönüş sorununu çözmek için **asimetrik histerezis + kademeli geri giriş** kullanır.

---

## 5. ERKEN UYARI KARAR MEKANİZMASI VE REJİM GEÇİŞLERİ

### 5.1. Dört Durumlu Erken Uyarı Durum Makinesi

| Durum | Giriş Koşulu *(Kalibrasyon Hipotezi)* | Süreklilik Filtresi | Çıkış / İyileşme Koşulu (Histerezis) |
|---|---|---|---|
| **`NORMAL`** | `S_sys < 40` VE `N_stressed < 2` | Varsayılan durum | `EARLY_WARNING` eşiği aşılınca çıkar |
| **`EARLY_WARNING`** | `(S_sys ∈ [40, 58))` VEYA `(N_stressed == 1 AND max_domain >= 65)` | **3 iş gününden 2'si** (`2-of-3`) | `S_sys < 33` (en az **5 ardışık iş günü**) → `NORMAL` |
| **`RISK_ESCALATION`** | `(S_sys ∈ [58, 75))` VE `N_stressed >= 2` *(veya Akut Hız Bypass: 1 alan `Z_vel >= 3.5`)* | **3 iş gününden 2'si** (`2-of-3`; Bypass'ta `1 gün`) | Doğrudan `NORMAL`'e atlamaz! `S_sys < 50` + `N_stressed <= 1` (5 iş günü) → `STABILIZATION_WATCH` |
| **`SYSTEMIC_CRISIS`** | `(S_sys >= 75 AND N_stressed >= 2)` VEYA `(N_stressed == 3 AND S_sys >= 68)` VEYA `(Bölüm 38.3 VIX/SPX ikili krizi)` | **Anlık (1 gün)** — yüksek hızda gecikme yok | `S_sys < 65` ve `VIX/VIX3M < 1.05` (5 iş günü) → `STABILIZATION_WATCH` |

### 5.2. Kriz Sonrası Toparlanma ve Kontrollü Geri Giriş (`Recovery & Re-Entry State Machine`)

Mevcut sistemlerde en büyük kayıp erken uyarı vermemekten değil, **erken uyarı ile nakde geçtikten sonra V-tipi dipte (`2020 Nisan` veya `2023 Mart` sonu) piyasaya dönememekten** kaynaklanır. Bu tasarım şu iki ara dönüş durumunu zorunlu kılar:

1. **`STABILIZATION_WATCH` (İstikrar Gözlemi):**
   - **Giriş:** `RISK_ESCALATION` veya `SYSTEMIC_CRISIS` altından düşüşte (`S_sys < 50/65`, kredi spread'i son 5 günde yeni zirve yapmıyor, `VIX/VIX3M` kontangoya dönüyor veya tepe noktasından `%15+` gerilemiş).
   - **Aksiyon:** Ek satış / trim **durdurulur**; nakit tavanı sabitlenir; yalnız `High Quality / Low Beta` veya Pullback adayları küçük pilot boyutla (`%25` risk bütçesi) izlenir.
2. **`RE_ENTRY_PHASED` (Kademeli Geri Giriş):**
   - **Giriş:** `STABILIZATION_WATCH` içinde en az **5–10 sakin iş günü** boyunca `S_credit_funding` düşüş trendinde (`5G SMA < 20G SMA`), `SPX > 21-EMA` veya `Piyasa Genişliği > %40` toparlanma teyidi vermişse (`Fiyat + Kredi` ikili teyidi).
   - **Aksiyon:** Brüt hisse tavanı kademeli açılır: **Faz-1 (%50 tavan, 5 gün)** → **Faz-2 (%75 tavan, 5 gün)** → **`NORMAL` (%100 tavan)**. Herhangi bir aşamada `S_sys >= 55` olursa doğrudan `RISK_ESCALATION`'a geri döner.
   - *Not:* `Bölüm 80` Kill Switch `RECOVERING` durumundaysa her zaman Kill Switch önceliklidir; geri giriş Kill Switch `NORMAL` olana kadar açılamaz.

---

## 6. PORTFÖY KORUMA VE RİSK AZALTMA KURALLARI

Erken uyarı sisteminin en kritik ilkesi **panikle toptan likidasyon yapmamak**, bunun yerine maliyet, vergi/slippage ve whipsaw riskini dengeleyen kademeli bir aksiyon merdiveni kullanmaktır:

| Katman-6 Durumu | Maks. Brüt Hisse Tavanı *(Nakit Tabanı = `T-BILL_4W`)* | Yeni `AL` (Bölüm 77) Davranışı | Mevcut Pozisyonlar (Bölüm 77A SAT Motoru) | Portföy Konsantrasyon / Faktör Kuralı |
|---|---|---|---|---|
| **`NORMAL`** | `%100` (mevcut `MAX_ACTIVE_POSITIONS=12` geçerli) | Normal akış | Normal `Exit_Risk_Score` & Profit Floor | `MAX_SECTOR=0.25`, `MAX_FACTOR=0.30` |
| **`EARLY_WARNING`** | `%75–%85` (min `%15–%25` Nakit/T-Bill tamponu) | `SINGLE_TRADE_RISK_PCT` yarıya (`0.005` tavanı) iner; yüksek beta (`>1.3`) veya `CORR > 0.65` yeni alımlar `WAIT("EWS_EARLY_CAP")` | Zorunlu satış **YOK**; yalnızca yeni kâr amaçlı ekleme/ekspozisyon yok; sıkı `WATCH` | Portföydeki toplam yüksek-beta ağırlığı `≤ %35` ile sınırlanır |
| **`RISK_ESCALATION`** | `%45–%55` (min `%45–%55` Nakit/T-Bill) | Tüm yeni agresif `AL` durur → `WAIT("EWS_RISK_ESCALATION")`; istisna yoksa yalnız savunmacı/hedge adayı | En yüksek faktör betalı / `Exit_Risk_Score >= 55` veya kârsız/zayıf momentum pozisyonlardan hedef tavanına inene kadar **kademeli `TRIM_25` / `TRIM_50`**; çekirdek sağlam pozisyonlarda tam çıkış zorlanmaz | `MAX_FACTOR_WEIGHT` fiilen `%30`'dan **`%18`**e çekilir; korelasyon birleşme eşiği `0.90 → 0.75` sıkılaşır |
| **`SYSTEMIC_CRISIS`** | `%0–%20` (min `%80–%100` `T-BILL_4W` nakit) | **Tam `AL` kilidi** → `WAIT("EWS_SYSTEMIC_CRISIS")` | Tüm açık pozisyonlara `CRISIS_STRESS` parametre seti (`Bölüm 76.11.1`) + gerekirse **Beta/Endeks Hedge Overlay** (`OPSİYONEL`) veya `TRIM_75 / EXIT` öncelik sırası uygulanır | Likidite koruması: `Bölüm 38.2` parçalı çıkış (ADV kırılımına göre) veya piyasa-yapıcı limit emir önerisi |

**Çift Cezalandırma Yasağı (`Bölüm 79B.3` & `83.15`) Uyumu:** Katman 6 portföy düzeyindeki risk bütçesini ve pozisyon tavanını daralttığında, tekil hisselerin `Stop_buffer`'ı ayrıca yapay olarak daraltılmaz (tam tersine `CRISIS_STRESS` rejiminde `M=4.0, α=0.50` whipsaw önleyici tampon korunur).

---

## 7. KILL SWITCH VE MEVCUT RİSK KURALLARIYLA UYUM

### 7.1. İki Mekanizma Arasındaki Net Sınır ve Sorumluluk Tablosu

| Özellik | Global Market Early Warning Engine *(Yeni Öneri)* | Kill Switch (`Bölüm 80`) *(Mevcut Kanonik)* |
|---|---|---|
| **Zamanlama Karakteri** | **Proaktif / İleriye Dönük** (`Ex-ante` makro, kredi, fonlama, piyasa yapısı) | **Reaktif / Kayıp Sonrası Sigorta** (`Ex-post` portföy gerçekleşen günlük/zirve zararı) |
| **Girdi Verisi** | Yalnız dış piyasa/makro verileri (kesinlikle portföy PnL veya drawdown içermez!) | Yalnız portföy günlük equity kaybı (`-2%/-4%/-6%`) ve running-peak drawdown (`-8%/-12%/-15%`) |
| **Ana Görevi** | Kriz oluşurken riski kademeli azaltarak Kill Switch'in sert `L2/L3` duvarına çarpmasını önlemek | Erken uyarı başarısız olursa (ani boşluk/şok) sermayeyi mutlak surette korumak |
| **Mevcut Kurallara Etkisi** | Yeni alımı erken daraltabilir; nakit tabanını artırabilir | **DEĞİŞTİRİLMEZ** — `Bölüm 76.5` ve `Bölüm 80` eşik ve kilitleri aynen ve tek kanonik otorite olarak kalır |

### 7.2. Çatışmasızlık ve Tek Yönlü Öncelik Kuralı (`Max-Restrict Principle`)

1. **Kesin Kural (`61.16` Onarımı):** Erken Uyarı motoru ve piyasa rejimi **asla** portföy drawdown'unu girdi olarak alamaz. Bu bağlamda mevcut `Bölüm 38.3` Kriter #6'nın (`Portföy günlük kaybı > VaR 99`) ilerideki patch'te `Bölüm 38.3`'ten çıkarılıp yalnız `Bölüm 76.4 / 80` kapsamına bırakılması **ZORUNLU** temizliktir.
2. **Sıkılaştıran Kazanır (`Max-Restrict`):**
   - Kill Switch `TRIGGERED` veya `LATCHED` ise, Erken Uyarı `NORMAL` bile olsa sistem **Kill Switch kilidini** uygular (erken uyarı hiçbir zaman Kill Switch kısıtını gevşetemez!).
   - Erken Uyarı `SYSTEMIC_CRISIS` veya `RISK_ESCALATION` üretmişken Kill Switch henüz `NORMAL` ise (portföy henüz `-2%` zarar yazmadan önce), Erken Uyarı'nın nakit tabanı ve alım kilidi çalışır.
3. **`S_Regime` (`Bölüm 78A.6`) ile Çifte Sayım Önleme:** `S_Regime` (`Exit_Risk_Score` içinde `%10` ağırlık), ileride ayrı bir `S_Systemic` skoru olarak çiftlenmez; bunun yerine Early Warning katmanının ürettiği rejim çıktısı `Bölüm 78A.6` tablosuna temiz biçimde bağlanır (yani tekil SAT motoru aynı VIX/DXY verisini iki kez cezalandırmaz).
4. **VaR (`Bölüm 76.4`) İlişkisi:** `252G Tarihsel Simülasyon VaR_95 (0.025) / VaR_99 (0.040)` sert kapı olarak dokunulmaz kalır; Katman 5 `EWMA / PC1` göstergeleri ek portföy-üstü koruma ve erken sıkılaştırma sinyali sağlar.

---

## 8. VERİ KAYNAKLARI, MALİYET, GECİKME VE KALİTE ANALİZİ

| Veri / Gösterge | Sağlayıcı | Ücretsiz / Ücretli | Güncelleme Sıklığı & Gecikme | Tarihsel Derinlik & Kritik Lisans Sınırı | Kalite / Revizyon Riski | Entegrasyon Zorluğu | Düşük Maliyetli / Ücretsiz Alternatif |
|---|---|---|---|---|---|---|---|
| **HY / CCC / IG OAS** (`BAMLH0A0HYM2`, `BAMLH0A3HYC`, `BAMLC0A0CM`) | FRED API (ICE Data lisanslı) | **Ücretsiz API** *(120 req/dk)*; tam arşiv ücretli | Günlük; **T+1 iş günü EOD gecikme** (gün içi yok) | **KRİTİK SINIR:** ICE telifi nedeniyle FRED yalnızca **son 3 yıllık kayan pencereyi** tutar! | Düşük revizyon; ama 2008/2020 backtesti için doğrudan FRED yetersiz | Kolay (REST JSON/CSV) | **Ücretsiz Backtest & Gün İçi Vekil:** `HYG/IEF`, `JNK/IEF`, `LQD/IEF` fiyat/getiri oranı + kalibre sentetik OAS |
| **OFR Financial Stress Index (`OFR FSI`)** | US Treasury OFR (`financialresearch.gov`) | **%100 Ücretsiz** | Günlük; T+1 iş günü | **2000-01-03 → günümüz** (tam kriz geçmişi mevcut) | Yüksek kalite, düşük revizyon | Kolay (doğrudan CSV/JSON) | Gerek yok (zaten ücretsiz ve tam tarihli) |
| **Chicago Fed `NFCI` & `ANFCI`** | FRED / ALFRED | **%100 Ücretsiz** | Haftalık (Çarşamba 08:30 ET, önceki Cuma verisi) | **1971 → günümüz** | **YÜKSEK REVİZYON RİSKİ:** Dinamik faktör modeli tüm geçmişi revize eder! | Orta (`ALFRED` vintage PIT zorunlu) | `OFR FSI` (günlük ve revizyonu çok daha az) |
| **St. Louis Fed `STLFSI4`** | FRED | **%100 Ücretsiz** | Haftalık (Perşembe, önceki Cuma) | **1993-12 → günümüz** | Düşük-orta revizyon | Kolay | `OFR FSI` ile birlikte doğrulanır |
| **Repo & Fonlama (`SOFR`, `IORB`, `TGCR`, `EFFR`)** | NY Fed Markets API / FRED / OFR STFM | **%100 Ücretsiz** | Günlük; **T+1 sabah (~08:00 ET)** | `SOFR/TGCR`: **2018-04 → günümüz**; `EFFR`: on yıllar | Çok yüksek (resmi gerçekleşmiş işlemler) | Kolay (NY Fed REST API) | 2018 öncesi backtest için `TEDRATE` (`3M LIBOR - 3M T-Bill` arşivi) / `CPFF` vekili |
| **Getiri Eğrisi (`T10Y2Y`, `DGS10`, `DGS2`, `DFII10`)** | FRED / US Treasury | **%100 Ücretsiz** | Günlük; T+1 (Treasury XML aynı akşam) | **1976 → günümüz** (`DFII10`: 2003+) | Sıfır revizyon (kesin EOD) | Kolay | `SHY / IEF / TLT` gün içi fiyat eğrisi |
| **SLOOS Banka Kredi Sıkılaşması (`DRTSCILM`)** | FRED | **%100 Ücretsiz** | **Çeyreklik** (~45 gün yayın gecikmesi) | **1990 → günümüz** | Düşük (anket verisi) | Kolay | Hızlı stres için `KRE / XLF` günlük oranı |
| **`VIX` & `VIX3M` Term Yapısı** | Cboe Global Indices CSV / FRED (`VIXCLS`, `VXVCLS`) | **Ücretsiz Günlük**; Gün içi: Ücretli (~$29–$200/ay Polygon/Databento) | Günlük EOD ücretsiz (`VIX3M_History.csv`); Gün içi 1dk–15dk ücretli | `VIX3M`: **2007-12-04 → günümüz** (tam 2008/2020/2022/2023 kapsar) | Çok yüksek | Çok kolay (doğrudan Cboe CDN CSV) | Gün içi için mevcut Faz-1 broker/piyasa veri akışı `VXX / VIXY` + `VIXM` ETF oran vekili |
| **Bankacılık & Piyasa Yapısı ETF'leri (`KRE, XLF, RSP, SPY, XLK..XLC, HYG, LQD, TLT, USO`)** | Mevcut ARFEZ hisse veri sağlayıcısı (Polygon / Tiingo / Alpaca / Yahoo-yedek) | Faz-1 hisse akışına **dahil** (ek maliyet ~$0) | Gün içi / 15dk gecikmeli / EOD | **2006–2007+ → günümüz** (`RSP`: 2003, `HYG/KRE`: 2006–2007) | Bölünme/temettü düzeltmeli (Total Return uyumu kritik) | Çok kolay | Zaten sistemin temel OHLCV boru hattında mevcut |
| **ICE BofA `MOVE` Endeksi (Tahvil Vol)** | ICE Data Indices | **Ücretli** *(FRED'de YOK; kurumsal/terminal lisansı)* | Günlük / Gün içi | Lisansa bağlı | Yüksek | Zor (ticari sözleşme) | **ÖNERİLEN ÜCRETSİZ VEKİL:** `TLT` 20G Parkinson/EWMA gerçekleşen volatilitesi veya `^MOVE` olmayan ortamda `MOVE_PROXY = σ_20d(DGS10 Δbps)` |
| **Markit `CDX NA IG / HY`** | S&P Global Market Intelligence | **Pahalı Kurumsal Lisans** *(binlerce $/yıl)* | Gün içi / EOD | Lisansa bağlı | Yüksek | Yüksek (ticari API) | **Faz-1'de GEREKSİZ:** `HYG/IEF` + `OFR FSI` + `BAMLH0A0HYM2` %90+ bilgi örtüşmesi sağlar |

**Maliyet & Altyapı Özeti:** Faz-1 için dış veri maliyeti **sıfır veya marjinal (`$0–$50/ay`)** tutulabilir. En kritik mühendislik tuzağı ücretsiz `FRED`'de `ICE BofA OAS`'in **3 yıllık pencere sınırı** ve `NFCI`'nin **geriye dönük revizyonudur**. Bu ikisi `ALFRED` + `ETF vekil kalibrasyonu` olmadan backtest yapılırsa stratejiyi tamamen yanıltır.

---

## 9. TARİHSEL OLAY İNCELEMESİ VE DOĞRULAMA TASARIMI

> **EPİSTEMİK BEYAN (`BACKTEST_NOT_EXECUTED`):** ARFEZ AI v7.0'ın gerçek Python motoru henüz depoda kodlanıp çalıştırılmadığı (`Bölüm 81A` / `V8-17 = RUNTIME_UNVERIFIED`) için, aşağıdaki tablo önerilen 6 katmanlı mimari üzerinde **çalıştırılmış bir simülasyon sonucu değildir**. Bunun yerine, seçilen veri ailelerinin **akademik ve ampirik literatürde belgelenmiş tarihsel davranışına** dayalı mimari uygunluk analizidir.

### 9.1. Dört Büyük Kriz + Eylül 2019 Repo Olayı Vaka İncelemesi

| Tarihsel Olay | Kriz Dinamiği & Hızı | Öncü Alanlarda Belgelenmiş Davranış *(Ampirik Gerçek)* | Önerilen Sistem Nasıl Davranmalıydı? |
|---|---|---|---|
| **1. 2008 Küresel Finans Krizi (GFC)** | Yavaş birikim (2007 yazı subprime) → Eylül 2008 Lehman patlaması; uzun süreli derin çöküş | `HY/CCC OAS`, `NFCI`, `OFR FSI` ve `XLF/SPY` bozulması **3–6 ay önceden** (2007 sonu – 2008 ilkbaharı) yükseldi; `Absorption Ratio` Lehman öncesi belirgin sıçrama gösterdi | `D_CreditFunding` + `D_Macro` teyidiyle `2008 başı/ortası` arasında `EARLY_WARNING → RISK_ESCALATION` açılmalı; Lehman haftasında `SYSTEMIC_CRISIS` ile nakit `T-BILL_4W`'ye geçip Kill Switch L3 hasarını sınırlamalıydı *(Olay 2007-2008 olduğu için `VIX3M` 2007-12 sonrası tam, `SOFR` öncesi `TED` vekili gerektirir)* |
| **2. 2020 COVID-19 Çöküşü** | Çok hızlı dışsal şok (~23 işlem gününde `-34%` SPX çöküşü + Mart ortası tahvil/repo likidite krizi) | Ocak–19 Şubat 2020 arası kredi/makro sinyali **yaklaşık sıfır ön uyarı** verdi; ancak 24 Şubat–12 Mart arasında `VIX/VIX3M` hızlı backwardation, `HY OAS` (`<400 bps → >1000 bps` hız şoku) ve `TLT` ters Korelasyon/Dash-for-Cash şoku patladı | Yavaş düzey filtresi burada **geç kalırdı**. Önerilen **`Akut Hız Bypass Kapısı (Z_vel >= 3.5)`** + `VIX/VIX3M` hızla `RISK_ESCALATION → SYSTEMIC_CRISIS` tetiklemeli; Nisan–Mayıs 2020'de ise Fed hamlesiyle `HY OAS` ve `VIX` gevşediğinde **`STABILIZATION_WATCH → RE_ENTRY_PHASED`** sayesinde V-tipi toparlanmanın tamamını kaçırmamalıydı |
| **3. 2022 Enflasyon / Faiz Ayı Piyasası** | 9–10 aylık kademeli değerleme sıkılaşması (~`-25%` SPX, `-33%` NDX; tahvil & hisse birlikte düştü — `60/40` bozuldu) | `VIX` genelde `20–35` bandında kaldı (`40` kriz eşiğini hiç kırmadı!); fakat `2Y/10Y` faiz hız şoku, `DFII10` reel faiz sıçraması, `TLT` volatilitesi ve `NFCI/OFR FSI` istikrarlı yükselişi **çok aylık** uyarı üretti | Mevcut ARFEZ `CRISIS_VIX: 40` kuralı 2022 boyunca **neredeyse hiç tetiklenmediği** halde, önerilen `Katman 1 (Faiz/Reel Faiz Hız Şoku)` + `Katman 2 (Tahvil Vol + Kredi)` + `Katman 5 (Hisse-Tahvil Korelasyon Çöküşü)` `RISK_ESCALATION` üretip brüt hisseyi `%50` bandına çekmeliydi |
| **4. 2023 SVB Bölgesel Banka Stresi** | 3–5 günlük bölgesel banka mevduat/likidite paniği; Fed BTFP müdahalesiyle haftalar içinde sönümlendi | `KRE / XLF` göreceli çöküşü ve kısa vadeli fonlama/2Y tahvil şoku **anında** patladı; ancak geniş `HY OAS` sınırlı kaldı ve dar mega-cap AI hisseleri `Breadth` bozulmasına rağmen ralli yaptı | `KRE/XLF` + fonlama şoku kısa süreli `EARLY_WARNING / RISK_ESCALATION` verebilirdi; ancak 2. ve 3. alanlar teyidi sürdürmediği ve `2023` boyunca `Breadth` bozuk olsa bile kredi/fonlama sakinleştiği için **`Domain-Corroboration Gate` 2023 AI rallisinde sistemin aylarca nakitte kilitlenmesini önlemelidir** |
| *(Ek)* **Eylül 2019 Repo Sıkışması** | 16–17 Eylül 2019 gecelik `SOFR` `2.43% → 5.25%` (intraday `%10`) sıçraması | Yalnız fonlama borusu sıkıştı; kredi spread'i ve hisse yapısı sakin kaldı | Fonlama tek başına alarm verse bile 2. alan teyidi olmadığı için sistem **panik satışı üretmez** (`EARLY_WARNING` tavanında kalıp `3 gün` içinde normalleşir) |

### 9.2. Yedi Kritik Soru Çerçevesinde Gerçekçi Performans ve Doğrulama Protokolü

1. **Ne kadar önceden uyarı üretmeli?** Yavaş makro/kredi krizlerinde (`2008, 2022`) `2–8 hafta` erken uyarı hedeflenir; dışsal şoklarda (`2020`) ise kriz öncesi kâhinlik beklenmez, düşüşün ilk `%5–%8` diliminde hız şokuyla `RISK_ESCALATION`'a girerek `-25%/-35%` kuyruk kaybını kesmek gerçekçi hedeftir.
2. **Hangi metriklerde kaçırılabilir / geç kalabilir?** Aniden hafta sonu patlayan dışsal şoklarda (pandemi, ani savaş, büyük gap) gap öncesi sinyal üretilemez; ayrıca yalnız tek hisse/tek alt sektör (örn. dot-com tarzı kredisiz değerleme sönmesi) krizlerinde kredi sinyali gecikebilir — burada `Absorption Ratio` + `Katman 3` devreye girmelidir.
3. **Yanlış alarm riski en yüksek bileşenler:** Tek başına `Breadth` (`%50–%70` sahte alarm), 1–2 günlük `VIX/VIX3M > 1.0` tersleşmesi (`~%7–%15` frekans) ve anlık emtia sıçramalarıdır. Bu nedenle hiçbiri tek başına üst aksiyon yetkisine sahip değildir.
4. **Hızlı vs yavaş kriz farkı:** Yavaş krizlerde `Z_level` + `2-of-3` teyit + uzun pencere; hızlı şoklarda `Z_vel >= 3.5` bypass + günlük frekanslı `VIX3M / ETF spread / SOFR` çalışır.
5. **Backtest & Doğrulama Protokolü (`Bölüm 81 / 81A` Uyumlu):**
   - **Karşılaştırma Baseline'ları:** (A) `Buy & Hold SPY`, (B) `Yalnız Mevcut ARFEZ v7.0 (Kill Switch + S_Regime)`, (C) `B + Önerilen 6 Katmanlı Early Warning Engine`.
   - **Zorunlu OOS Walk-Forward Metrikleri:** `Recall` (büyük kriz `≥ %15` düşüşleri yakalama oranı), `False Positive Rate` (kriz çıkmayan dönemlerde gereksiz `RISK_ESCALATION` gün oranı), `Median Lead Time` (iş günü), `Whipsaw Turnover & Transaction Cost`, `MaxDD İyileşmesi`, `Net CAGR / Calmar Ratio`, `Re-entry Lag Kaybı (Missed Upside)` ve `PBO < 0.50` / `DSR >= 0`.
   - **Sızıntı Önlemi:** `ALFRED` vintage `NFCI`, T+1 `FRED` yayın gecikmesi ve `ETF` temettü/bölünme düzeltmesi PIT kurallarına (`available_at <= decision_time`) sıkı sıkıya bağlanır.

---

## 10. HATA MODLARI, YANLIŞ ALARM RİSKİ VE SINIRLAR & 12 KRİTİK SORUYA YANITLAR

### 10.1. Bölüm VIII — 12 Özel Kritik Sorunun Net Yanıtları

1. **Sahte alarm maliyeti vs geç uyarı riski nasıl dengelenir?**
   - **Kademeli tepki mimarisi** ile: `EARLY_WARNING` aşamasında satış yapılmaz (sıfır realizasyon/vergi/whipsaw maliyeti; sadece yeni agresif alım hızı kısılır). Gerçek pozisyon azaltımı yalnızca `≥ 2` bağımsız alan teyitli `RISK_ESCALATION` veya ekstrem hız şokunda başlar.
2. **Makro göstergelerin gecikme ve revizyon sorunları nasıl çözülür?**
   - Yalnız `Bölüm 76.9` `available_at` kullanmak yetmez; `NFCI` gibi geriye dönük revize edilen seriler backtestte **`ALFRED` vintage** üzerinden okunur, canlıda ise gecikmeli haftalık seriler (`STLFSI4`, `NFCI`, `DRTSCILM`) yavaş zemin çarpanıyla sınırlanır; hızlı tepki günlük `OFR FSI`, `Cboe VIX3M` ve ETF proxy akışına verilir.
3. **Veri eksilmesi, API kesilmesi veya çelişen kaynaklar nasıl yönetilir?**
   - Her alanın bir **birincil + ikincil ücretsiz vekili** vardır (örn. `BAMLH0A0HYM2` eksik/bayat ise `HYG/IEF` vekili `PARTIAL_PROXY` etiketiyle devreye girer). İkisi de yoksa ilgili alan `MISSING` işaretlenir; kalan aktif alanlar yeniden normalize edilir ama **eksik veri üzerine asla zorunlu kriz satışı üretilmez** (`Data Sanity Guard` + `stale_data_flag`).
4. **Düşük kaliteli veriyle agresif defansif karar vermeyi ne engeller?**
   - `SINGLE_STALE_FEED_NO_CRISIS` kilidi: `stale_data_flag == true` veya `quality_status != VALID` iken sistem yeni `SYSTEMIC_CRISIS` satış emri üretemez; kullanıcıya `REVIEW_REQUIRED / DATA_QUALITY_DEGRADED` bayrağı düşer ve en fazla yeni alım durdurulur.
5. **Kriz başında korelasyonların 1'e yaklaşması portföy katmanında nasıl ele alınır?**
   - Eşit ağırlıklı 252G kovaryans krize kördür; **Katman 5** `λ=0.94` **EWMA kovaryans** ve **11 sektör ETF `Absorption Ratio` (`ΔAR`)** ile korelasyon sıkışmasını ölçer, portföydeki gerçek bağımsız bahis sayısını (`Effective_N` ve `PC1 Variance Share`) küçültülmüş kabul ederek brüt hisse ve faktör tavanını (`%30 → %18`) indirir.
6. **Gereksiz `LATCHED` / tam nakit durumu nasıl önlenir?**
   - `SYSTEMIC_CRISIS` için ya `S_sys >= 75 + ≥ 2 alan` ya da `3/3 alan` teyidi şarttır. Tek bir piyasa çalkantısı (ör. 2018 Volmageddon veya 2023 SVB hafta sonu) `LATCHED` eşdeğeri tam çıkış tetiklemez; önce `RISK_ESCALATION (%45–55 tavan)` devreye girer. `LATCHED` (`%100` kapanış) yalnızca `Bölüm 80`'in gerçek `-%6 / -%15` sermaye kaybı sigortasına aittir.
7. **2023 yapay zekâ dar rallisi gibi breadth zayıf ama endeks güçlü dönemlerde sistem neden nakitte hapsolmamalı?**
   - Çünkü `Katman 3 Breadth (RSP/SPY, %>200-SMA)` **tek başına oy hakkına sahip değildir (`veto yok, yalnız çarpan`)**. Kredi spread'leri (`HY/CCC OAS`) ve fonlama (`SOFR-IORB`) sıkılaşmadığı sürece `N_stressed >= 2` sağlanmaz; sistem `NORMAL` veya en fazla hafif temkinli `EARLY_WARNING` içinde kalarak ralliyi yakalar.
8. **Kriz sonrası piyasaya kontrollü geri dönüş (re-entry) nasıl tasarlanmalıdır?**
   - İki aşamalı iyileşme makinesi (`STABILIZATION_WATCH` → `RE_ENTRY_PHASED` %50→%75→%100): Kredi spread'inin tepe yapıp 5G ortalamasının altına inmesi + VIX vade eğrisinin kontango/gevşemeye geçmesi + `SPX > 21-EMA` teyidi aranır. Böylece ne düşen bıçağa atlanır ne de 2020 Nisan rallisi kaçırılır.
9. **Erken uyarı sinyali ile `Exit_Risk_Score` çakışırsa ne olur?**
   - Çakışma olmaz çünkü görevleri dikey olarak ayrılmıştır: Early Warning **portföy brüt tavanını (`MAX_GROSS_EQUITY_CAP`) ve makro rejim basamağını** belirler; `Exit_Risk_Score` ise **hangi bireysel hisselerin** o tavanı sağlamak için önce kırpılacağını (`ranking`) belirler.
10. **Tekil hisse riski ile sistemik risk arasındaki öncelik hiyerarşisi nedir?**
    - **İki katmanlı hiyerarşi:** (1) Hard sermaye/tekil kesiciler (`Bölüm 80 Kill Switch LATCHED` ve `Bölüm 77A Adım 4 Hard Stop / Earnings Gap > %10 / Temel Tez Çöküşü`) en yüksek önceliklidir. (2) Bunun altında `Katman 6 Systemic Regime` brüt maruziyeti sınırlar. (3) Seçilen brüt sınır içinde en zayıf `Exit_Risk_Score` hisseleri kırpılır.
11. **Makro göstergeler sık revize edilirse geriye dönük tutarlılık nasıl korunur?**
    - Canlıda çekilen her gözlem kendi `available_at` ve `revision_no` etiketiyle değiştirilemez PIT deposuna yazılır; backtestte ise revizyonlu seriler asla son indirilmiş CSV ile değil, `ALFRED` vintage tarihli snapshot'larla koşulur.
12. **Faz-1'de hangi bileşenler ZORUNLU, hangileri ileride ertelenebilir?**
    - Faz-1'de `OFR FSI + FRED/ETF HY-IG OAS + NY Fed SOFR-IORB + Cboe VIX/VIX3M + T10Y2Y/DGS2 + KRE/XLF + RSP/SPY + 11 Sektör AR` ve 4-durumlu Katman 6 **ZORUNLU**dur. `Markit CDX`, `ICE MOVE` lisansı, otomatik opsiyon/vadeli endeks hedge yürütmesi ve BIST/TRY cross-market katmanı Phase-1 için **GEREKSİZ / ERTELENEBİLİR**dir.

### 10.2. Bilinen Tasarım Sınırları

- Gerçek dışı beklenti yaratılmamalıdır: Hiçbir erken uyarı motoru **ani egzogen siyah kuğu olaylarını (`2020 pandemi başlangıcı`, `ani hafta sonu jeopolitik şok`) olaydan önce tahmin edemez**; yalnızca olay başladığı an `Z_vel` hız tespitiyle erken basamak indirerek kaybı sınırlar.
- `BAMLH0A0HYM2` ETF vekili (`HYG/IEF`) likidite paniğinde ETF NAV iskontosu/primi ve durasyon kayması nedeniyle gerçek tahvil OAS'inden geçici olarak sapabilir; bu sapma kalibrasyon döneminde ölçülüp dokümante edilmelidir.

---

## 11. ARFEZ AI v7.0 ENTEGRASYON HARİTASI

| Mevcut `ARFEZ_AI_v7.0.md` Modülü | Okunan Veriler (Input) | Yazılan / Etkilenen Çıktı (Output) | Değişiklik Tipi & Güvenlik Sınırı |
|---|---|---|---|
| **Veri Altyapısı (`Bölüm 76.9`)** | Dış makro/kredi/fonlama/yapı akışları | `market_data_cutoff`, `session_state`, `data_freshness`, `stale_data_flag` | Şema genişlemesi; mevcut `available_at <= decision_time` kuralı **dokunulmaz** |
| **Piyasa Rejimi (`Bölüm 38.3`, `61.16`)** | Katman 1–4 çıktıları (`S_sys`, `N_stressed`) | `market_regime` + yeni `early_warning_tier` & `systemic_flags[]` | `38.3` Kriter #6 (portföy VaR kaybı) `61.16` ile uyum için ayrıştırılır |
| **Makro Analiz (`Bölüm 48.4`, `78.1`)** | `S_macro_ews`, `macro_regime_flags` | `S_macro` bağlamı güncellenir | Aynı verinin çift sayılmaması için tek kaynak akışı |
| **AL Karar Akışı (`Bölüm 77 Adım 4 & 11–12`)** | `early_warning_tier`, `MAX_GROSS_EQUITY_CAP`, `M_ews` | `EARLY_WARNING`: boyut tavanı yarıya; `RISK_ESCALATION/CRISIS`: `WAIT("EWS_REGIME_LOCK")` | `LIVE_EXECUTION_ALLOWED: false` ve `COLD_START` kuralları aynen korunur |
| **SAT Karar Akışı (`Bölüm 77A Adım 5–6`)** | `early_warning_tier` → `S_Regime` (`78A.6`) | Kademeli portföy tavanı düşüşünde kırpım öncelik sırası (`Exit_Risk_Score` yüksekten düşüğe) | `Hard Stop` ve `Data Sanity Guard` kuralları aynen korunur |
| **Portföy Risk & Bütçe (`Bölüm 76.4`, `79`)** | `EWMA Kovaryans`, `PC1 Share`, `Effective_N` | Portföy faktör tavanı sıkılaşması (`0.30 → 0.18` krizde) | `252G Tarihsel VaR` tek kanonik VaR tetikleyicisi olarak kalır |
| **Kill Switch (`Bölüm 80`, `80.4`)** | Portföy PnL / DD *(dışsal EWS almaz)* | Her zaman üstün kilit (`Max-Restrict`); EWS Kill Switch'i asla gevşetemez | `Bölüm 80` eşiklerine (`-2/-4/-6`, `-8/-12/-15`) **dokunulmaz** |
| **Modül Yapısı (`Bölüm 82.2` Önerisi)** | — | İleride `arfez/core/early_warning_engine.py` + `schemas/early_warning_schema.py` | Mevcut `PHASE_1_CORE_ONLY` ve `81A` test protokolüne tabi |

---

## 12. ÖNCELİK SIRALAMASI (`ZORUNLU` / `ÖNEMLİ` / `OPSİYONEL` / `GEREKSİZ`)

| Öneri / Bileşen | Etiket | Teknik Gerekçe |
|---|---|---|
| **Zaman Damgası & Seans Sözleşmesi (`market_data_cutoff`, `session_state`, `stale_data_flag`)** | **`ZORUNLU`** | Karışık T0/T+1/haftalık verilerde hayalet sinyal ve zaman kaymasını (`10.12` vs `11.12`) önler |
| **Bağımsız Alan Doğrulama Kapısı (`Domain-Corroboration Gate ≥ 2 alan`)** | **`ZORUNLU`** | `2023` dar ralli gibi tek alanlı sahte alarmları ve gereksiz nakde kaçışı engeller |
| **Ücretsiz/Düşük Maliyetli Kredi + Fonlama + Yapı Boru Hattı (`OFR FSI`, `NY Fed SOFR-IORB`, `Cboe VIX3M`, `FRED+ETF Vekili HYG/LQD/KRE/RSP`)** | **`ZORUNLU`** | Mevcut körlük (kredi ve repo/likidite yokluğu) ancak bu 3 bağımsız veri ayağıyla kapanır |
| **4 Durumlu Erken Uyarı Katmanı + `Max-Restrict` Kill Switch Ayrımı + `38.3 #6` Çelişki Temizliği** | **`ZORUNLU`** | Proaktif koruma ile reaktif sermaye sigortasını çakışmasız çalıştırır |
| **Düzey + Hız (`Z_level + Z_vel`) ve Akut Şok Bypass İstisnası (`Z_vel ≥ 3.5`)** | **`ZORUNLU`** | Yavaş (`2008/2022`) ve ani (`2020`) krizlerin ikisini birden yakalamak için şarttır |
| **Kriz Sonrası Toparlanma & Kademeli Geri Giriş (`STABILIZATION_WATCH → RE_ENTRY_PHASED`)** | **`ÖNEMLİ`** | V-tipi toparlanmada sistemin aylarca nakitte kilitlenip alpha kaybetmesini önler |
| **Kritzman `Absorption Ratio (ΔAR)` & Katman 5 `EWMA Kovaryans + PC1 Share`** | **`ÖNEMLİ`** | Endeks düşmeden gizli korelasyon sıkışmasını ve sahte portföy çeşitlendirmesini yakalar |
| **`ALFRED` Vintage PIT Backtest Protokolü (`Bölüm 81A` Eklentisi)** | **`ÖNEMLİ`** | Revize edilen makro verilerde (`NFCI`) sahte backtest başarısını (lookahead) engeller |
| **Otomatik Endeks/Ters ETF veya Opsiyon Beta Hedge Katmanı** | **`OPSİYONEL`** | Faz-1 `LIVE_EXECUTION_ALLOWED=false` ve sade long/nakit (`T-BILL_4W`) mimarisinde nakit artırmak zaten yeterlidir; Faz-2/3'e bırakılmalıdır |
| **SLOOS (`DRTSCILM`) & Fed Net Likidite (`WALCL-TGA-RRP`)** | **`OPSİYONEL`** | Çeyreklik/haftalık hızları düşük olduğundan yalnız yavaş zemin çarpanı olarak ek değer katar |
| **Ticari `Markit CDX` veya `ICE MOVE` Kurumsal Lisansı (Faz-1 İçin)** | **`GEREKSİZ`** | Binlerce $/yıl maliyet yaratır; bilginin %90+'ı `HYG/LQD/TLT-vol + OFR FSI + FRED` ile ücretsiz sağlanır |
| **Haber Metni / LLM Duygu Puanıyla Sistemik Kriz Tetikleme** | **`GEREKSİZ`** | Gürültülü, deterministik backtesti zor ve gecikmeli; jeopolitik şoklar zaten `Brent/DXY/Breakeven/VIX3M` fiyatından ölçülür |
| **Erken Uyarı Katmanında Ayrı Bir İkinci "Mini Kill Switch"** | **`GEREKSİZ`** | `Bölüm 80` ile çakışma ve karmaşa üretir; Early Warning yalnız brüt tavan/rejim katmanı olmalıdır |

---

## 13. AÇIK KONULAR VE KARAR BEKLEYEN NOKTALAR

1. **Tarihsel Kalibrasyon & Ablation Koşusu (`Bölüm 81A` Genişlemesi):** Bu belgedeki başlangıç eşikleri (`S_sys = 40 / 58 / 75`, `K-of-M = 2-of-3`, `M_ews`) **kalibre edilmemiş hipotezlerdir**. Faz-1 Python deposu kurulduğunda `2007–2025` dönemi üzerinde `ALFRED + ETF proxy` ile Walk-Forward doğrulaması yapılmalıdır.
2. **FRED 3-Yıl Sınırı İçin Resmî Vekil Onayı:** `BAMLH0A0HYM2` tarih öncesi (`< 3 yıl`) backtestte doğrudan `HYG/IEF` sentetik spread modeli mi kullanılacak, yoksa tek seferlik ticari/tarihsel statik veri seti mi temin edilecek? (Risk Komitesi / Proje Sahibi kararı gerektirir.)
3. **`Bölüm 38.3` Kriter #3 ve #6'nın Güncellenmesi:** İlerideki REV-E / v7.1 yaması sırasında `38.3`'teki muğlak kredi spread tanımının ve `61.16` ile çelişen portföy VaR maddesinin yeni `S_sys` yapısına devredilip devredilmeyeceği netleştirilmelidir.
4. **`RISK_ESCALATION` Sırasında Portföy Trim Öncelik Kuralı:** Tavan `%50`'ye indirildiğinde mevcut pozisyonların hepsi oransal (`pro-rata`) mı, yoksa `Exit_Risk_Score` ve `PC1 Beta` sıralamasına göre en riskliden başlayarak mı azaltılacağı (`Faz-1` politika tercihi) onaylanmalıdır.
5. **Nakit Park Enstrümanı:** Mevcut `EK-F` `CASH_DEFAULT: T-BILL_4W` tanımlamıştır; `SYSTEMIC_CRISIS` anında %80–%100 nakit parkının broker/manuel akışta `SGOV/BIL` ETF mi yoksa doğrudan nakit/T-Bill mi sayılacağı operasyonel olarak netleştirilmelidir.

---

## 14. NİHAİ TEKNİK ÖNERİ

**Baş Denetçi ve Sistem Mimarı Tavsiyesi:**
ARFEZ AI v7.0'a karmaşık yeni LLM ajanları veya pahalı kurumsal terminal lisansları (`CDX`, `MOVE`) eklemek yerine; **düşük maliyetli, deterministik, 3 bağımsız veri alanına (`Makro/Faiz`, `Kredi/Fonlama`, `Piyasa Yapısı/Korelasyon`) dayanan 6 katmanlı Erken Uyarı Mimarisi**nin Faz-1 kapsamına **ZORUNLU** önceliklerle eklenmesi önerilir.

Bu mimari:
1. Mevcut `Bölüm 80 Kill Switch` ve `Bölüm 76.4 Tarihsel VaR` kalkanlarını hiç zayıflatmadan onların **önüne proaktif bir fren ve nakit tamponu katmanı** koyar,
2. **`Domain-Corroboration Gate (≥ 2 alan)`** ve **`ALFRED PIT / T+1 / Seans Kesim Sözleşmesi`** sayesinde hem `2023` dar rallisi gibi sahte alarmlardan hem de `2020/2022/2008` tarzı çok-boyutlu çöküşlerde geç kalmaktan aynı anda kaçınır,
3. Uygulama aşamasında `ARFEZ_AI_v7.0.md` içine ancak `Bölüm 81A` tabanlı OOS Walk-Forward doğrulaması (`Lead Time`, `FPR`, `Whipsaw Cost`, `MaxDD`, `PBO < 0.50`) tamamlandıktan sonra kanonikleştirilmelidir.
