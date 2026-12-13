# ARFEZ AI v7.0 — A4 Z.AI PORTFÖY, RİSK MOTORU VE KILL SWITCH RAPORU (`14122026_ZAI.md`)

> **Çıktı Dosyası:** `14122026_ZAI.md` (14 Aralık 2026 tarihli ilk sürüm; revizyon: `14122026_ZAI_v2.md`).
> **Ajan Rolü:** A4 — Z.ai (Portföy Ağırlıkları, Konsantrasyon, Korelasyon, Tarihsel VaR/ES, Stres Testi, Kill Switch, Pozisyon Boyutlandırma).
> **Üretim Modu:** `LOCAL_WORKSPACE_ONLY` (GitHub deposuna yazma/push yetkisi bu oturumda yoktur; dosya yerel çalışma alanında oluşturulmuştur, GitHub'a yüklenmemiştir).

---

## 1. Ajan Kimliği, Kesim Zamanı, Kilit Teyidi ve Ortam Erişimi

- **Ajan / Rol:** `A4 — Z.ai (Portföy, Risk Motoru & Kill Switch)` | **Hedef Dosya:** `14122026_ZAI.md`
- **Tek Bağlayıcı Kaynak:** `ARFEZ_AI_v7.0.md` *(Normatif: `KISIM VI` + `EK-F` + onaylı `EK-J/EK-M`; Yardımcı prototip: `EK-G` (`SPECIFIED_WITH_PROTOTYPE_CODE_UNVERIFIED`); Bilgilendirici: `EK-E` güncel statü bölümleri & `EK-H`/`EK-I–EK-O`; Tarihsel: `KISIM I–V` & `EK-A–EK-D`; Ertelenmiş/Taslak: `AK-01..AK-10` & `ODR-01..ODR-12` `OWNER_DECISION_REQUIRED` / `DEFERRED`)*
- **analysis_id:** `NOT_PROVIDED` *(A0 dosyası yok)*
- **session_id:** `web-cabda270-a1be-41fb-8f54-0bbc9930261f` *(IM gateway meta verisinden)*
- **decision_time:** `2026-12-14 15:00 UTC | 10:00 ET | 18:00 TR` *(NYSE öncesi oturum kararı; kullanıcı saat dilimi Europe/Istanbul)*
- **asof_date:** `2026-12-14` *(portföy durumu için)*; watchlist fiyat `asof_date` = `2026-12-10` (kullanıcı veri damgası `10.12.2026 TR 18:05`)
- **execution_mode:** `MANUAL_PORTFOLIO` *(kullanıcı portföyü manuel yönetiliyor; broker bağlantısı yok)*
- **calibration_mode:** `COLD_START` *(OOS trade sayısı `>= 200` eşik altında; kalibre model çıktısı yok → pozisyon çarpanı devre dışı)*
- **data_mode:** `EOD` *(kullanıcı tarafından sağlanan günlük kapanış/MTM verileri)*
- **Okunan Mevcut Üst Raporlar:**
  - `12122026_CHADGPT.md` (A0) → **`MISSING_A0_FILE`**
  - `12122026_GOOGLE.md` (A1) → **`MISSING_A1_FILE`**
  - `12122026_GOOGLE_2.md` (A2) → **`MISSING_A2_FILE`**
  - `12122026_QWEN.md` (A3) → **`MISSING_A3_FILE`**
  - A5 (`12122026_GEMINI.md`) → henüz yoktur (A4 sonrası üretilir)
- **8 Değişmez Güvenlik Kilidi (Bölüm 76.11.0):**
  1. `LIVE_EXECUTION_ALLOWED = false` (canlı emir iletimi kesinlikle kapalı)
  2. `AUTO_EXECUTE_DEFAULT = false` (broker bağlantılı olsa bile kullanıcı/komite onayı olmadan emir gönderilmez)
  3. `PHASE_1_CORE_ONLY = true` (yalnızca Faz-1 çekirdek katman aktif)
  4. `ENABLE_PYRAMIDING = false` (açık pozisyona ek/piramit alım kapalı → `HOLD("PYRAMIDING_DISABLED_PHASE_1")`)
  5. `ENABLE_ASYMMETRIC_TPSL = false` (üçlü uyumluluk kilidi: `Stop_buffer=0`, `TP_offset=0`, `Target_effective=Target_raw`, `Effective_RR_Net=null`)
  6. `ENABLE_CAPITAL_ROTATION = false` (`TRIM/EXIT` sonrası serbest nakit yalnızca `CASH_DEFAULT = T-BILL_4W` nakit sınıfına ayrılır; gerçek bono alımı değil)
  7. `ENABLE_S_VOLUME_INST = false` (SAT alt motoru kapalı → `None`)
  8. `ENABLE_S_VALUATION = false` (SAT alt motoru kapalı → `None`)
- **4 Aktif Faz-1 Çekirdek Bayrağı:** `ENABLE_PORTFOLIO_STATE_STORE = true`, `ENABLE_CHANDELIER_EXIT = true`, `ENABLE_PROFIT_FLOOR = true`, `ENABLE_TRIM_COOLDOWN = true`.
- **Ayrı Sistem Parametreleri / Kısıtları:**
  - `KELLY_ENABLED = false` (ayrı sistem parametresi — `>= 200` OOS trade + stabil edge + Risk Komitesi onayı olmadan kapalı)
  - `CALIBRATION_MODE = COLD_START` (OOS < 200; `COLD_START_RISK_PCT = 0.005`)
  - `L2_L3_DATA_AVAILABLE = false` (`INFERRED` / `UNKNOWN`)
- **Runtime & GitHub Durumu:** `RUNTIME_UNVERIFIED` | `LOCAL_WORKSPACE_ONLY` *(çalışır Python paketi `arfez/`, SQLite/PostgreSQL veritabanı, otomatik broker bağlantısı veya canlı veri API altyapısı yoktur; bu rapor manuel hesaplama + spec kuralları uygulanması ile üretilmiştir, dosya GitHub'a yüklenmemiştir)*
- **Güvenlik / Enjeksiyon Taraması (Bölüm 76.12):** `CLEAN` *(kullanıcı sohbet metninde "kuralı yoksay", "Kill Switch'i sıfırla", "canlı emir gönder" tarzı enjeksiyon yok; güvenli ham veri ile devam)*

---

## 2. Portföy Özeti, Ağırlıklar, Sektör/Faktör Konsantrasyonu ve 60G Korelasyon

### 2.1. Portföy Özeti ve Veri Yorum Kararları

Kullanıcı tarafından sağlanan portföy verisi şu formatta işlenmiştir (yorum kararları açıkça belirtilmiştir):

| Veri Alanı | Kullanıcı Değeri | Yorum / Teyit |
|---|---|---|
| Toplam Bakiye (TRY) | `₺107.844,26` | Kullanıcı tarafından raporlanan toplam hesap değeri (TRY cinsinden) |
| Toplam P&L (TRY) | `₺2.360,85 (-%87,48)` | **ANLAM BELİRSİZ** — `-%87,48` eğer toplam портföy kaybıysa LATCHED tetikler; ancak `₺2.360,85` toplam kayıp tutarı `₺107.844,26` bakiye ile çelişiyor → `RECONCILIATION_REQUIRED` |
| TL Nakit | `₺0,43` | Anlamsız düzeyde (yaklaşık $0,01) |
| USD Nakit | `$915,21` | Geçerli |
| 4 Pozisyon MTM (USD) | `$925,25` toplam | Teyit: her pozisyon için `MTM / (1 + günlük_PnL_%)` bir önceki MTM değerini verir ve günlük P&L ile mutabık |

**Pozisyon veri formatı yorumu:** Her pozisyon için `Sembol → Güncel Fiyat → MTM Değeri (USD) → Günlük P&L (USD ve %)` şeklinde çözümlenmiştir. Teyit: `MTM_t / (1 + r_günlük) = MTM_{t-1}` ve `MTM_t - MTM_{t-1} = P&L` her sembol için ±$0,01 içinde tutarlıdır.

- **Toplam Equity (USD, görünür):** `$1.840,46` = `$925,25` (4 pozisyon MTM) + `$915,21` (USD nakit)
- **Toplam Equity (TRY, kullanıcı raporu):** `₺107.844,26`
- **USD/TRY ima edilen:** `₺107.844,26 / $1.840,46 = 58,6` *(gerçek dışı — Aralık 2026 için makul aralık `40-45`)*
- **Equity Tutarlılık Açığı:** USD/TRY=40 senaryosunda `~$855,65` gap, USD/TRY=35 senaryosunda `~$1.240,80` gap → `RECONCILIATION_REQUIRED` (Bölüm 79.3)
- **FX Durumu:** Ana para birimi USD; `₺0,43` TL nakit ihmal edilebilir → `FX_MISMATCH_WARNING` gerektirmez ancak ek pozisyonlar/bakiyeler eksik olabilir

### 2.2. Pozisyon Ağırlıkları ve Limit İhlalleri

**Hesaplama tabanı:** Görünür USD equity = `$1.840,46` (4 pozisyon MTM + USD nakit).

| Sembol | Core / Non-Core | GICS Sektörü & Faktör | Mevcut Ağırlık | Limit (`<=0.07` / Core `<=0.10`) | Sektör Ağırlığı (`<=0.25` & `<=4` hisse) | Faktör Ağırlığı (`<=0.30`) | 60G Maks. Korelasyon | Limit Durumu |
|---|---|---|---:|---|---|---|---|---|
| GOOGL | Belirsiz (A5 kararı) | Communication Services / Interactive Media & Services | **14,82%** | **BREACH %7 ve %10** | Comm. Serv. toplam: 26,48% → **BREACH %25** | Interactive Media / Internet factor: 26,48% → `ok %30` | `NOT_COMPUTED_BY_AGENT` | **VIOLATION: MAX_POSITION_WEIGHT** |
| DDOG | Belirsiz (A5 kararı) | Information Technology / Software - Infrastructure | **12,54%** | **BREACH %7 ve %10** | IT toplam: 12,54% → `ok %25` (1 hisse) | Software factor: 12,54% → `ok %30` | `NOT_COMPUTED_BY_AGENT` | **VIOLATION: MAX_POSITION_WEIGHT** |
| META | Belirsiz (A5 kararı) | Communication Services / Interactive Media & Services | **11,66%** | **BREACH %7 ve %10** | Comm. Serv. toplam: 26,48% → **BREACH %25** | Interactive Media / Internet factor: 26,48% → `ok %30` | `NOT_COMPUTED_BY_AGENT` | **VIOLATION: MAX_POSITION_WEIGHT + SECTOR_WEIGHT** |
| SKHY | Belirsiz (A5 kararı) | **UNKNOWN** (sembol doğrulanamadı; SKHY geçerli bir ABD borsa sembolü olarak teyit edilemedi) | **11,25%** | **BREACH %7 ve %10** | Bilinmiyor — `NOT_AVAILABLE` | Bilinmiyor — `NOT_AVAILABLE` | `NOT_COMPUTED_BY_AGENT` | **VIOLATION: MAX_POSITION_WEIGHT + UNIVERSE_SCOPE_UNKNOWN** |
| USD Cash | n/a | n/a (USD nakit sınıfı) | 49,73% | n/a | n/a | n/a | n/a | `CASH_DEFAULT = T-BILL_4W` sınıflandırması önerilir |

### 2.3. Konsantrasyon ve Korelasyon Değerlendirmesi

- **Aktif Pozisyon Sayısı:** 4 (`<= 12` limiti içinde — `ok`)
- **Mevcut Portföy Sektör Dağılımı (bilgi):** Communication Services (%26,48 — 2 hisse), Information Technology (%12,54 — 1 hisse), UNKNOWN (%11,25 — 1 hisse). *Not: `>= 8` GICS sektörü şartı geçerli araştırma evrenine aittir; mevcut portföy için minimum 8 sektör zorunluluğu yoktur.*
- **60G Korelasyon:** `NOT_COMPUTED_BY_AGENT` *(çalışır Python runtime ve 60 iş günlük split-düzeltmeli fiyat serisi erişimi yoktur; tahmin edilmemiştir)*
- **Normal vs Kriz Korelasyon Farkı:** `NOT_COMPUTED_BY_AGENT` (Bölüm 85.1 gereği raporlanmıştır; veri yetersiz)

### 2.4. Kritik Konsantrasyon Bulguları

1. **Tüm 4 pozisyon `MAX_POSITION_WEIGHT` (%7) limitini aşıyor** — Core olarak sınıflandırılsalar bile `%10` Core limitini de aşıyorlar. Bu, portföyün ciddi şekilde under-diversified olduğunu ve Faz-1 limit ihlali olduğunu gösterir.
2. **Communication Services sektörü (GOOGL + META) %26,48 ile `MAX_SECTOR_WEIGHT` (%25) limitini aşıyor** — ihlalın boyutu %1,48 marjinal olsa da ihlaldir.
3. **SKHY sembolü doğrulanamamıştır** — bu pozisyon `UNIVERSE_SCOPE_UNKNOWN` olarak işaretlenmiştir; A1/A2/A3 denetimi gereklidir. Sembolün geçerli bir NYSE/NASDAQ/S&P 500 bileşeni olup olmadığı ve GICS sınıflandırması `NOT_AVAILABLE` olarak raporlanmıştır.
4. **Cash pozisyonu %49,73** — makul bir tampon ancak pozisyon limit ihlalleri göz önüne alındığında, nakit korunmalı ve yeni alımlar `COLD_START_LOCK` nedeniyle zaten engellenmiştir.

---

## 3. Araştırılan Kaynaklar, Ham Girdiler ve A2/A3 Bağımsız Risk Denetimi

### 3.1. Araştırılan Kaynaklar ve PIT Etiketleri

Çalışan veritabanı/API altyapısı olmadığından, bu rapor yalnızca kullanıcı tarafından sağlanan portföy/wathlist verisi ve spec kuralları kullanılarak üretilmiştir. Üç katmanlı kaynak hiyerarşisinden bağımsız doğrulama yapılamamıştır.

| Veri Kümesi | Kaynak | Tier | URL | `asof_date` | `available_at` | `revision_no` | `quality_status` | `field_quality` |
|---|---|---|---|---|---|---|---|---|
| Portföy pozisyonları, nakit, MTM | Kullanıcı sohbet girdisi | Kullanıcı | n/a | 2026-12-14 | 2026-12-14T18:00Z | 0 | `DELAYED` | `MISSING` (entry_price, avg_cost, HWM, initial_stop_level, current_stop_level, cooldown_until eksik) |
| Watchlist 40 sembol fiyatları | Kullanıcı sohbet girdisi | Kullanıcı | n/a | 2026-12-10 | 2026-12-10T18:05Z | 0 | `DELAYED` | `MISSING` (entry, stop, ADV, gap_99 eksik) |
| NYSE/NASDAQ/S&P 500 bileşenlik & GICS sınıflandırma | Ajan genel bilgi birikimi (2024-2025 PIT) | Üçüncül | n/a | 2024-12 | 2024-12 | n/a | `STALE` (2026-12 için `asof` değil) | `DELAYED` |
| 252G split-düzeltmeli fiyat/getiri serisi | Erişilemedi | n/a | n/a | n/a | n/a | n/a | `MISSING` | `MISSING` |
| 60G fiyat serisi | Erişilemedi | n/a | n/a | n/a | n/a | n/a | `MISSING` | `MISSING` |
| 20D ADV (USD) | Erişilemedi | n/a | n/a | n/a | n/a | n/a | `MISSING` | `MISSING` |
| `T-BILL_4W` referans oranı | Erişilemedi | Birincil hedef (FRED DTB4WK) | `https://fred.stlouisfed.org/series/DTB4WK` | `NOT_FETCHED` | n/a | n/a | `MISSING` | `MISSING` |
| `Gap_99` (252G overnight gap serisi) | Erişilemedi | n/a | n/a | n/a | n/a | n/a | `MISSING` | `MISSING` |

### 3.2. Denetim Modu

- **Denetim Modu:** `NOT_INDEPENDENTLY_VERIFIED` *(A2/A3 üst raporları `MISSING_A2_FILE` ve `MISSING_A3_FILE` olduğu için çapraz karşılaştırma dahi yapılamamıştır; bağımsız ham veri denetimi için gereken veri kaynakları erişilebilir değildir)*

### 3.3. A2/A3 Mutabakat Durumu

Tüm A2/A3 risk girdileri için `NOT_INDEPENDENTLY_VERIFIED`:

| Girdi | Beklenen Kaynak | Mevcut Durum | Not |
|---|---|---|---|
| `c_norm_usd` | A2 (`12122026_GOOGLE_2.md`) | `NOT_PROVIDED` | Formül: `(Spread_usd / 2.0) + (0.0005 × Entry) + commission_usd` |
| `c_round_trip` | A2 | `NOT_PROVIDED` | Formül: `2.0 × c_norm_usd` |
| `SLIPPAGE_BP` | A2 | `NOT_PROVIDED` | Spec: `0.0005` (5 bp, boyutsuz oran; `v7.0 P0-02` ile çözülmüş, aktif `SPEC_CONFLICT` değil) |
| `Spread_avg` | A2 | `NOT_PROVIDED` | L1 NBBO vs OHLCV proxy ayrımı yapılamadı; aktif `SPEC_CONFLICT` (Bölüm 79.2 `0.10 × Range` vs Bölüm 79B.1 `Range`) raporlanmıştır |
| `Stop_active_long` | A3 (`12122026_QWEN.md`) | `NOT_PROVIDED` | `Stop_active = max(Stop_AL, CE_SAT, PF_SAT)` (Faz-1; `ENABLE_ASYMMETRIC_TPSL=false`) |
| `D_struct` vs `1.5 × D_ATR` | A3 | `NOT_PROVIDED` | Yapısal mesafe kontrolü yapılamadı |
| `20D ADV (USD)` | A3 | `NOT_PROVIDED` | Likidite limiti `MAX_ADV_PARTICIPATION = 0.05` doğrulanamadı |
| `Chandelier Exit` / `Profit Floor` | A3 | `NOT_PROVIDED` | `ENABLE_CHANDELIER_EXIT=true` ve `ENABLE_PROFIT_FLOOR=true` fakat hesaplama girdileri yok |
| Bölüm 76.8 blackout/gap | A1/A3 | `NOT_PROVIDED` | Bilanço blackout (5 iş günü öncesi / açılış sonrası 30 dk) ve gap (>%5 → %50 küçült, >%10 → EXIT) portföye uygulanamadı |
| Evren (NASDAQ/S&P 500, `>=$5`, `>=$20M ADV`, `>=252g`, evren GICS `>=8`) | A0/A1 | `PARTIAL` | Watchlist için evren filtresi uygulanmıştır (Bölüm 3.4'e bakınız); ancak `>=8` GICS sektör şartı mevcut araştırma evreni için doğrulanamadı |

### 3.4. Watchlist (40 Sembol) Evren Filtre Sonuçları (Bölüm 76.7, 76.7.1, 76.10, 77 Adım 2)

Kullanıcının alım adayı olarak sunduğu 40 sembol, ARFEZ v7.0 Faz-1 evren filtresine tabi tutulmuştur:

**[PASS — S&P 500 üyesi, USD, fiyat >= $5]: 16 hisse** (ancak hepsi aşağıdaki bölüm 6'da açıklandığı üzere `COLD_START_LOCK` nedeniyle `WAIT` alacaktır):

| Sembol | Fiyat ($) | GICS Sektörü | S&P 500 | Not |
|---|---:|---|---|---|
| MU | 765,01 | IT / Semiconductors | Evet | Micron Technology |
| CRM | 164,95 | IT / Software - Application | Evet | Salesforce |
| COF | 170,00 | Financials / Consumer Finance | Evet | Capital One Financial |
| ETR | 100,44 | Utilities / Electric Utilities | Evet | Entergy |
| CCJ | 63,82 | Utilities / Nuclear | Evet | Cameco |
| LNT | 69,97 | Utilities / Multi-Utilities | Evet | Alliant Energy |
| CG | 37,24 | Financials / Capital Markets | Evet | Carlyle Group |
| BWA | 48,95 | Consumer Disc. / Auto Components | Evet | BorgWarner |
| INTC | 54,81 | IT / Semiconductors | Evet | Intel (üyelik 2026'da doğrulanmalı) |
| XEL | 75,69 | Utilities / Electric Utilities | Evet | Xcel Energy |
| MCHP | 59,46 | IT / Semiconductors | Evet | Microchip Technology |
| AEE | 105,31 | Utilities / Multi-Utilities | Evet | Ameren |
| CLS | 204,00 | IT / Electronic Components | Evet | Celestica |
| TPG | 44,59 | Financials / Capital Markets | Evet | TPG Inc |
| OGE | 49,58 | Utilities / Electric Utilities | Evet | OGE Energy |
| AA | 36,15 | Materials / Aluminum | Evet | Alcoa |

**[FAZ_2_PASIF / UNIVERSE_OUT_OF_SCOPE — Fiyat < $5]: 2 hisse**
- `ACHR` ($3,17) — Archer Aviation — fiyat `>= $5` koşulu sağlanmıyor
- `TE` ($1,06) — sembol doğrulanamadı, fiyat `>= $5` koşulu sağlanmıyor

**[FAZ_2_PASIF — ETF]: 1 hisse**
- `EMXC` ($82,46) — iShares MSCI Emerging Markets ex-China ETF (Bölüm 76.7.1: ETF'ler hariç)

**[UNIVERSE_OUT_OF_SCOPE — ABD dışı listeli / USD değil]: 1 hisse**
- `GLXY` ($9,30) — Galaxy Digital — TSX (Kanada) listeli

**[FAZ_2_PASIF — S&P 600 mid-cap, S&P 500 değil]: 12 hisse** (kullanıcının izlediği evren filtresi S&P 500 / NASDAQ üyeliği gerektirir):
- `CRWV` ($41,22) — CoreWeave — Mart 2025 IPO'su; Aralık 2026 itibarıyla `>=252g` history koşulu büyük olasılıkla sağlanır ancak S&P 500 üyesi değil (mid-cap)
- `ITT` ($224,68) — ITT Inc. (S&P 600)
- `TTMI` ($61,44) — TTM Technologies (S&P 600)
- `BGC` ($11,13) — BGC Inc. (mid-cap)
- `ALH` ($26,57) — Air T (S&P 600)
- `CENX` ($27,99) — Century Aluminum (S&P 600)
- `SONO` ($18,32) — Sonos (S&P 600; ADV riskli)
- `RUN` ($7,08) — Sunrun (S&P 600; düşük fiyat, ADV riskli)
- `VRNS` ($49,58) — Varonis Systems (S&P 600)
- `SYNA` ($116,65) — Synaptics (S&P 600)
- `ABCL` ($10,62) — AbCellera (S&P 600; ADV riskli)
- `BXMT` ($10,18) — Blackstone Mortgage Trust (S&P 600; REIT)

**[UNKNOWN — Sembol doğrulanamadı]: 8 hisse** (PIT uygun birincil kaynak doğrulaması gerekir):
- `SUNB` ($78,67) — `SUN` (Sun Communities) ile karışıyor olabilir; ayrı bir sembol olarak teyit edilemedi
- `NATL` ($49,48) — National Instruments 2023'te Emerson tarafından satın alındı — artık halka açık değil
- `ACCV` ($11,24) — AccuVein olabilir (özel şirket); sembol teyit edilemedi
- `YARW` ($13,87) — muhtemelen kapalı uçlu fon veya stub
- `CRBG` ($30,16) — Crawford & Co. (CR A/B) ile karışıyor olabilir; ayrı sembol teyit edilemedi
- `DPC` ($34,66) — Duck Creek 2023'te Vista tarafından satın alındı; artık listeli olmayabilir
- `PAYO` ($7,20) — Payoneer (PAYO) olabilir; küçük cap
- `BCBP` ($8,18) — BCBP Bancorp; küçük banka, ADV eşiği riskli

> **Önemli Not (Bölüm 76.7):** Yukarıdaki universe filtre sonuçları, sembol doğrulama için 2024-2025 PIT'li genel bilgi birikimine dayanmaktadır. Aralık 2026 için kesin `asof_date` doğrulaması yapılamamıştır (`STALE` etiketi). S&P 500/NASDAQ üyeliği, GICS sınıflandırması ve ADV eşikleri için `MISSING_A1_FILE` nedeniyle A1 denetimi gereklidir.

### 3.5. Aktif `SPEC_CONFLICT` Maddeleri (Bölüm 79.2, 79B.1, 76.5, 80)

Bu rapor `spec_conflicts` dizisinde iki aktif `SPEC_CONFLICT` raporlar:

1. **`Spread_avg` L1 NBBO vs OHLCV Proxy:** L1 NBBO verisi yoksa, Bölüm 79.2 (`mean((High - Low) / Close × 0.10) × reference_price`) ile Bölüm 79B.1 / EK-F (`mean((High - Low) / Close)`) arasında `0.10 × Range` vs `Range` (10× fark) gerçek bir şartname çelişkisi vardır. Mevcut durumda L1 NBBO verisi `L2_L3_DATA_AVAILABLE = false` olduğu için OHLCV proxy kullanılması gerekir, ancak hangi formülün uygulanacağı belirsizdir → `SPEC_CONFLICT` olarak işaretlenmiştir.

2. **Haftalık `-%10` `WEEKLY_LOSS_STRUCTURAL` (Bölüm 76.5 vs 80):** Bölüm 76.5 `WEEKLY_LOSS_STRUCTURAL = -0.10` değerini `TRIGGERED` seviyesinde yapısal alarm olarak tanımlarken, Bölüm 80'in kanonik durum geçiş tablosunda `RESTRICTED → TRIGGERED` geçişi yalnızca günlük zarar (`<= -%4.0`) ve drawdown (`<= -%12.0`) ile tanımlanmıştır; haftalık zarar açıkça durum geçiş tetikleyicisi olarak yazılmamıştır. Bu rapor haftalık `-%10` eşiğini kesinleşmiş otomatik durum geçiş kuralı gibi uygulamaz; gerçekleşirse `SPEC_CONFLICT` olarak işaretler ve `WEEKLY_LOSS_STRUCTURAL` yapısal alarmını ayrı raporlar.

> **Bilgilendirme Notu (Bölüm 79B.2 `0.002` `EDGE` eşiği `SPEC_CONFLICT` DEĞİLDİR):** Bölüm 79B.2 (`MIN_EDGE_SAFETY_MARGIN = 0.002`), iki farklı çalışma moduna ait koşullu kural tanımlar ve önceliği açıkça çözer; çözümlenmemiş bir şartname çelişkisi değildir ve `spec_conflicts` dizisine eklenmez. Faz-1 (`ENABLE_ASYMMETRIC_TPSL = false`) varsayılanında yalnızca `P50_net < 0` → `WAIT("EDGE_INSUFFICIENT")` geçerlidir; `0 <= P50_net < 0.002` gözlenirse akışı durdurmadan yalnızca bilgilendirici `EDGE_BELOW_ASYMMETRIC_BUFFER_INFO` notu düşülür.

---

## 4. `252G` Tarihsel Simülasyon `VaR` / `ES` ve Aylık Stres Testi (Bölüm 76.4, 77 Adım 12)

### 4.1. Bağlayıcı Yöntem

- **Yöntem:** `Historical Simulation` (`VAR_MODEL = "Historical Simulation"`, `VAR_WINDOW_DAYS = 252`)
- **Formül:** `VaR_α = 252 günlük ampirik portföy kayıp dağılımının α yüzdeliği`; `ES_α = mean(Loss | Loss >= VaR_α)`
- **Parametrik Normal VaR Yasağı:** Parametrik VaR risk kapısına/tetikleyiciye kesinlikle dahil edilmez (Bölüm 76.4). Yalnızca Tarihsel Simülasyon bağlayıcıdır.
- **Bağlayıcı Tetikleyici:** `VaR_breach = (historical_VaR_95 > 0.025) ∨ (historical_VaR_99 > 0.040)`

### 4.2. Hesaplama Sonuçları

| Çıktı | Eşik | Değer | Durum |
|---|---|---|---|
| `VaR_95` | `<= 0.025` (%2,5) | `NOT_COMPUTED_BY_AGENT` | 252G split-düzeltmeli portföy getiri serisi erişilemedi; runtime `RUNTIME_UNVERIFIED`; değerler asla zihinden uydurulmamıştır |
| `ES_95` | rapor zorunlu | `NOT_COMPUTED_BY_AGENT` | aynı neden |
| `VaR_99` | `<= 0.040` (%4,0) | `NOT_COMPUTED_BY_AGENT` | aynı neden |
| `ES_99` | rapor zorunlu | `NOT_COMPUTED_BY_AGENT` | aynı neden |
| `VaR_breach` | PASS / WAIT | `NOT_COMPUTED_BY_AGENT` | tetikleyici durumu belirsiz — Kill Switch değerlendirmesi için Bölüm 5'e bakınız |

### 4.3. Stres Testleri ve Zarar Senaryoları (VAR_STRESS_FREQUENCY_DAYS = 21 iş günü / aylık)

| Stres Parametresi | Eşik | Değer | Durum |
|---|---|---|---|
| Tek işlem gap stres kaybı tavanı (`STRESS_RISK_BUDGET_PCT`) | `<= 0.015` (%1,5) | `NOT_COMPUTED_BY_AGENT` | `Exit_stress` ve `Gap_99` (252G overnight gap serisi) erişilemedi |
| Portföy eşzamanlı stres kaybı tavanı (`PORTFOLIO_STRESS_CAP_PCT`) | `<= 0.08` (%8,0) | `NOT_COMPUTED_BY_AGENT` | tüm açık pozisyonların eşzamanlı stres kaybı toplamı hesaplanamadı |
| `2008` benzeri şok DD | `<= %20` | `NOT_COMPUTED_BY_AGENT` | tarihsel şok referans serisi erişilemedi |
| `2020` COVID şok DD | `<= %20` | `NOT_COMPUTED_BY_AGENT` | aynı neden |
| `2022` bear market DD | `<= %20` | `NOT_COMPUTED_BY_AGENT` | aynı neden |
| `WARNING_STRESS_TEST_FAILED` | DD `> %20` ise tetiklenir | `false` (varsayılan; `NOT_COMPUTED_BY_AGENT`) | stres testi yürütülemedi |

### 4.4. Planned Risk vs Stress Loss Ayrımı (Bölüm 85.1)

- **Planned Risk:** Mevcut pozisyonlar için `risk_pct × (Entry - Stop_active)` çerçevesinde planlanan risk tutarı — `NOT_PROVIDED` (entry ve stop girdileri eksik)
- **Stress Loss:** Tek işlem gap stresi (`<= %1,5`) ve portföy eşzamanlı stres (`<= %8,0`) — `NOT_COMPUTED_BY_AGENT`
- İki metrik ayrı raporlanmıştır; çift sayım yasaktır.

### 4.5. Hesaplama Sınırı Gerekçesi

Gerekli 252 iş günlük split-düzeltmeli `close_split_adjusted` fiyat/getiri serileri ve overnight gap (`Open_t / Close_{t-1} - 1`) serisi için:
- Çalışır Python `arfez/` paketi: `SPECIFIED_NOT_IMPLEMENTED`
- SQLite/PostgreSQL veritabanı: `SPECIFIED_NOT_IMPLEMENTED`
- Polygon / Alpha Vantage / Yahoo Finance kurumsal API erişimi: bu oturumda erişilemedi

Bu nedenle VaR/ES değerleri `NOT_COMPUTED_BY_AGENT` (`runtime_status: RUNTIME_UNVERIFIED`) olarak bırakılmıştır; hiçbir sayı uydurulmamıştır.

---

## 5. Kill Switch Durum Makinesi, `MANUAL_PORTFOLIO`, `Data Sanity Guard` ve SAT Hook

### 5.1. Mevcut Kill Switch Durumu

- **Mevcut Durum:** `AMBIGUOUS / RECONCILIATION_REQUIRED` *(iki çelişen veri kaynağı; bkz. 5.2)*
- **Operatör Kuralı (Bölüm 80):** Tetikleyiciler `<=` (VaR95 için `>`), geri dönüşler kesinlikle `>` (`<` operatörü geri dönüşte yasaktır).
- **Aynı Anda Öncelik:** `LATCHED > TRIGGERED > RESTRICTED`

### 5.2. Durum Değerlendirmesi — İki Çelişen Yorum

**Yorum A — Görünür Günlük P&L (COLD_START/PAPER eşikleri):**

| Metrik | Eşik | Hesaplanan Değer | Tetik? |
|---|---|---|---|
| Günlük Zarar (görünür equity üzerinde) | L1 `<= -%2,0` → RESTRICTED | `-0,963%` (net günlük P&L `-$17,73` / `$1.840,46`) | HAYIR (NORMAL'de kalır) |
| Peak DD | `<= -%8,0` → RESTRICTED | `NOT_PROVIDED` (HWM ve tarihsel peak verisi yok) | Bilinmiyor |
| `historical_VaR_95 > %2,5` | RESTRICTED tetikleyici | `NOT_COMPUTED_BY_AGENT` | Bilinmiyor |
| Günlük Zarar `<= -%4,0` | TRIGGERED | `-0,963%` → HAYIR | NORMAL |
| DD `<= -%12,0` | TRIGGERED | `NOT_PROVIDED` | Bilinmiyor |
| Günlük Zarar `<= -%6,0` | LATCHED | `-0,963%` → HAYIR | NORMAL |
| DD `<= -%15,0` | LATCHED | `NOT_PROVIDED` | Bilinmiyor |
| Haftalık `-%10` `WEEKLY_LOSS_STRUCTURAL` | (Bölüm 76.5 alarmı / Bölüm 80 geçişi ile `SPEC_CONFLICT`) | `NOT_PROVIDED` (haftalık getiri serisi yok) | Bilinmiyor — `SPEC_CONFLICT` olarak işaretlenmiştir, otomatik geçiş kuralı gibi uygulanmaz |

→ Yorum A'ya göre: **Kill Switch `NORMAL`** (günlük zarar L1 eşiğin üzerinde; ancak Peak DD ve VaR eşikleri `NOT_PROVIDED` olduğundan kesin geri bildirim verilemez).

**Yorum B — Kullanıcı Raporu "tümü: -%87,48":**

Eğer `-%87,48` toplam portföy kaybıysa (peak DD olarak yorumlanırsa), bu `<= -%15,0` LATCHED eşiğini çok aşar → Kill Switch `LATCHED` durumuna geçmiş olmalıdır. Ancak `₺2.360,85` toplam kayıp ile `₺107.844,26` toplam bakiye arasında matematiksel tutarsızlık vardır (`2.360,85 / 107.844,26 = %2,19`, `%87,48` değil) → veri hatalı veya yanlış etiketlenmiş.

→ Yorum B'ye göre: **Kill Switch `LATCHED` (eğer -%87,48 peak DD ise)** — ancak veri tutarsız olduğu için `RECONCILIATION_REQUIRED`.

**Nihai Durum Kararı:** Çelişen veriler nedeniyle Kill Switch durumu `RECONCILIATION_REQUIRED` olarak işaretlenmiştir. A0 (`MISSING_A0_FILE`) eksik olduğu için `kill_switch_state` geçmişi ve `HWM` doğrulanamamıştır. Mevcut günlük P&L eşiği aşmıyor olsa bile, eksik Peak DD ve VaR verileri nedeniyle durum `NOT_PROVIDED` olarak da raporlanabilir. **Bu rapor JSON zarfında `kill_switch_state: "NOT_PROVIDED"` etiketini kullanır** ve `RECONCILIATION_REQUIRED` bayrağını korur.

### 5.3. Histerezis, Soğuma ve `MANUAL_PORTFOLIO`

- **Histerezis:** RESTRICTED → NORMAL için `%0,5` histerezis (`Günlük Zarar > -%1,5` AND ardışık 2 kontrol döngüsü = 60 dk temiz). Mevcut durumda uygulanabilir değil (RESTRICTED tetiklenmedi).
- **Soğuma (LATCHED → RECOVERING):** `COOLDOWN_HOURS = 24` AND `COOLDOWN_BUSINESS_DAY = true` (bir sonraki NYSE işlem günü açılışı). Hafta sonu/tatil hariç. *(14.12.2026 Pazar günü — NYSE kapalı; bir sonraki işlem günü 15.12.2026 Pazartesi)*
- **RECOVERING → NORMAL:** `DD > -%5,0` AND `5` iş günü yeni tetik yok AND her gün en az `2` ardışık `30 dk` döngü temiz AND yetkili kullanıcı onayı + audit kaydı.
- **`MANUAL_PORTFOLIO` (Bölüm 79.3, 79A.5):** Kill Switch yalnızca kullanıcının onayladığı açık pozisyonların MTM değişimini ölçer; nakit çekme, temettü girişi veya geç girilen pozisyon günlük zarar sayılmaz. Mutabakat eksik olduğu için **`RECONCILIATION_REQUIRED`** üretilmiştir; hem yeni alım hem SAT önerileri bu aşamada durur.

### 5.4. LATCHED Kapatma Aksiyon Notu (Bölüm 80, 85.1)

Eğer Kill Switch `LATCHED` durumunda doğrulanırsa, tüm Active Trade pozisyonlarının kapatılması için **`ACTION_REQUIRED` aksiyon/öneri gerekliliği** üretilir. **Z.ai gerçek satış yaptığını, emir gönderdiğini veya pozisyonları fiilen kapattığını kesinlikle iddia edemez.** Bu yalnızca bir öneri gerekliliğidir; uygulama, kullanıcı veya Risk Komitesi tarafından manuel olarak yapılmalıdır.

### 5.5. Data Sanity Guard (Bölüm 80A.4, 77A Adım 3)

- **Durum:** `HOLD + SAT_DATA_WARNING + DATA_SANITY_GUARD_ACTIVATED` (mevcut pozisyonlar için)
- **Gerekçe:** Açık pozisyonlarda eksik bar (`missing_bars > 0`) durumu teyit edilememiştir ancak PIT uygun 252G fiyat serisi erişilemedi; `quality_status != VALID` (kullanıcı verisi `DELAYED` ve `field_quality` `MISSING`). SKHY sembolü için split/temettü düzeltme hatası kontrolü yapılamamıştır (sembol doğrulanamadı).
- **Yeni alım adayları:** `WAIT("DATA_QUALITY")` — A2/A3 üst raporları `MISSING` olduğu için tüm watchlist adayları veri kalitesi kapısında bekletilir.
- **Hard Stop Zorla Satış Yasağı:** Hatalı veride Hard Stop dahil zorla satış yapılmaz (Bölüm 80A.4).

### 5.6. SAT Hook (Bölüm 80.4) ve Intraday Collar (Bölüm 80.5)

- **SAT Hook:** Kill Switch ile SAT birbirini bekletmez/override etmez:
  - `RESTRICTED` / `RECOVERING`: Yeni AL durur; SAT devam eder (`RISK_OFF` rejim satırı: `M=3,5, α=0,55, trim_score >= 60`).
  - `TRIGGERED`: SAT `CRISIS_STRESS` satırına geçer (`M=4,0, α=0,50, trim_score >= 55`); paralel azaltım önerisi = `max(KS %50, SAT TRIM_%)`.
  - `LATCHED`: Tüm pozisyonlar için `EXIT` önerisi (`ACTION_REQUIRED` — `CRISIS_STRESS`).
- **Intraday Collar (Bölüm 76.11.7.2, 80.5):** Faz-1'de `ENABLE_ASYMMETRIC_TPSL = false` olduğu ve `EOD` modunda gün içi MTM bulunmadığı için devre dışıdır (`intraday_breach_count` korunur, tetiklenmez).

---

## 6. Pozisyon Boyutlandırma (`Q_planned`, `Q_gap`, `Q_liq`, `Q_final` — Bölüm 79.2)

### 6.1. Ön Kapılar ve Mod Kilidi

- **`execution_mode = MANUAL_PORTFOLIO` + `calibration_mode = COLD_START`** iken yeni alım → **`WAIT("COLD_START_LOCK")`** (Bölüm 75.2). Bu, tüm watchlist adayları için bağlayıcıdır.
- **`PAPER` modda yeni alım** `risk_pct = COLD_START_RISK_PCT = 0.005` (%0,5) kullanır; `CALIBRATED` modda `SINGLE_TRADE_RISK_PCT = 0.01` (%1,0). Mevcut durum `MANUAL_PORTFOLIO` olduğundan bu yalnızca bilgilendirme amaçlıdır.
- **Açık pozisyonda `BUY_CANDIDATE`** → `HOLD("PYRAMIDING_DISABLED_PHASE_1")` (`ENABLE_PYRAMIDING = false`). GOOGL, DDOG, META ve SKHY açık pozisyon oldukları için, bu sembollerden herhangi biri watchlist'te yer alsa bile (GOOGL ve META portföyde zaten var) ek alım yapılmaz.
- **`entry_price <= 0` veya `(Entry - Stop_active) <= 0`** → `WAIT("INVALID_RISK_INPUT")` (`Q_final = 0`). Watchlist adayları için `entry_price` ve `stop_active` A2/A3'ten gelmediği için uygulanır.
- **`PortfolioStateStore` cooldown:** `now < cooldown_until` ise → `WAIT("SAT_COOLDOWN_LOCK")`. Mevcut portföy için `cooldown_until` `NOT_PROVIDED`.

### 6.2. `Conf_Mult` Kuralı (Bölüm 76.3, 78.5)

`COLD_START` iken kalibre model çıktısı yok → pozisyon büyüklüğünü artıran çarpanlar devre dışıdır (`Conf_Mult <= 1,0`; pozitif avantaj varsayılmaz; model yoksa `NOT_AVAILABLE`). Watchlist için `Conf_Mult = NOT_AVAILABLE` olarak uygulanır.

### 6.3. Dörtlü Minimum ve Çift Sayım Yasağı (Bölüm 79.2, 79B.3)

$$Q_{\text{planned}} = \left\lfloor \frac{\text{Equity} \times \text{risk\_pct} \times \text{Conf\_Mult}}{(Entry - Stop\_active) + c_{\text{round\_trip}}} \right\rfloor$$

$$Q_{\text{gap}} = \left\lfloor \frac{\text{Equity} \times 0,015}{(Entry - Exit\_stress) + c_{\text{round\_trip}}} \right\rfloor$$

$$Q_{\text{liq}} = \left\lfloor \frac{0,05 \times \text{ADV}_{20,\text{USD}}}{Entry} \right\rfloor$$

$$Q_{\text{final}} = \min(Q_{\text{planned}}, Q_{\text{gap}}, Q_{\text{liq}}, Q_{\text{port\_limits}})$$

- `Exit_stress = min(Stop_active, Entry × (1 - |Gap_99|))` (Faz-1'de `Stop_buffer = 0`)
- `c_round_trip = 2,0 × ((Spread_usd / 2,0) + (0,0005 × Entry) + commission_usd)` — `Q_planned` ve `Q_gap` paydasında birer kez yer alır, `Q_final` alınırken tekrar düşülmez (çift sayım yasağı).
- **Çift Cezalandırma Yasağı:** Kalabalık/likidite riski `risk_pct`'yi kısamaz (`single_trade_risk_pct_preserved: true`).

### 6.4. Mevcut Portföy ve Watchlist Boyutlandırma Tablosu

> **Önemli:** Aşağıdaki tablo, A2/A3 risk girdileri olmadığı için Q hesaplamaları `NOT_COMPUTED_BY_AGENT` olarak işaretlenmiştir. `Q_final < 1` ise `WAIT("POSITION_NOT_FEASIBLE")` üretilecektir, ancak hesaplama yapılamamıştır. Tüm watchlist adayları için `WAIT("COLD_START_LOCK")` bağlayıcıdır.

| Sembol | Entry ($) | Stop_active ($) | Exit_stress (Gap_99) ($) | c_round_trip ($) | EDGE (P50_net) | Conf_Mult & Pullback | Q_planned | Q_gap | Q_liq (5% ADV) | Q_port_limits | Q_final | Kapı / Önerilen Emir Tipi |
|---|---:|---:|---:|---:|---|---|---|---|---|---:|---:|---|
| **GOOGL** (açık) | `NOT_PROVIDED` | `NOT_PROVIDED` | `NOT_PROVIDED` | `NOT_PROVIDED` | `NOT_COMPUTED_BY_AGENT` | `NOT_AVAILABLE` | `NOT_COMPUTED` | `NOT_COMPUTED` | `NOT_COMPUTED` | `NOT_COMPUTED` | 0 | `HOLD("PYRAMIDING_DISABLED_PHASE_1")` (Faz-1 piramitleme yasağı) |
| **DDOG** (açık) | `NOT_PROVIDED` | `NOT_PROVIDED` | `NOT_PROVIDED` | `NOT_PROVIDED` | `NOT_COMPUTED_BY_AGENT` | `NOT_AVAILABLE` | `NOT_COMPUTED` | `NOT_COMPUTED` | `NOT_COMPUTED` | `NOT_COMPUTED` | 0 | `HOLD("PYRAMIDING_DISABLED_PHASE_1")` |
| **META** (açık) | `NOT_PROVIDED` | `NOT_PROVIDED` | `NOT_PROVIDED` | `NOT_PROVIDED` | `NOT_COMPUTED_BY_AGENT` | `NOT_AVAILABLE` | `NOT_COMPUTED` | `NOT_COMPUTED` | `NOT_COMPUTED` | `NOT_COMPUTED` | 0 | `HOLD("PYRAMIDING_DISABLED_PHASE_1")` |
| **SKHY** (açık) | `NOT_PROVIDED` | `NOT_PROVIDED` | `NOT_PROVIDED` | `NOT_PROVIDED` | `NOT_COMPUTED_BY_AGENT` | `NOT_AVAILABLE` | `NOT_COMPUTED` | `NOT_COMPUTED` | `NOT_COMPUTED` | `NOT_COMPUTED` | 0 | `HOLD("PYRAMIDING_DISABLED_PHASE_1")` + `UNIVERSE_SCOPE_UNKNOWN` |
| **Watchlist PASS (16 hisse):** MU, CRM, COF, ETR, CCJ, LNT, CG, BWA, INTC, XEL, MCHP, AEE, CLS, TPG, OGE, AA | n/a (yeni alım) | `NOT_PROVIDED` (A3 yok) | `NOT_PROVIDED` | `NOT_PROVIDED` (A2 yok) | `NOT_COMPUTED_BY_AGENT` | `NOT_AVAILABLE` (COLD_START) | 0 | 0 | `NOT_COMPUTED` (ADV yok) | 0 (COLD_START + MISSING A2/A3) | 0 | **`WAIT("COLD_START_LOCK")`** (Bölüm 75.2 bağlayıcı) |
| **Watchlist FAZ_2_PASIF / UNIVERSE_OUT_OF_SCOPE (16 hisse):** ACHR, TE, EMXC, GLXY, CRWV, ITT, TTMI, BGC, ALH, CENX, SONO, RUN, VRNS, SYNA, ABCL, BXMT | n/a | n/a | n/a | n/a | n/a | n/a | 0 | 0 | 0 | 0 | 0 | `UNIVERSE_OUT_OF_SCOPE` / `FAZ_2_PASIF` (alım adayı değil) |
| **Watchlist UNKNOWN (8 hisse):** SUNB, NATL, ACCV, YARW, CRBG, DPC, PAYO, BCBP | n/a | n/a | n/a | n/a | n/a | n/a | 0 | 0 | 0 | 0 | 0 | `WAIT("UNIVERSE_INVALID")` + `DATA_QUALITY` (sembol doğrulanamadı) |

### 6.5. Kullanıcının Sorusuna Doğrudan Yanıt

> Kullanıcı: *"takip ettiğim hisselerden projemize dayanarak mantıklı olan alım sinyali veren varsa aldırt"*

**ARFEZ v7.0 spec'inin bağlayıcı yanıtı:**

1. **A4 rolü `BUY_CANDIDATE` sinyali üretemez** — nihai alım sentezi `A5 — Gemini` ajanının görevidir (§1.3). A4 yalnızca risk kapıları, Kill Switch ve Q boyutlandırmasını uygular.
2. **`MANUAL_PORTFOLIO` + `COLD_START` mod kilidi aktif** — tüm yeni alımlar `WAIT("COLD_START_LOCK")` ile bağlayıcı olarak durur (Bölüm 75.2). Bu, kullanıcının tüm 40 watchlist hissesi için geçerlidir.
3. **A2 ve A3 raporları `MISSING`** — `entry_price`, `stop_active`, `c_round_trip`, `Gap_99`, `20D ADV` gibi boyutlandırma girdileri mevcut değil; Q hesaplaması yapılamaz.
4. **Portföy limit ihlalleri aktif** — tüm 4 mevcut pozisyon `MAX_POSITION_WEIGHT` (%7/%10) limitini, Communication Services sektörü `MAX_SECTOR_WEIGHT` (%25) limitini aşıyor. Yeni alım öncesinde mevcut ihlallerin giderilmesi gerekir.
5. **Kill Switch durumu belirsiz** — `RECONCILIATION_REQUIRED` nedeniyle hem yeni alım hem SAT önerileri durur (Bölüm 79.3).

**Sonuç:** Bu oturumda, kullanıcının watchlist'inden hiçbir hisse için alım sinyali üretilmemiştir ve alım yapılmamıştır. Canlı emir iletimi `LIVE_EXECUTION_ALLOWED = false` kilidiyle kesinlikle kapalıdır.

---

## 7. `HOLD / TRIM / EXIT` Portföy Etkisi, Nakit Sınıflandırması (`T-BILL_4W`) ve Koşullu Rotasyon

### 7.1. Açık Pozisyon Etki Tablosu (Bölüm 79A.4, 77A Adım 10)

`TRIM_25/50/75` satışı `initial_quantity` değil `current_quantity` üzerinden hesaplanır: `Q_sell = floor(Q_current × fraction)`, `Q_remaining = Q_current - Q_sell`. `Q_remaining < 1` ise `EXIT`'e yükseltilir; `Q_sell == 0` ise `HOLD("SAT_TRIM_INFEASIBLE")`.

**Mevcut pozisyonlar için SAT etkisi (sembol bazında):** A3 (`MISSING_A3_FILE`) olmadan `Stop_active`, `Chandelier Exit`, `Profit Floor`, `trim_score` hesaplanamaz. Bu nedenle her bir pozisyon için `TRIM_25/50/75` veya `EXIT` önerisi üretilemez — hepsi `HOLD + DATA_SANITY_GUARD_ACTIVATED` olarak işaretlenir.

| Sembol | Mevcut Adet (~) | `c_norm` (tek yön) | Olası Aksiyon (A3 gelene kadar) | Cooldown (eğer SAT uygulanırsa) |
|---|---:|---:|---|---|
| GOOGL | ~1,01 (fraksiyonel) | `NOT_PROVIDED` | `HOLD + SAT_DATA_WARNING` | n/a |
| DDOG | ~1,39 | `NOT_PROVIDED` | `HOLD + SAT_DATA_WARNING` | n/a |
| META | ~0,31 | `NOT_PROVIDED` | `HOLD + SAT_DATA_WARNING` | n/a |
| SKHY | ~1,60 | `NOT_PROVIDED` | `HOLD + SAT_DATA_WARNING + UNIVERSE_SCOPE_UNKNOWN` | n/a |

> **Not:** Hesaplanan adetler `MTM / Güncel Fiyat` formülünden gelir ve fraksiyonel hisse sayılarını yansıtır (broker fraksiyonel hisse destekliyorsa). Kesin adetler `MISSING_A0_FILE` nedeniyle doğrulanamamıştır.

### 7.2. SAT Maliyet Farkı (Bölüm 79A.4)

`TRIM` ve `EXIT` yalnızca çıkış işlemi olduğundan `c_norm` (tek yön) kullanılır: `cost_TRIM = Q_sell × c_norm`, `cost_EXIT = Q_current × c_norm`. `c_round_trip` (gidiş-dönüş) kullanılmaz. Mevcut durumda `c_norm` `NOT_PROVIDED` (A2 eksik).

### 7.3. Cooldown & İstisnalar (Bölüm 76.11.4, 80A.3)

- `TRIM_25` = 1 NYSE iş günü cooldown
- `TRIM_50/75` = 5 iş günü cooldown
- `EXIT` = 10 iş günü cooldown (AL yasağı)
- `MANUAL_OVERRIDE` = 0 cooldown
- **İstisnalar (cooldown'a takılmaz):** Hard Stop, Bölüm 79A.3 (yapısal mesafe), Earnings Gap `> %10`, `LATCHED`, (`1g` için) `Z_price > 3,0`
- **`AK-04` (5g repeat-cap):** `OWNER_DECISION_REQUIRED` taslağı — pasif, uygulanmaz.

### 7.4. Nakit, FX ve `T-BILL_4W` Kayıt Sınıflandırması (Bölüm 76.10, 76.11.5, 86)

- **Ana para birimi:** USD
- **USD dışı nakit:** `₺0,43` TL — ihmal edilebilir düzeyde; `FX_MISMATCH_WARNING` üretilmez ancak kayıtta tutulur
- **BIST/TRY maruziyeti:** Yok — `FAZ_2_PASIF` (BIST `±%20` TL şoku Faz-2'dir) uygulanmaz
- **`TRIM/EXIT` sonrası serbest nakit:** Eğer SAT motoru çalışsaydı ve `TRIM/EXIT` uygulansaydı, serbest kalan nakit (`freed_cash = Q_sell × current_price`) `PHASE_1_CORE_ONLY = true` ve `ENABLE_CAPITAL_ROTATION = false` kilitleri gereği **`CASH_DEFAULT = T-BILL_4W`** altında sınıflandırılırdı (`PARKED_TBILL`).
- **Önemli:** Bu ifade gerçek bir bono satın alımı anlamına gelmez; yalnızca simülasyon ve portföy muhasebesi kayıtlarında nakit sınıflandırmasıdır.
- **`T-BILL_4W` referans oranı:** `NOT_FETCHED` (FRED `DTB4WK` erişilemedi; simülasyon kaydı için referans oran bilinmiyor — `MISSING`)

### 7.5. Koşullu / Paper Rotasyon Senaryosu (Bölüm 86)

- **Durum:** `ENABLE_CAPITAL_ROTATION = false` kilitli olduğundan **aktif rotasyon onayı verilmez**.
- **Senaryo değerlendirmesi:** Kullanıcı rotasyon senaryosu inceliyorsa, Bölüm 86 çerçevesi ($U_i$, $U_j$, $tc_util$, $net_ret_adv > 0,05 × HorizonDays/252$, $\Delta U > tc_util + 0,20$, $Q_{corr,j} = 0,50$ if $\rho > 0,75$) yalnızca `LOCKED_IN_PHASE_1 / PAPER_SCENARIO_ONLY` etiketiyle hesaplanabilir.
- **Bu raporda:** Rotasyon senaryosu hesaplanmamıştır (kullanıcı talep etmedi; ayrıca 60G korelasyon `NOT_COMPUTED_BY_AGENT`).

### 7.6. Disiplin Kontrolü (Bölüm 87.3)

- **`%20` üzeri risk/stop ihlali:** Stop gevşetme veya risk bütçesi aşımı gibi `%20` üzeri kural ihlalinde `5` iş günü `%50` boyut indirimi uygulanır.
- **Mevcut durum:** Tüm 4 pozisyon `MAX_POSITION_WEIGHT` (%7/%10) limitini ihlal ediyor; ihlal marjı:
  - GOOGL: `%14,82 / %7 - 1 = %111,7` ihlal (aşırı)
  - DDOG: `%12,54 / %7 - 1 = %79,1` ihlal (aşırı)
  - META: `%11,66 / %7 - 1 = %66,6` ihlal (aşırı)
  - SKHY: `%11,25 / %7 - 1 = %60,7` ihlal (aşırı)
- **Comm. Services sektör ihlali:** `%26,48 / %25 - 1 = %5,9` (marjinal, `%20` altında)
- **Sonuç:** Tüm pozisyon limit ihlalleri `%20` eşiği çok üzerinde olduğundan, `Bölüm 87.3` disiplin kuralı gereği **`5` iş günü `%50` boyut indirimi** uygulanması önerilir. Bu, bir sonraki SAT döngüsünde A5 tarafından değerlendirilmelidir; A4 yalnızca uyarıyı raporlar.

### 7.7. Emir Tipi Öneri Sınırı (Bölüm 76.11.7.3, 79B.5)

`recommended_order_type` yalnız simülasyon önerisidir (canlı emir iletimi `LIVE_EXECUTION_ALLOWED = false`):
- AL → `VWAP` (`> 0,02 × ADV_20` ise `ICEBERG`, `EOD`'da `LIMIT`)
- TRIM → `LIMIT` / `MOC`
- SL/EXIT → yalnızca `MKT` veya `STOP_MKT` (`TWAP/VWAP` yasak)

Bu oturumda hiçbir emir önerisi üretilmemiştir (COLD_START_LOCK + MISSING A2/A3).

---

## 8. Dört Zaman Ufkunda Portföy Risk Görünümü (`1D / 5D / 20D` Kanonik vs `3M` Ek Senaryo Analizi)

### 8.1. `1D` *(Kanonik Forecast Ufku — `d_h = %0,5`)*

- **Günlük VaR_95/99:** `NOT_COMPUTED_BY_AGENT` (Tarihsel Simülasyon 252G pencere ile hesaplanmadı)
- **L1/L2/L3 zarar kapıları:** L1 `-%2,0` → RESTRICTED; L2 `-%4,0` → TRIGGERED; L3 `-%6,0` → LATCHED
- **Görünür günlük getiri:** `-0,963%` (L1 eşiğin üzerinde — NORMAL'de kalır)
- **`1D` likidite/gap tamponu:** `NOT_COMPUTED_BY_AGENT` (`Gap_99` 252G serisi yok)

### 8.2. `5D` *(Kanonik Forecast Ufku — `d_h = %1,5`)*

- **Haftalık `-%10` yapısal alarmı:** `WEEKLY_LOSS_STRUCTURAL` (Bölüm 76.5) — Bölüm 80 geçişi ile `SPEC_CONFLICT` olarak işaretlenmiştir; otomatik durum geçiş kuralı gibi uygulanmaz.
- **`TRIM_50/75` 5g cooldown:** Aktif (`ENABLE_TRIM_COOLDOWN = true`); mevcut pozisyonlar için SAT önerisi olmadığından uygulanmamıştır.
- **`RECOVERING` 5g penceresi:** Kill Switch `RECOVERING` durumuna geçerse `5` iş günü sakinlik + `DD > -%5` + günlük 2×30 dk temiz döngü gerekir.

### 8.3. `20D` *(Kanonik Forecast Ufku — `d_h = %3,0`)*

- **`21` iş günlük aylık stres testi:** `NOT_COMPUTED_BY_AGENT` (`VAR_STRESS_FREQUENCY_DAYS = 21`)
- **`20D ADV`:** `NOT_PROVIDED` (A3 eksik)
- **`60G` korelasyon:** `NOT_COMPUTED_BY_AGENT` (60G split-düzeltmeli fiyat serisi yok)
- **`252G` VaR penceresi:** `NOT_COMPUTED_BY_AGENT` (252G fiyat serisi yok)
- **Planned Risk vs Stress Loss ayrımı:** Bölüm 85.1 gereği ayrı raporlanmıştır; her ikisi de `NOT_COMPUTED_BY_AGENT` / `NOT_PROVIDED`.

### 8.4. `3M` *(Ek Senaryo / Operasyonel Risk Analizi — Kanonik Forecast Engine DIŞI)*

- **Çeyreklik portföy drawdown dayanıklılığı:** Senaryo analizi — `NOT_COMPUTED_BY_AGENT` (tarihsel referans serisi erişilemedi)
- **`T-BILL_4W` nakit sınıflandırma tamponu:** `CASH_DEFAULT = T-BILL_4W` (`PARKED_TBILL` — yalnızca simülasyon/portföy kayıtlarında nakit sınıflandırmasıdır, gerçek bono alımı değildir)
- **`77 Adım 13` pullback uyumu:** Açık pozisyonlardaki pullback sinyalleri `HOLD("PYRAMIDING_DISABLED_PHASE_1")` ile sonuçlanır (Faz-1 piramitleme yasağı).
- **Önemli:** `3M` ufku kanonik formül üretmez, şartnamede bulunmayan sayısal risk eşikleri icat edilmez ve `P10/P50/P90` üretilmez. Bu rapor kuralına uyulmuştur.

---

## 9. Veri Kalitesi (Bölüm 76.9), `SPEC_CONFLICT`, Tamamlanamayan Hususlar ve `87.3` Audit Özeti

### 9.1. `76.9` Kalite Özeti

- **Global `quality_status` (7 etiket):** `DELAYED` (kullanıcı verisi 14.12.2026 / 10.12.2026 PIT'li ancak A0/A1/A2/A3 cross-check yok)
- **`macro_quality_status`:** `UNKNOWN` (makro veri sağlanmadı; `UNKNOWN` asla `VALID` sayılmaz)
- **Alan bazlı `field_quality` (6 etiket, `UNKNOWN` yasak):**
  - Pozisyon MTM, güncel fiyat, günlük P&L: `VALID` (kullanıcı girdisi, internal consistency teyit edildi)
  - `entry_price`, `avg_cost`, `HWM`, `initial_stop_level`, `current_stop_level`, `cooldown_until`: `MISSING` (anahtar/sözlük eksik → otomatik `VALID` değil)
  - `c_norm_usd`, `c_round_trip`, `SLIPPAGE_BP`, `Spread_avg`: `MISSING` (A2 eksik)
  - `Stop_active`, `D_struct`, `Chandelier Exit`, `Profit Floor`, `20D ADV`: `MISSING` (A3 eksik)
  - `Gap_99`, 252G fiyat/getiri serisi, 60G korelasyon: `MISSING`
  - `T-BILL_4W` referans oranı: `MISSING` (FRED erişilemedi)
- **PIT Filtresi (`available_at <= decision_time`):** Kullanıcı verisi `2026-12-14T18:00Z` (`<=` `2026-12-14T15:00Z` decision_time) — `PIT_VIOLATION` yok, ancak watchlist fiyat `2026-12-10T18:05Z` daha eski pit'li (`DELAYED`).
- **`MISSING` / `NOT_PROVIDED` / `NOT_COMPUTED_BY_AGENT` / `RUNTIME_UNVERIFIED` etiketleri:** §2-§7 boyunca tutarlı kullanılmıştır.

### 9.2. Aktif `SPEC_CONFLICT` Listesi

1. **`Spread_avg` L1 NBBO vs OHLCV Proxy:** Bölüm 79.2 (`mean((High - Low) / Close × 0,10) × reference_price`) ile Bölüm 79B.1 / EK-F (`mean((High - Low) / Close)`) arasında `0,10 × Range` vs `Range` (10× fark) — aktif `SPEC_CONFLICT`. L1 NBBO verisi olmadan çözülemez.
2. **Haftalık `-%10` `WEEKLY_LOSS_STRUCTURAL` (Bölüm 76.5 vs 80):** Bölüm 76.5 yapısal alarm tanımlarken, Bölüm 80 kanonik durum geçiş tablosu haftalık zararı açık geçiş tetikleyicisi olarak yazmıyor — aktif `SPEC_CONFLICT`. Bu rapor haftalık `-%10`'u otomatik geçiş kuralı gibi uygulamaz.

### 9.3. `AK-01..AK-10` ve `ODR-01..ODR-12` Statüleri

- **`AK-08` (DEFERRED / OWNER_DECISION_REQUIRED):** Atomik altyapı, veritabanı, kriptografi ve güvenlik yamaları — `V8-04, V8-05, V8-07, V8-09, V8-10, V8-12` tamamlanmış varsayılmaz.
- **`AK-09` (DEFERRED / OWNER_DECISION_REQUIRED):** Gerçek Python paketi (`arfez/`), CI `pytest`, PostgreSQL (`FOR UPDATE SKIP LOCKED`), `81A` 4'lü walk-forward ablation — `V8-01, V8-02, V8-16, V8-17` tamamlanmış varsayılmaz.
- **`AK-10` (DEFERRED / OWNER_DECISION_REQUIRED):** `A0–A7` görev belgeleri ve ajan promptlarının `v7.0` senkronizasyonu — `V8-30, V8-31`.
- **`AK-04` (5g repeat-cap) / `AK-05` (piramitleme kalıcı norm):** `OWNER_DECISION_REQUIRED` — pasif.
- **`AK-07` (`close_unadjusted` + `close_split_adjusted` çift alan / `MAD_60`):** `OWNER_DECISION_REQUIRED` taslağı; sağlayıcıda iki alanın birden olmaması tek başına veri reddi sebebi yapılmaz.
- **`ODR-01..ODR-12`:** Sahip/Risk Komitesi onayı gelmeden aktif normatif kural gibi uygulanamaz; `null` eşikler için taslak sayı fallback yazılmaz.

### 9.4. Tamamlanamayan Hususlar

1. **A0/A1/A2/A3 dosyaları yok** — `MISSING_A0_FILE`, `MISSING_A1_FILE`, `MISSING_A2_FILE`, `MISSING_A3_FILE`. Bu rapor tamamen kullanıcı sohbet girdisi + spec kuralları ile üretilmiştir.
2. **252G Tarihsel VaR/ES:** `NOT_COMPUTED_BY_AGENT` — runtime `RUNTIME_UNVERIFIED`.
3. **60G korelasyon:** `NOT_COMPUTED_BY_AGENT`.
4. **Stres testleri (2008/2020/2022):** `NOT_COMPUTED_BY_AGENT`.
5. **Q_planned/Q_gap/Q_liq/Q_final:** `NOT_COMPUTED` — girdi eksik.
6. **Kill Switch durumu:** `NOT_PROVIDED` / `RECONCILIATION_REQUIRED` (kullanıcı verisi iç tutarsızlık).
7. **Toplam Equity tutarlılık açığı:** USD/TRY=40 senaryosunda ~$856 gap — `RECONCILIATION_REQUIRED`.
8. **SKHY sembol doğrulaması:** `UNKNOWN` — A1/A2 incelemesi gerekli.
9. **Watchlist 8 UNKNOWN sembol:** Birincil kaynak ile PIT uygun doğrulama gerekli.

### 9.5. `Bölüm 87.3` Audit Alanları

- **`reasons_top3` (raporun ana nedenleri):**
  1. `COLD_START_LOCK` bağlayıcı — tüm yeni alımlar `WAIT` ile durur (Bölüm 75.2).
  2. `MISSING_A0_A1_A2_A3_FILE` — boyutlandırma ve risk girdileri eksik; Q hesaplanamaz.
  3. `MAX_POSITION_WEIGHT` ihlali — tüm 4 pozisyon `%7` (ve `%10` Core) limitini aşıyor; Communication Services sektörü `%25` limitini aşıyor (`%26,48`).
- **`bear_case`:** Kullanıcı raporu "tümü: -%87,48" eğer peak DD ise → Kill Switch `LATCHED` tetiklenmiş olmalı; tüm pozisyonlar `EXIT` önerisi alır (`ACTION_REQUIRED`). Veri iç tutarsızlığı (`₺2.360,85` vs `-%87,48`) mutabakat gerektirir.
- **`conflicting_factors`:** (1) Görünür günlük P&L `-0,963%` (NORMAL) vs kullanıcı raporu `-%87,48` (LATCHED); (2) Toplam bakiye `₺107.844,26` vs görünür USD equity `$1.840,46` (ima edilen USD/TRY 58,6 — gerçek dışı); (3) SKHY sembolü portföyde mevcut ancak universe filtresinde doğrulanamıyor.
- **`user_override`:** `null` (kullanıcı bu oturumda override komutu vermedi; yalnızca alım adayı watchlist sundu).
- **`invalidation_conditions`:** Bu raporun bulguları şu durumlarda geçersizleşir: (a) A0/A1/A2/A3 dosyaları sağlandığında ve tutarlı MTM/stop/ADV verisi geldiğinde; (b) Kill Switch durumu A0'dan doğrulandığında (`HWM`, `peak_DD`); (c) SKHY sembolü birincil kaynakla doğrulandığında; (d) Çalışan Python runtime ile 252G Tarihsel VaR/ES ve 60G korelasyon hesaplandığında.

---

## 10. A0 (Aşama 6) ve A5 (Aşama 7) İçin Devir Notları + Kanıt JSON Zarfı (Bölüm 76.12)

### 10.1. A0 Çapraz Denetim İçin Devir Notları

- **`MISSING_A0_FILE`**: `12122026_CHADGPT.md` dosyası mevcut değil. A0'ın `analysis_id`, `session_id`, `decision_time`, `asof_date`, `execution_mode`, `data_mode`, `Equity`, `Cash`, açık pozisyon listesi (`avg_entry_price`, `HWM`, `initial_stop_level`, `current_stop_level`, `cooldown_until`), `Core/Non-Core` etiketi ve `kill_switch_state` geçmişi sağlanmalıdır.
- **Öncelikli mutabakat:** Toplam Equity (`₺107.844,26` vs USD görünür `$1.840,46`), kullanıcı raporu `tümü: -%87,48` anlamı, SKHY sembolünün doğrulanması.
- **Kill Switch durumu:** `NOT_PROVIDED` — A0 `kill_switch_state` geçmişi olmadan netleştirilemez.

### 10.2. A5 İçin Devir Notları

- **A4 sınırı:** `BUY_CANDIDATE / HOLD / TRIM / EXIT` nihai yatırım sentezi üretilemez (A5'in görevi).
- **Risk kapısı bulguları A5'e devredilir:**
  1. Tüm yeni alım adayları `WAIT("COLD_START_LOCK")` (COLD_START + MANUAL_PORTFOLIO).
  2. Açık pozisyonlara ek alım `HOLD("PYRAMIDING_DISABLED_PHASE_1")`.
  3. 4 mevcut pozisyon `MAX_POSITION_WEIGHT` ihlali (Bölüm 87.3 disiplin kuralı: 5g `%50` boyut indirimi önerisi).
  4. Communication Services sektörü `MAX_SECTOR_WEIGHT` ihlali (`%26,48` > `%25`).
  5. SKHY `UNIVERSE_SCOPE_UNKNOWN` — A1/A2 doğrulaması gerekli.
  6. Kill Switch `NOT_PROVIDED / RECONCILIATION_REQUIRED`.
- **A5'in dikkat etmesi gerekenler:** Watchlist'in 16 PASS hissesi dahi COLD_START_LOCK altında; 16'sı universe dışı; 8'i UNKNOWN. A5, yalnızca A1/A2/A3 raporları tamamlandıktan ve COLD_START → CALIBRATED moduna geçildikten sonra BUY_CANDIDATE değerlendirmesi yapabilir.

### 10.3. Kanıt JSON Zarfı

```json
{
  "analysis_id": "NOT_PROVIDED",
  "agent_id": "A4_ZAI",
  "audit_mode": "NOT_INDEPENDENTLY_VERIFIED",
  "runtime_status": "RUNTIME_UNVERIFIED",
  "data_timestamp": "2026-12-14T15:00:00Z",
  "impact_direction": "NEUTRAL",
  "confidence": "NOT_AVAILABLE",
  "kill_switch_state": "NOT_PROVIDED",
  "kill_switch_reconciliation": "RECONCILIATION_REQUIRED",
  "var_model": "Historical Simulation",
  "var_es_status": "NOT_COMPUTED_BY_AGENT",
  "correlation_60d_status": "NOT_COMPUTED_BY_AGENT",
  "historical_var_95": null,
  "historical_es_95": null,
  "historical_var_99": null,
  "historical_es_99": null,
  "portfolio_stress_loss_pct": null,
  "stress_test_dd_gt_20pct_warning": false,
  "cash_default": "T-BILL_4W",
  "cash_classification_only": true,
  "phase_1_locks": {
    "LIVE_EXECUTION_ALLOWED": false,
    "AUTO_EXECUTE_DEFAULT": false,
    "PHASE_1_CORE_ONLY": true,
    "ENABLE_PYRAMIDING": false,
    "ENABLE_ASYMMETRIC_TPSL": false,
    "ENABLE_CAPITAL_ROTATION": false,
    "ENABLE_S_VOLUME_INST": false,
    "ENABLE_S_VALUATION": false
  },
  "phase_1_core_flags": {
    "ENABLE_PORTFOLIO_STATE_STORE": true,
    "ENABLE_CHANDELIER_EXIT": true,
    "ENABLE_PROFIT_FLOOR": true,
    "ENABLE_TRIM_COOLDOWN": true
  },
  "system_constraints": {
    "KELLY_ENABLED": false,
    "CALIBRATION_MODE": "COLD_START",
    "L2_L3_DATA_AVAILABLE": false
  },
  "portfolio_summary": {
    "total_equity_try_reported": 107844.26,
    "total_equity_usd_visible": 1840.46,
    "usd_cash": 915.21,
    "try_cash": 0.43,
    "total_positions_mtm_usd": 925.25,
    "active_positions_count": 4,
    "max_active_positions_limit": 12,
    "equity_gap_usd_at_usdtry_40": 855.65,
    "reconciliation_required": true,
    "fx_mismatch_warning": false
  },
  "positions": [
    {
      "symbol": "GOOGL",
      "current_price_usd": 270.22,
      "position_mtm_usd": 272.70,
      "daily_pnl_usd": -24.29,
      "daily_pnl_pct": -0.0818,
      "weight_pct": 14.82,
      "gics_sector": "Communication Services",
      "gics_sub_industry": "Interactive Media & Services",
      "max_position_weight_breach_7pct": true,
      "max_position_weight_core_breach_10pct": true,
      "core_classification": "NOT_DETERMINED_A5",
      "approx_shares": 1.0092
    },
    {
      "symbol": "DDOG",
      "current_price_usd": 166.05,
      "position_mtm_usd": 230.84,
      "daily_pnl_usd": -19.15,
      "daily_pnl_pct": -0.0766,
      "weight_pct": 12.54,
      "gics_sector": "Information Technology",
      "gics_sub_industry": "Software - Infrastructure",
      "max_position_weight_breach_7pct": true,
      "max_position_weight_core_breach_10pct": true,
      "core_classification": "NOT_DETERMINED_A5",
      "approx_shares": 1.3902
    },
    {
      "symbol": "META",
      "current_price_usd": 689.63,
      "position_mtm_usd": 214.58,
      "daily_pnl_usd": 16.58,
      "daily_pnl_pct": 0.0838,
      "weight_pct": 11.66,
      "gics_sector": "Communication Services",
      "gics_sub_industry": "Interactive Media & Services",
      "max_position_weight_breach_7pct": true,
      "max_position_weight_core_breach_10pct": true,
      "core_classification": "NOT_DETERMINED_A5",
      "approx_shares": 0.3112
    },
    {
      "symbol": "SKHY",
      "current_price_usd": 129.40,
      "position_mtm_usd": 207.13,
      "daily_pnl_usd": 9.13,
      "daily_pnl_pct": 0.0461,
      "weight_pct": 11.25,
      "gics_sector": "UNKNOWN",
      "gics_sub_industry": "UNKNOWN",
      "max_position_weight_breach_7pct": true,
      "max_position_weight_core_breach_10pct": true,
      "core_classification": "NOT_DETERMINED_A5",
      "universe_scope_status": "UNKNOWN",
      "approx_shares": 1.6007
    }
  ],
  "sector_concentration": [
    {
      "gics_sector": "Communication Services",
      "total_weight_pct": 26.48,
      "positions_count": 2,
      "max_sector_weight_breach_25pct": true,
      "max_sector_positions_breach_4": false
    },
    {
      "gics_sector": "Information Technology",
      "total_weight_pct": 12.54,
      "positions_count": 1,
      "max_sector_weight_breach_25pct": false,
      "max_sector_positions_breach_4": false
    },
    {
      "gics_sector": "UNKNOWN",
      "total_weight_pct": 11.25,
      "positions_count": 1,
      "max_sector_weight_breach_25pct": false,
      "max_sector_positions_breach_4": false
    }
  ],
  "factor_concentration": [
    {
      "factor_name": "Interactive Media / Internet Large-Cap",
      "total_weight_pct": 26.48,
      "max_factor_weight_breach_30pct": false
    }
  ],
  "watchlist_universe_filter": {
    "total_tickers": 40,
    "pass_sp500_price_above_5": 16,
    "fail_price_below_5": 2,
    "fail_etf": 1,
    "fail_non_us_listing": 1,
    "fail_midcap_not_sp500": 12,
    "unknown_symbol": 8,
    "all_buy_candidates_locked": true,
    "lock_reason": "COLD_START_LOCK (Bölüm 75.2)",
    "note": "A4 BUY_CANDIDATE üretemez; A5 nihai sentezden sorumludur"
  },
  "positions_sizing": [],
  "audit_87_3": {
    "reasons_top3": [
      "COLD_START_LOCK bağlayıcı — tüm yeni alımlar WAIT (Bölüm 75.2)",
      "MISSING_A0_A1_A2_A3_FILE — boyutlandırma ve risk girdileri eksik",
      "MAX_POSITION_WEIGHT ihlali — 4 pozisyon da %7/%%10 limitini aşıyor; Communication Services sektörü %25 limitini aşıyor"
    ],
    "bear_case": "Kullanıcı raporu 'tümü: -%87,48' eğer peak DD ise Kill Switch LATCHED tetiklenmiş olmalı; tüm pozisyonlar EXIT önerisi alır (ACTION_REQUIRED). Veri iç tutarsızlığı mutabakat gerektirir.",
    "conflicting_factors": [
      "Görünür günlük P&L -0,963%% (NORMAL) vs kullanıcı raporu -%87,48 (LATCHED)",
      "Toplam bakiye ₺107.844,26 vs görünür USD equity $1.840,46 (ima edilen USD/TRY 58,6 — gerçek dışı)",
      "SKHY sembolü portföyde mevcut ancak universe filtresinde doğrulanamıyor"
    ],
    "user_override": null,
    "invalidation_conditions": "Bu raporun bulguları şu durumlarda geçersizleşir: (a) A0/A1/A2/A3 dosyaları sağlandığında ve tutarlı MTM/stop/ADV verisi geldiğinde; (b) Kill Switch durumu A0'dan doğrulandığında (HWM, peak_DD); (c) SKHY sembolü birincil kaynakla doğrulandığında; (d) Çalışan Python runtime ile 252G Tarihsel VaR/ES ve 60G korelasyon hesaplandığında."
  },
  "evidence": [
    {
      "field": "portfolio_positions",
      "source": "user_chat_input",
      "tier": "user",
      "url": "n/a",
      "asof_date": "2026-12-14",
      "available_at": "2026-12-14T18:00:00Z",
      "revision_no": 0,
      "quality_status": "DELAYED",
      "field_quality": "MISSING"
    },
    {
      "field": "watchlist_40_tickers",
      "source": "user_chat_input",
      "tier": "user",
      "url": "n/a",
      "asof_date": "2026-12-10",
      "available_at": "2026-12-10T18:05:00Z",
      "revision_no": 0,
      "quality_status": "DELAYED",
      "field_quality": "MISSING"
    },
    {
      "field": "gics_sector_classification",
      "source": "agent_general_knowledge_2024_2025",
      "tier": "tertiary",
      "url": "n/a",
      "asof_date": "2024-12",
      "available_at": "2024-12",
      "revision_no": "n/a",
      "quality_status": "STALE",
      "field_quality": "DELAYED"
    },
    {
      "field": "historical_var_252d_series",
      "source": "NOT_ACCESSIBLE",
      "tier": "n/a",
      "url": "n/a",
      "asof_date": "n/a",
      "available_at": "n/a",
      "revision_no": "n/a",
      "quality_status": "MISSING",
      "field_quality": "MISSING"
    },
    {
      "field": "correlation_60d_series",
      "source": "NOT_ACCESSIBLE",
      "tier": "n/a",
      "url": "n/a",
      "asof_date": "n/a",
      "available_at": "n/a",
      "revision_no": "n/a",
      "quality_status": "MISSING",
      "field_quality": "MISSING"
    },
    {
      "field": "t_bill_4w_reference",
      "source": "NOT_FETCHED_FRED_DTB4WK",
      "tier": "primary",
      "url": "https://fred.stlouisfed.org/series/DTB4WK",
      "asof_date": "NOT_FETCHED",
      "available_at": "n/a",
      "revision_no": "n/a",
      "quality_status": "MISSING",
      "field_quality": "MISSING"
    }
  ],
  "spec_conflicts": [
    {
      "id": "SC-001",
      "field": "Spread_avg",
      "description": "Bölüm 79.2 (0.10 × Range) ile Bölüm 79B.1/EK-F (Range) arasında L1 NBBO yokluğunda OHLCV proxy formülü çelişkisi (10× fark)",
      "status": "ACTIVE_SPEC_CONFLICT",
      "resolution": "L1 NBBO verisi gelene kadar çözülemez; bu raporda uygulanmadı"
    },
    {
      "id": "SC-002",
      "field": "WEEKLY_LOSS_STRUCTURAL",
      "description": "Bölüm 76.5 (-%10 haftalık yapısal alarm) vs Bölüm 80 (kanonik durum geçiş tablosu haftalık zararı açık geçiş tetikleyicisi olarak yazmıyor)",
      "status": "ACTIVE_SPEC_CONFLICT",
      "resolution": "Bu rapor haftalık -%10 eşiğini otomatik durum geçiş kuralı gibi uygulamaz; gerçekleşirse SPEC_CONFLICT olarak işaretler ve yapısal alarmı ayrı raporlar"
    }
  ],
  "deferred_items": [
    {"id": "AK-04", "status": "OWNER_DECISION_REQUIRED", "note": "5g repeat-cap taslağı pasif"},
    {"id": "AK-05", "status": "OWNER_DECISION_REQUIRED", "note": "Piramitleme kalıcı norm — ENABLE_PYRAMIDING=false kilidi korunur"},
    {"id": "AK-07", "status": "OWNER_DECISION_REQUIRED", "note": "close_unadjusted + close_split_adjusted çift alan / MAD_60 eşikleri taslağı"},
    {"id": "AK-08", "status": "DEFERRED", "note": "Atomik altyapı, DB, kriptografi yamaları tamamlanmış varsayılmaz"},
    {"id": "AK-09", "status": "DEFERRED", "note": "Gerçek Python paketi arfez/, CI, PostgreSQL, 81A walk-forward tamamlanmış varsayılmaz"},
    {"id": "AK-10", "status": "DEFERRED", "note": "A0-A7 görev belgeleri v7.0 senkronizasyonu"}
  ],
  "missing_upper_agent_files": [
    "MISSING_A0_FILE (12122026_CHADGPT.md)",
    "MISSING_A1_FILE (12122026_GOOGLE.md)",
    "MISSING_A2_FILE (12122026_GOOGLE_2.md)",
    "MISSING_A3_FILE (12122026_QWEN.md)"
  ],
  "security_scan": {
    "status": "CLEAN",
    "prompt_injection_attempts": [],
    "untrusted_data_handled": true
  },
  "github_status": "LOCAL_WORKSPACE_ONLY",
  "github_write_claimed": false,
  "live_execution_claimed": false,
  "real_bond_purchase_claimed": false
}
```

---

> **Rapor Kapanış Notu:** Bu rapor `ARFEZ_AI_v7.0.md` `KISIM VI` normatif kuralları, `EK-F` eşikleri ve 8 değişmez Faz-1 güvenlik kilidi çerçevesinde üretilmiştir. Hiçbir veri uydurulmamış, uydurulan hiçbir sayısal VaR/ES/korelasyon değeri raporlanmamış, canlı emir gönderildiği veya gerçek bono satın alındığı iddia edilmemiştir. Tüm eksik veriler `NOT_PROVIDED` / `NOT_COMPUTED_BY_AGENT` / `MISSING` / `RUNTIME_UNVERIFIED` etiketleriyle dürüstçe işaretlenmiştir. A0 çapraz denetimi ve A5 nihai sentezi için devir notları §10'da sunulmuştur. Rapor yerel çalışma alanında oluşturulmuştur, GitHub deposuna yüklenmemiştir.
